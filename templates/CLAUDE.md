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
- A class name and a method name, read together as a call, say what the call does. Name a service after its one job when a call such as `R1_ContactService.updateContacts` would not.

### Structure

- An object has one trigger, `R1_<Object>Trigger`, which only calls its handler. The handler extends `R1_TriggerHandler` and only routes each event to a service method. Its only public methods are the event methods it overrides, and its helpers are private.
- Each class does the job of one layer. Entry points (trigger handlers, `@AuraEnabled` controllers, REST resources, Batch and Queueable classes) call services, services hold the logic and the DML, and selectors hold the queries.
- Only pure functions are static. A method that queries, runs DML or makes a callout is an instance method that its caller receives through the constructor, so tests can mock it, and a service runs its DML through a DML class it receives the same way.
- All code handles 200 records at a time, with no SOQL or DML inside a loop.
- A method stays within 50 lines, 4 parameters, 3 levels of nesting and a cyclomatic complexity of 10.
- Nothing is hardcoded. Record Ids come from a `DeveloperName`, fixed values are named constants, text shown to users is in Custom Labels, values an admin may change are in Custom Metadata, and endpoints and credentials are in Named Credentials.
- New metadata uses the API version in `sfdx-project.json`, which should be the latest Salesforce release. To use a newer version, raise it in `sfdx-project.json` in the same change. A new class behind a user interface gets class access in a permission set in the same change.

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
- Create test data inside the test, with the test data factory and `@TestSetup`. Never use `SeeAllData=true`, and never depend on records or setup that already exist in the org.
- Use `HttpCalloutMock` for callouts, and run asynchronous code between `Test.startTest()` and `Test.stopTest()`.
- Never make a method `public` or put `@TestVisible` on it only so a test can call it. Test through the public methods of the class.
- Write each test as a unit test that mocks the selectors and DML and saves nothing, or as an end-to-end test in the trigger handler's test class that saves real records inside `System.runAs` as a user with the permissions of the people who use the feature.

### Asynchronous code

- Use Queueable in place of `@future`, and Batch Apex for large volumes. A Schedulable class only starts a job.
- Never start a job from a loop, and write a job so that running it twice gives the same result.
- Give a Batch class, and any other job or script that changes or deletes many records in one run, a dry-run mode that is chosen by a parameter. A dry run does the same query and logic, makes no DML, callouts or emails, and reports what it would have changed. Add a test that proves it writes nothing.

### Comments

- Every class starts with an ApexDoc header of one or two plain-text sentences that says why the class exists, with no author, date, HTML tags or retelling of the business process. Public methods get ApexDoc with `@param` and `@return`, and the header of a test class reads `Test class of {@link ClassName}`.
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
    public List<Account> selectByIdsAndState(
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
- Use base Lightning components and the Lightning Design System before custom markup and CSS.
- Write a Jest test for every new component.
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
