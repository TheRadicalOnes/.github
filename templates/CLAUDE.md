# <Repo name>

<Say in one or two sentences what this repo is and who it is for.>

## This repo

Fill in what is specific to this repo and delete the lines that do not apply. Where this section differs from the team standards below, this section wins.

- Managed packages installed: <for example Fonteva>
- Naming that differs from the team standard: <for example a client prefix in place of `R1_`>
- Org to deploy to and test in: <name or alias>
- Commands to format, lint and test: <for example `npm run prettier`, `npm run lint` and `npm run test:unit`>
- Logging: <the logger this repo uses, if it has one>
- Release steps: <link>
- Known traps: <anything that has caught people before>

<!-- team-standards:start -->

## Team standards

This is the short version of the team's coding standards for Salesforce work. The AI code review checks every pull request against the [full rules](https://github.com/TheRadicalOnes/.github/blob/main/ai-review/instructions.md), and the full rules win where this summary differs. Do not edit this block here, because it is a copy of `templates/CLAUDE.md` in the TheRadicalOnes/.github repo.

### Before you write

- Read the code around the change first, and reuse the selector, service, trigger handler and test data factory the repo already has.
- Change only what the task needs. Leave old code, existing names and managed package code as they are.
- Ask when a choice is not obvious, such as which permission set should get access to a new class.

### Naming

- Everything new starts with `R1_`: classes, triggers, Flows, objects, fields, permission sets and other metadata. Lightning Web Components start with `r1_`.
- A class name ends with the suffix for its job, such as `TriggerHandler`, `Service`, `Selector`, `Wrapper`, `Batch`, `Queueable`, `Schedulable`, `Rest`, `Exception` or `Factory`.
- A test class is the class it tests plus `_Test`, and a test method is `should<ExpectedBehavior>_When<Condition>`.
- A method name starts with a verb with one meaning: `select` queries the database, `get` returns a value that is already in memory, and `create`, `update` and `delete` run that DML.
- Methods, variables and properties are in camelCase, constants are `static final` in uppercase SNAKE_CASE, and Booleans start with `is`, `has` or `can`.
- Names are in English, say what the thing is for and avoid abbreviations.

### Structure

- An object has one trigger, `R1_<Object>Trigger`, which only calls its handler. The handler extends `R1_TriggerHandler` and only routes each event to a service method.
- Each class does the job of one layer. Entry points (trigger handlers, `@AuraEnabled` controllers, REST resources, Batch and Queueable classes) call services, services hold the logic and the DML, and selectors hold the queries.
- All code handles 200 records at a time, with no SOQL or DML inside a loop.
- A method stays within 50 lines, 4 parameters, 3 levels of nesting and a cyclomatic complexity of 10.
- Nothing is hardcoded. Record Ids come from a `DeveloperName`, fixed values are named constants, text shown to users is in Custom Labels, values an admin may change are in Custom Metadata, and endpoints and credentials are in Named Credentials.
- New metadata uses the API version in `sfdx-project.json`, and a new class behind a user interface gets class access in a permission set in the same change.

### Security

- Every class declares its sharing mode. `with sharing` is the default, and a service that is called from different contexts uses `inherited sharing`.
- Queries use `WITH USER_MODE` and DML uses `as user`.
- Dynamic SOQL uses bind variables.
- A query selects only the fields the code uses and filters with a selective `WHERE` clause.

### Exceptions

- Never leave a `catch` block empty, and catch the most specific exception type you can handle.
- A business error is a custom exception named `R1_<Name>Exception`.
- An `@AuraEnabled` method throws an `AuraHandledException` with a message the user can understand, and calls `setMessage` on it.
- A before trigger reports a validation error with `addError`.
- `System.LimitException` cannot be caught, so the code has to stay inside the governor limits.

### Logging

- Log an error with a clear message and the runtime value that explains it, at a set level, as in `System.debug(LoggingLevel.ERROR, message)`.
- Never log credentials, tokens or personal data.
- Remove temporary debug lines before you finish.

### Tests

