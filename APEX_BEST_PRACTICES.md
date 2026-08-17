# Apex Best Practices

A practical guide for writing clean, maintainable, and scalable Apex code on the Salesforce platform.

---

## Table of Contents

1. [Keep Apex Simple](#keep-apex-simple)
2. [Keep Triggers Thin](#keep-triggers-thin)
3. [Bulkify Everything](#bulkify-everything)
4. [Avoid Hardcoded Values](#avoid-hardcoded-values)
5. [Error Handling](#error-handling)
6. [Testing Standards](#testing-standards)
7. [Governor Limits Awareness](#governor-limits-awareness)
8. [Security and CRUD/FLS](#security-and-crudfls)
9. [Naming Conventions](#naming-conventions)
10. [Code Organization](#code-organization)

---

## Keep Apex Simple

Apex should be easy to read and reason about. Future developers (including you six months from now) should be able to understand a class at a glance.

**Principles:**

- **Small classes** — one class, one responsibility. If a class name ends in `AndAlso`, it's probably doing too much.
- **Small methods** — aim for methods that fit on one screen without scrolling. If a method exceeds ~30 lines, consider splitting it.
- **Clear names** — prefer `calculateAnnualRevenue()` over `calc()` or `doStuff()`. Names should tell the reader what the code does without requiring them to read the implementation.
- **One job per method** — a method that validates input, queries data, transforms it, and sends an email is four methods.
- **Separate DML from logic** — keep DML (`insert`, `update`, `delete`, `upsert`) out of methods that prepare or process data. This gives callers control over transaction boundaries, making it easier to test and to manage before/after trigger contexts.

**Instead of this:**

```apex
public class AccountHelper {
    public void doEverything(List<Account> accounts) {
        for (Account a : accounts) {
            if (a.AnnualRevenue > 1000000) {
                a.Tier__c = 'Enterprise';
                update a; // DML inside a loop AND mixed with logic
            }
        }
    }
}
```

**Prefer this:**

```apex
public class AccountService {
    public List<Account> assignTiers(List<Account> accounts) {
        for (Account a : accounts) {
            a.Tier__c = determineTier(a.AnnualRevenue);
        }
        return accounts;
    }

    private String determineTier(Decimal revenue) {
        if (revenue == null) return 'Standard';
        if (revenue > 1000000) return 'Enterprise';
        if (revenue > 100000)  return 'Growth';
        return 'Standard';
    }
}

// Caller controls DML
List<Account> updated = new AccountService().assignTiers(accounts);
update updated;
```

---

## Keep Triggers Thin

Triggers should be the entry point, not the implementation. Keeping logic out of triggers means it can be called from anywhere (batch jobs, API endpoints, other services) without duplicating code.

**Recommended pattern:**

```text
Trigger
  └─> Handler Class
        └─> Service or Domain Class
```

| Layer | Responsibility |
|---|---|
| **Trigger** | Detect the event; delegate immediately |
| **Handler** | Route to the correct service method based on context (`isBefore`, `isAfter`, `isInsert`, etc.) |
| **Service / Domain** | Own the business logic; reusable from any context |

**Example trigger:**

```apex
trigger AccountTrigger on Account (before insert, before update, after insert, after update) {
    AccountTriggerHandler.handle(Trigger.new, Trigger.oldMap, Trigger.operationType);
}
```

**Example handler:**

```apex
public class AccountTriggerHandler {
    public static void handle(
        List<Account> newRecords,
        Map<Id, Account> oldMap,
        System.TriggerOperation operation
    ) {
        switch on operation {
            when BEFORE_INSERT  { AccountService.onBeforeInsert(newRecords); }
            when BEFORE_UPDATE  { AccountService.onBeforeUpdate(newRecords, oldMap); }
            when AFTER_INSERT   { AccountService.onAfterInsert(newRecords); }
            when AFTER_UPDATE   { AccountService.onAfterUpdate(newRecords, oldMap); }
        }
    }
}
```

**Additional tips:**

- Use **one trigger per object**. Multiple triggers on the same object fire in an undefined order.
- Add a **trigger bypass mechanism** (e.g., a Custom Metadata or static flag) so you can disable a trigger during data migrations without deploying code.

```apex
// Bypass check at the top of the handler
if (TriggerBypass__mdt.getInstance('Account')?.Bypass__c == true) return;
```

---

## Bulkify Everything

Salesforce may process up to 200 records in a single transaction. Code that works for 1 record can hit governor limits at 200.

**Never do this:**

```apex
for (Account a : accounts) {
    List<Contact> contacts = [SELECT Id FROM Contact WHERE AccountId = :a.Id]; // SOQL in a loop!
    for (Contact c : contacts) {
        c.Active__c = true;
        update c; // DML in a loop!
    }
}
```

**Do this instead:**

```apex
// 1. Gather IDs
Set<Id> accountIds = new Map<Id, Account>(accounts).keySet();

// 2. Query once
Map<Id, List<Contact>> contactsByAccountId = new Map<Id, List<Contact>>();
for (Contact c : [SELECT Id, AccountId FROM Contact WHERE AccountId IN :accountIds]) {
    if (!contactsByAccountId.containsKey(c.AccountId)) {
        contactsByAccountId.put(c.AccountId, new List<Contact>());
    }
    contactsByAccountId.get(c.AccountId).add(c);
}

// 3. Process using maps and sets
List<Contact> toUpdate = new List<Contact>();
for (Account a : accounts) {
    List<Contact> related = contactsByAccountId.get(a.Id);
    if (related != null) {
        for (Contact c : related) {
            c.Active__c = true;
            toUpdate.add(c);
        }
    }
}

// 4. DML once
if (!toUpdate.isEmpty()) {
    update toUpdate;
}
```

**Bulkification checklist:**

- [ ] No SOQL queries inside `for` loops
- [ ] No DML statements inside `for` loops
- [ ] All queries use `IN :collectionVariable` rather than `= :singleId` where records may be multiple
- [ ] Collections (`List`, `Set`, `Map`) used for grouping related data
- [ ] Results checked for `isEmpty()` before DML to avoid unnecessary operations

---

## Avoid Hardcoded Values

Hardcoded values make code brittle. When a value changes, someone has to find every occurrence in Apex and deploy a new version.

**Do not do this:**

```apex
if (account.Type == 'Partner' && account.AnnualRevenue > 500000) {
    sendEmail('salesteam@company.com');
}
```

**Instead, use platform configuration:**

| Tool | Best For |
|---|---|
| **Custom Metadata Types** | Rules, thresholds, mappings, feature flags — queryable, deployable, cacheable |
| **Custom Settings** | Org-wide or profile-level configuration values |
| **Custom Labels** | User-facing text, error messages, and strings that may need translation |

**Example using Custom Metadata:**

```apex
// AccountTierConfig__mdt with fields: Threshold__c (Number), EmailRecipient__c (Text)
AccountTierConfig__mdt config = AccountTierConfig__mdt.getInstance('PartnerThreshold');

if (account.Type == config.AccountType__c && account.AnnualRevenue > config.Threshold__c) {
    sendEmail(config.EmailRecipient__c);
}
```

**Example using Custom Labels:**

```apex
// Instead of: throw new AuraHandledException('An error occurred. Contact your admin.');
throw new AuraHandledException(Label.Generic_Error_Message);
```

**Rule of thumb:** if a business user might need to change the value, it does not belong in Apex.

---

## Error Handling

Don't let exceptions silently fail or crash transactions unexpectedly.

**Principles:**

- Use `try/catch` when calling external services, callouts, or risky DML.
- Use `Database.insert(records, false)` (partial save) when it makes sense to continue despite individual record failures.
- Always log errors. Use a custom `Error_Log__c` object, Platform Events, or a dedicated logging framework.
- Surface actionable error messages to users via Custom Labels, not stack traces.

**Example with partial DML and error logging:**

```apex
Database.SaveResult[] results = Database.insert(contacts, false);
List<Error_Log__c> logs = new List<Error_Log__c>();

for (Integer i = 0; i < results.size(); i++) {
    if (!results[i].isSuccess()) {
        for (Database.Error err : results[i].getErrors()) {
            logs.add(new Error_Log__c(
                Message__c    = err.getMessage(),
                Record_Id__c  = contacts[i].Id,
                Status_Code__c = String.join(err.getFields(), ', ')
            ));
        }
    }
}

if (!logs.isEmpty()) {
    insert logs;
}
```

---

## Testing Standards

Quality tests make refactoring safe and deployments confident.

**Requirements:**

- Maintain **at least 75% code coverage** org-wide (Salesforce minimum), but **aim for 90%+** on business-critical logic.
- Tests must assert behavior, not just inflate coverage.
- Use `@testSetup` to create shared test data once per test class.
- Test **bulk scenarios** (200 records), **single-record scenarios**, and **negative/error paths**.
- Use `Test.startTest()` / `Test.stopTest()` to reset governor limits and force async execution.

**Example:**

```apex
@isTest
private class AccountServiceTest {

    @testSetup
    static void setup() {
        List<Account> accounts = new List<Account>();
        for (Integer i = 0; i < 200; i++) {
            accounts.add(new Account(Name = 'Test Account ' + i, AnnualRevenue = 2000000));
        }
        insert accounts;
    }

    @isTest
    static void assignTiers_bulkEnterprise_setsCorrectTier() {
        List<Account> accounts = [SELECT Id, AnnualRevenue FROM Account];

        Test.startTest();
        List<Account> result = new AccountService().assignTiers(accounts);
        Test.stopTest();

        for (Account a : result) {
            Assert.areEqual('Enterprise', a.Tier__c, 'Expected Enterprise tier for high-revenue accounts');
        }
    }

    @isTest
    static void assignTiers_nullRevenue_setsStandardTier() {
        Account a = new Account(Name = 'No Revenue');

        Test.startTest();
        List<Account> result = new AccountService().assignTiers(new List<Account>{ a });
        Test.stopTest();

        Assert.areEqual('Standard', result[0].Tier__c);
    }
}
```

---

## Governor Limits Awareness

Salesforce enforces strict limits per transaction. Design with them in mind from the start.

| Limit | Per Transaction |
|---|---|
| SOQL queries | 100 |
| DML statements | 150 |
| DML rows | 10,000 |
| Heap size | 6 MB (sync) / 12 MB (async) |
| CPU time | 10,000 ms (sync) / 60,000 ms (async) |
| Callouts | 100 |

**Key practices:**

- Use `Limits.getQueries()` / `Limits.getLimitQueries()` during development to monitor consumption.
- Offload heavy processing to **Queueable**, **Batch**, or **Scheduled** Apex when limits may be a concern.
- Cache Custom Metadata and Custom Settings reads — they don't count against SOQL limits when accessed via `getInstance()`.

---

## Security and CRUD/FLS

Apex runs in system context by default and does not automatically enforce object or field permissions. You must enforce them explicitly.

**Options:**

- Use `WITH SECURITY_ENFORCED` in SOQL to enforce FLS declaratively (throws an exception on violation).
- Use `Security.stripInaccessible()` to silently remove inaccessible fields before DML.
- Use `with sharing` on classes that handle user-initiated operations to respect sharing rules.

```apex
// Enforce FLS on query
List<Account> accounts = [
    SELECT Id, Name, AnnualRevenue
    FROM Account
    WITH SECURITY_ENFORCED
];

// Strip inaccessible fields before insert
SObjectAccessDecision decision = Security.stripInaccessible(
    AccessType.CREATABLE,
    recordsToInsert
);
insert decision.getRecords();
```

**Class sharing keywords:**

| Keyword | Behavior |
|---|---|
| `with sharing` | Enforces the current user's sharing rules |
| `without sharing` | Ignores sharing rules (system context) |
| `inherited sharing` | Uses the sharing context of the calling class |

Default to `with sharing` unless you have a specific reason not to.

---

## Naming Conventions

Consistent names make a codebase navigable.

| Type | Convention | Example |
|---|---|---|
| Class | `PascalCase` | `AccountService` |
| Trigger | `ObjectNameTrigger` | `AccountTrigger` |
| Handler | `ObjectNameTriggerHandler` | `AccountTriggerHandler` |
| Test class | `ClassNameTest` | `AccountServiceTest` |
| Method | `camelCase`, verb-first | `calculateRevenue()`, `sendNotification()` |
| Variable | `camelCase` | `relatedContacts`, `accountMap` |
| Constant | `UPPER_SNAKE_CASE` | `MAX_RETRY_COUNT` |
| Custom Exception | `PascalCaseException` | `AccountValidationException` |

---

## Code Organization

A predictable folder and class structure helps the whole team navigate the org.

**Suggested structure:**

```
force-app/main/default/
├── triggers/
│   └── AccountTrigger.trigger
├── classes/
│   ├── handlers/
│   │   └── AccountTriggerHandler.cls
│   ├── services/
│   │   └── AccountService.cls
│   ├── selectors/          ← query layer (SOQL lives here)
│   │   └── AccountSelector.cls
│   ├── utils/              ← shared helpers
│   │   └── TriggerBypassUtil.cls
│   └── tests/
│       └── AccountServiceTest.cls
```

**Layered architecture summary:**

```
Trigger → Handler → Service → Selector
                 ↓
              Domain (record-level validation and field defaults)
```

- **Selector** — owns all SOQL; returns typed results; enforces FLS.
- **Service** — orchestrates business logic; calls selectors and domain methods; controls DML.
- **Domain** — stateless helpers for validating or enriching individual records.
- **Handler** — routes trigger events to the correct service entry point.

---

*Following these practices consistently will make the codebase easier to maintain, test, and extend — for you and every developer who works here after you.*