- Write the tests with the change. The standard is 85% coverage in each class, from tests that assert.
- Every assertion uses the `Assert` class and carries a message that explains the failure.
- Cover the positive case, the negative case, boundary values and user permissions with `System.runAs`. A trigger gets a test with 200 records.
- Test logic without the database where you can. Pure logic takes values and returns values, and its tests pass records built in memory. A service reaches its queries and DML through a seam, a selector whose `getInstance()` returns a static instance that a test replaces with a fake.
- Keep the tests that run DML for what only the database can prove: a trigger routing to its handler, a managed package's own trigger work, a validation rule, sharing and field access under `System.runAs`, and the 200-record test.
- Each test method creates the data it needs inside the test, through the test data factory or test record builders. Do not use `@TestSetup`: it runs before every method in the class, so no test controls its own setup. Never use `SeeAllData=true`, and never depend on records or setup that already exist in the org.
- Use `HttpCalloutMock` for callouts, and run asynchronous code between `Test.startTest()` and `Test.stopTest()`.
- Do not put `@TestVisible` on a method. Test through the public methods of the class. The `@TestVisible private static` instance field of a seam is fine.

### Asynchronous code

- Use Queueable in place of `@future`, and Batch Apex for large volumes. A Schedulable class only starts a job.
- Never start a job from a loop, and write a job so that running it twice gives the same result.
- Give a Batch class, and any other job or script that changes or deletes many records in one run, a dry-run mode that is chosen by a parameter. A dry run does the same query and logic, makes no DML, callouts or emails, and reports what it would have changed. Add a test that proves it writes nothing.

### Comments

- Every class starts with an ApexDoc header that says why the class exists, with no author or date. Public methods get ApexDoc with `@param` and `@return`, and the header of a test class reads `Test class of {@link ClassName}`.
- A comment explains why the code is there. Do not restate the code, leave commented-out code behind, or name other classes and methods in a comment.

### Apex formatting

- Indentation is 4 spaces, with no tabs, and lines stay within 120 characters.
- Every `if`, `else`, `for` and `while` has braces. The opening brace ends its line, and `} else {` and `} catch (...) {` stay on one line.
- Each statement is on its own line, each declaration declares one variable, one blank line separates members, and an annotation goes on its own line.
- A long call or signature breaks after the opening parenthesis, with one argument per line indented by 4 spaces and the closing parenthesis on its own line. A long chain or condition breaks before the operator.
- SOQL keywords are in uppercase, and each clause of a long query starts its own line.

<!-- prettier-ignore -->
```apex
/**
 * @description Keeps every Account query in one place.
 */
public with sharing class R1_AccountSelector {
    /**
     * @description Selects the accounts with the given Ids that are in one state.
     * @param accountIds Ids of the accounts to select
     * @param billingState State the accounts must be in
     * @return Accounts that match
     */
    public static List<Account> selectByIdsAndState(
        Set<Id> accountIds,
        String billingState
    ) {
        return [
            SELECT Id, Name, BillingState
            FROM Account
            WHERE Id IN :accountIds AND BillingState = :billingState
            WITH USER_MODE
        ];
    }
}
```

### Lightning Web Components

- Use Lightning Data Service before Apex, and mark an Apex method that only reads data `@AuraEnabled(cacheable=true)`.
- Pass data down through `@api` properties and up through `CustomEvent`. Never change an object that came from `@api` or `@wire`, and work on a shallow copy when you need to.
- Give every item in a `for:each` loop a `key`, and remove a listener added to `window` or `document` in `disconnectedCallback`.
- Read only the fields an Apex method returns, and treat a null field or an empty lookup as absent. Disable a save button while its call runs, and make sure every handler a template names exists in the class.
- Use base Lightning components and the Lightning Design System before custom markup and CSS.
- Put a component's logic in plain JavaScript or TypeScript modules and give each module Jest tests. A component whose logic lives in tested modules needs no render test.
- JavaScript and TypeScript use 2 spaces, double quotes and semicolons.

### Flows and validation rules

- A Flow's API name starts with `R1_`. The Flow has a description and entry conditions, every data and action element has a fault path, and no Get, Create, Update or Delete element sits inside a loop.
- A validation rule is named `R1_<FieldOrTopic>_<Condition>`. It has a description, an error message that tells the user how to fix the problem, and the bypass `NOT($Permission.R1_BypassValidationRules)`.

### Before you finish

- Run the formatter, the linter and the tests that the repo has, and fix what they report. Where the repo has no formatter, follow the formatting above.
- Say which checks you ran and which ones you could not run.

### Orgs and Git

- Never deploy to production or change anything in it. Deploy only to the org the person names, and only the files you changed.
- Ask before you run anything that changes or deletes data.
- Never put credentials, tokens or login URLs in code or in a commit.
- Follow the repo's `CONTRIBUTING.md` for branch names and pull request titles, and do not push to the default branch.

<!-- team-standards:end -->
