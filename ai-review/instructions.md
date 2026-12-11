# Review rules

Claude follows these rules in every AI code review in this organization. They come from the team's Code Conventions and Guideline document. To change a rule, open a pull request on this file, and the change applies to every repo from the next review after it is merged.

## How to apply

- Apply the rules only to what the pull request adds or changes. Code that the pull request did not touch is not reported, even when it sits in the same file and breaks a rule. A file that the pull request adds is reviewed in full.
- A component that already exists on the base branch keeps its name. The naming rules and the `R1_` prefix apply only to components that the pull request creates.
- A rule written with "must" is a problem to fix before merging. A rule written with "should" is a suggestion, and it is dropped when the pull request description gives a sensible reason for doing it differently.
- Name the rule in each finding and say whether it is a must or a should.
- When the same rule is broken in several places, report the first place and list the others with it.
- When the repo has a formatter set up, such as a `.prettierrc` that uses `prettier-plugin-apex`, do not report indentation, spacing, line breaks or line length, because the formatter decides those.
- Limits that need counting, such as complexity or lines per method, are reported only when the code is clearly over the limit, together with the number you counted.
- Test coverage cannot be measured in a review. Report new behavior that no test covers, and do not state a coverage percentage.
- The rules are written for Salesforce code and metadata. In other code, such as scripts, workflows and documentation, only the rules under General that fit the language apply.
- The repo's root `CLAUDE.md` can add rules or change these for that repo, and it wins where the two differ. The part of that file between the `team-standards` markers is a short copy of these rules, so it never changes them.

## Severity

Every finding has one level. Pick it by what happens if the code is merged as it is.

| Level | When it applies | Badge |
|---|---|---|
| Critical | A security hole, lost or corrupted data, or code that will fail in production | `![Critical](https://img.shields.io/badge/Critical-b60205)` |
| High | A bug, or code that fails when it handles many records | `![High](https://img.shields.io/badge/High-d93f0b)` |
| Medium | A broken "must" rule that breaks nothing today, such as a name, a layer or a missing test | `![Medium](https://img.shields.io/badge/Medium-fbca04)` |
| Low | A broken "should" rule | `![Low](https://img.shields.io/badge/Low-0969da)` |

- Start every finding with the badge of its level, in comments on lines and in the summary. Copy the badge exactly as it is in the table, and put the name of the rule after it.
- A broken "should" rule is always Low. A broken "must" rule is Medium, unless it also fits the description of High or Critical, as SOQL inside a loop fits High.
- When a finding fits two levels, use the higher one.
- In the summary, list the findings from Critical to Low.

## Prefix

Everything the team creates must start with `R1_`. That covers Apex classes, interfaces, enums and triggers, Aura bundles, Visualforce pages and components, Flows, validation rules, custom objects, custom fields (on standard objects too), custom metadata types, custom settings, platform events, custom labels, custom permissions, permission sets and permission set groups, record types, Lightning pages, apps, tabs, email templates, static resources and named credentials.

- The prefix must be written exactly as `R1_` and be followed by a name in Pascal Case, as in `R1_AccountService`. Lightning Web Components use the lowercase `r1_`, as in `r1_accountLookup`.
- The prefix must not be repeated or combined with another prefix or namespace.
- Labels do not carry the prefix, and neither do the things inside a component: methods, variables, properties, inner classes, test methods, Flow resources and Flow elements.
- Standard metadata and metadata from a third-party package keep their names.
- In a repo whose `sfdx-project.json` sets a namespace, the namespace replaces the prefix.

## General

- The body of every `if`, `else`, `for`, `while` and `do` must be in braces, even when it is one statement.
- Dead code must be removed: unused variables, empty blocks and code that was commented out to keep it. A private method that nothing calls should be removed too.
- When the pull request deletes a method or class, nothing must still use it, and that includes `Type.forName`, Flows and Lightning components that call it through `@AuraEnabled`.
- The parameters and the return type of a method that is already in use must not change, and the new behavior goes in an overload or a new method.
- Recursion should be avoided unless the end condition is clear and the maximum depth is known. A trigger handler stops re-processing with a static `Set` of the record Ids it already handled.
- Logs must not contain credentials, tokens or personal data. Temporary `System.debug` lines should be removed before merging, and the ones that stay should set a logging level.
- Class members should come in this order: constants, static variables, instance variables, constructors, public methods, private methods, inner classes.
- A method should do one job. Repeated logic should move to a shared method, and deep nesting should become guard clauses with early returns.
- A class should have one responsibility, and it should depend on an interface where a direct dependency would force changes in many classes. Report design problems like these only when they are clear in the changed code, and say what to split or extract.

Complexity and size have a target and a hard limit, and lines that hold only comments or blanks do not count.

| Measure | Should stay at or under | Must not go over |
|---|---|---|
| Cyclomatic complexity of a method | 7 | 10 |
| Cognitive complexity of a method | 10 | 15 |
| Cyclomatic complexity of a class | 40 | 80 |
| Lines of code in a method | 30 | 50 |
| Lines of code in a class | 300 | 500 |
| Lines of code in a test class | 500 | 1000 |
| Methods in a class | 15 | 25 |
| Fields in a class | 10 | 15 |
| Parameters of a method | 3 | 4 |
| Nesting depth of control structures | 2 | 3 |

- When code goes over a limit, suggest the fix: smaller private methods with clear names, guard clauses, a Boolean method for a long condition, a wrapper class for many parameters, or a Map or strategy in place of a long `if` and `else` chain.
- A `@SuppressWarnings` for one of these limits must name the specific PMD rule, never all rules, and must have a comment above the method that explains why.

## Triggers

- An object must have one trigger, named `R1_<Object>Trigger`, that handles every event it needs, and a pull request must not add a second one.
- A trigger must only call its handler, with no SOQL, DML or business logic of its own.
- A handler must extend `R1_TriggerHandler` and be named `R1_<Object>TriggerHandler`. On an object that belongs to a managed package with its own trigger framework, such as Fonteva, the handler uses that framework.
- A handler must only route each event, and the business logic lives in service classes with one method for each behavior. The handler's only public methods must be the event methods it overrides from the framework, and any helper it needs must be private, so that nothing outside the trigger framework can call it. A public method on a handler that is not an overridden event method is a finding, even when it only returns the records to update.
- Trigger code must handle every record it receives, which can be 200 in one run, and must not read only `Trigger.new[0]` or the first item of a list.
- An after trigger must not update the same records that fired it, because that logic belongs in a before trigger.
- A Flow and a trigger must not do the same job for the same event on one object.
- A change that leaves a trigger bypass switched on, through `R1_TriggerSetting__mdt` or the `R1_BypassTriggers` custom permission, must say why and for how long.

## Apex

### Layers

Each class must belong to one layer and do only the job of that layer. Calls must only go down, from an entry point to a service and from a service to a selector.

| Layer | What it is | SOQL | DML |
|---|---|---|---|
| Entry point | Trigger handler, `@AuraEnabled` controller, REST resource, Batch or Queueable. It receives the input, checks it, calls a service and returns the result. | No | No |
| Service | The business logic, such as `R1_AccountService` | No, it calls a selector | Yes |
| Selector | Every query for one object, such as `R1_AccountSelector` | Yes | No |

### Sharing

- Every top-level class must declare `with sharing`, `without sharing` or `inherited sharing`.
- Entry points and selectors must use `with sharing`, which is also the default for every other class.
- Service and utility classes that are called from different contexts should use `inherited sharing`.
- A `without sharing` class must have a comment above it that explains why the code needs records the user cannot see.

### Security

- Code that reads or writes data for a user must enforce that user's permissions, with `WITH USER_MODE` in SOQL and `as user` or `AccessLevel.USER_MODE` in DML.
- `Security.stripInaccessible` should be used when the code has to drop the fields a user cannot access without failing the whole operation.
- Dynamic SOQL must use bind variables, for example through `Database.queryWithBinds`. A value that has to be concatenated must go through `String.escapeSingleQuotes`, and object and field names must be checked against a fixed list.
- Credentials, tokens and endpoints must not be written in the code, because they belong in Named Credentials.

### Queries and DML

- SOQL and DML must not run inside a loop. Query once, look records up with Maps and Sets, and run one DML statement per object and operation on a collection.
- A query must select only the fields the code uses and must filter with a selective `WHERE` clause, on indexed fields where possible.
- A query that can return many records should use a SOQL `for` loop, and a query that needs only some of the records should use `LIMIT`.
- Where it is acceptable that some records fail, the `Database` methods should be used with `allOrNone` set to false, and the result of each record checked.
- Setup objects such as User must not be changed in the same transaction as other objects, and an asynchronous job is the way to separate them.

### Exceptions

- A `catch` block must not be empty.
- Code should catch the most specific exception type it can handle and let the rest pass.
- Business errors should use custom exceptions named `R1_<Name>Exception`.
- An `@AuraEnabled` method must throw an `AuraHandledException` with a message the user can understand, and must call `setMessage` on it. Without `setMessage`, logs and tests only see "Script-thrown exception".
- A before trigger should show validation errors with `addError` on the record or the field.

### Asynchronous code

- Queueable should be used in place of `@future`, which is only for a simple callout or to avoid a mixed DML error, and large volumes belong in Batch Apex.
- A Schedulable class must only start a Batch or Queueable job and hold no logic.
- An asynchronous job must not be started from a loop, and the limits must be checked before a job is enqueued, for example `Limits.getQueueableJobs()` against `Limits.getLimitQueueableJobs()`.
- An asynchronous job must give the same result when it runs twice.

### Hardcoded values

- Record Ids must never be hardcoded, and the code uses the `DeveloperName` of the record type, queue or custom metadata record in their place.
- Fixed values should be named constants, text shown to users should be Custom Labels, and values an admin may need to change should be Custom Metadata.

### Formatting

New and changed Apex should follow this formatting. JavaScript and TypeScript have their own, under Lightning Web Components.

- Indentation is 4 spaces, with no tabs, and no spaces are left at the end of a line.
- Lines stay within 120 characters.
- The opening brace sits at the end of the line of its statement, after one space, and `} else {` and `} catch (...) {` stay on one line.
- One space follows `if`, `for`, `while`, `switch` and `catch`.
- Each statement is on its own line, and each declaration declares one variable.
- One blank line separates the members of a class, and there are never two blank lines in a row.
- An annotation goes on its own line above the class or method.
- Modifiers come in the order access, `static`, `final`. A class is declared with its access first, then `virtual` or `abstract`, then the sharing mode, as in `public with sharing class`.
- A call or a method signature that does not fit on one line breaks after the opening parenthesis. Each argument goes on its own line, indented by 4 spaces, and the closing parenthesis goes on its own line.
- A long chain or condition breaks before the operator, so the new line starts with `.`, `&&`, `||`, `?` or `:` and is indented by 4 spaces.
- SOQL keywords are in uppercase. A query that does not fit on one line goes on separate lines inside its brackets, and each clause starts its own line.
- Braces written on one line have a space inside them, as in `{ get; set; }`, and a comma in a type is followed by a space, as in `Map<String, Object>`.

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

## Tests

- New and changed behavior must have tests. The team's standard is 85% coverage in each class, from tests with assertions.
- Every test method must have assertions, and every assertion must carry a message that explains the failure. New tests should use the `Assert` class, such as `Assert.areEqual` and `Assert.isTrue`.
- Tests should cover the positive case, the negative case, boundary values and user permissions with `System.runAs`. A trigger must have a test with 200 records.
- Test data must be created inside the test, with a test data factory (`R1_TestDataFactory`) and `@TestSetup`. `SeeAllData=true` must not be used.
- Tests must not make real callouts and use `HttpCalloutMock` in their place.
- Asynchronous code must run between `Test.startTest()` and `Test.stopTest()`, so the job finishes before the assertions.
- Test data must satisfy the active validation rules. A rule must not be switched off to make a test pass.

## Naming

The name of a new class, trigger or other component must follow these rules. Names inside the code, such as methods, variables, properties and constants, should follow them.

- Names must be in English and say what the thing is for. A name that needs a comment to explain it should change: `notifyOwnerWhenTaskIsUpdated` is clear and `notifyUser` is not. A class name and a method name, read together as a call, must say what the call does. `R1_ContactService.updateContacts` does not, because it could change anything on a Contact. When a class is named only after an object and its methods do not say what they change, the class should be renamed after its one job, as in `R1_ContactAddressSyncService`, rather than every method getting a longer name. A vague name hides a class that does several jobs.
- Names should be easy to say, should avoid abbreviations and filler words such as Data, Info and Object, and should use one word for one concept. Common acronyms such as URL and HTTP are fine.
- A single-letter name should be used only for a loop index (`i`, `j`, `k`) or a variable that lives for up to three lines. A variable name should stay under 30 characters.

| Apex | Rule | Example |
|---|---|---|
| Class | `R1_`, a noun in Pascal Case, and the suffix for its job | `R1_AccountService` |
| Test class | The class under test plus `_Test`, one test class per class | `R1_AccountService_Test` |
| Test support class | Ends in `Factory` or `Mock` | `R1_AccountCalloutMock` |
| Interface | `R1_I` and the behavior it defines | `R1_INotifiable` |
| Enum | `R1_` and a singular name, with values in uppercase SNAKE_CASE | `R1_Priority { LOW, MEDIUM, HIGH }` |
| Method | A verb in camelCase | `selectByIds` |
| Test method | `should<ExpectedBehavior>_When<Condition>` | `shouldSendNotification_WhenPriceIsUpdated` |
| Property, parameter, local variable | camelCase | `greetingMessage` |
| Constant | `static final` in uppercase SNAKE_CASE | `MAX_CLASS_SIZE` |
| Collection | A plural noun. Maps are named `valuesByKey` and sets of Ids end in `Ids`. | `accountsById`, `accountIds` |
| Boolean | Starts with `is`, `has` or `can` | `isEnrolled` |

- The class suffixes are `Trigger`, `TriggerHandler`, `Service`, `Selector`, `Wrapper` for a model or wrapper, `Ws` for SOAP, `Rest`, `EmailHandler`, `Future`, `Batch`, `Schedulable`, `Queueable`, `Exception` and `Factory`. A class must not combine several suffixes.
- Method verbs have fixed meanings: `select` queries the database, `get` returns a value that is already in memory, `create`, `update` and `delete` run that DML, `validate` checks rules and reports errors, `is`, `has` and `can` return a Boolean, and `to` converts a value to another type.
- A method name must not hide a side effect. A method that selects a contact and creates one when it finds none is `selectOrCreateContactByFullName`.

| Metadata | Rule | Example |
|---|---|---|
| Custom object | `R1_` and a singular name in Pascal Case, with the plural label and the description filled in | `R1_AssignedTruck__c` |
| Custom field | `R1_` and a name in Pascal Case, with a description of what it is for and how it is filled | `R1_Priority__c` |
| Checkbox field | Starts with `Is`, `Has` or `Can` | `R1_IsActive__c` |
| Date or Date/Time field | Ends in `Date` or `DateTime` | `R1_ContractEndDate__c` |
| Lookup or master-detail field | Named after the related object, without `Id` | `R1_AssignedTruck__c` |
| Custom metadata type | Singular name | `R1_TriggerSetting__mdt` |
| Custom label | Named after the purpose of the text, not the text | `R1_AccountSaveSuccess` |
| Custom permission | Named after what it allows | `R1_BypassTriggers` |
| Permission set | Named after a job function, not a person or a team | `R1_SalesOperations` |
| Platform event | Past tense | `R1_OrderShipped__e` |
| Lightning Web Component | Folder and files named `r1_<camelCase>`, with no `Cmp` suffix | `r1_accountLookup` |
| Aura bundle and Aura event | `R1_<PascalCase>` and `R1_<Name>Evt` | `R1_AccountSelectedEvt` |
| Visualforce page and component | `R1_<ObjectOrController><Description>`, and components end in `Cmp` | `R1_AccountViewSalesRep` |

- In a Lightning Web Component, the JavaScript class is in Pascal Case without the prefix, `@api` properties are in camelCase, event handlers start with `handle`, and custom event names are all lowercase, such as `accountselected`.
- New user interface should be a Lightning Web Component, and Visualforce needs a reason such as rendering a PDF.

## Flows

A new Flow's API name must start with `R1_`, and its label must follow the pattern for its type. The API name should be `R1_` plus the label with spaces and special characters replaced by underscores, as in `R1_Record_Trigger_Order_Before_Save`.

| Flow type | Label |
|---|---|
| Screen Flow | `Screen Flow: <Object> <Description>` |
| Record-triggered | `Record-Trigger: <Object> Before Save`, `After Save` or `Before Delete` |
| Schedule-triggered | `<Object> Schedule: <Description>` |
| Platform event-triggered | `Platform Event-Trigger: <Description>` |
| Autolaunched (subflow) | `Subflow: <Description>` or `Subflow: <Object> Handler` |
| Other types | `<Flow Type>: <Description>` |

- Resources should be named `<prefix>_<ShortDescription>`. Variables use `varB_` (Boolean), `varC_` (currency), `varD_` (date), `varDT_` (date and time), `varMSP_` (multi-select picklist), `varN_` (number), `varP_` (picklist), `varR_` (record or record collection) and `varT_` (text). Formulas use `forB_`, `forC_`, `forD_`, `forDT_`, `forN_` and `forT_`. The others are `con_` for constants, `textT_` for text templates, `choice_`, `recChoice_`, `picChoice_` and `colChoice_` for choices, and `stage_` for stages. The variable that receives the record Id is named `recordId`.
- An element's label should say what it does, such as "Get Leads", "Set Stage to Closed Won" or "Loop Through Opportunities". A Decision is worded as a question and its outcomes as answers.
- Get, Create, Update and Delete Records elements must not sit inside a loop. The Flow adds the records to a collection and runs one operation after the loop.
- A record-triggered Flow must have entry conditions, and there should be one record-triggered Flow per object and event.
- A Flow must not have more than 50 elements, and a larger Flow is split into subflows. Repeated logic should move to a subflow too.
- Every data element and action element must have a fault path that logs the error or notifies someone.
- The Flow, and each element that is not trivial, must have a description.
- The entry conditions should check the `R1_BypassTriggers` custom permission, so the Flow can be skipped during a data migration.
- A before-save Flow should be used to update fields on the same record, and an after-save Flow for everything else. Complex logic, high volumes and anything that needs unit tests should be Apex.

## Validation rules

- The name must be `R1_<FieldOrTopic>_<Condition>`, as in `R1_CloseDate_NotInPast`.
- The rule must have a description that gives the business reason.
- The error message must tell the user what is wrong and how to fix it, without technical terms or Ids. It should show on the field when the rule is about one field.
- The formula must not hardcode record Ids, user Ids or profile names, and uses `$RecordType.DeveloperName`, `$CustomMetadata` or `$Label` in their place.
- The formula must include the bypass `NOT($Permission.R1_BypassValidationRules)`, and never a bypass by profile name or user Id.
- The formula must handle blank values with `ISBLANK`.
- The formula should use `ISNEW`, `ISCHANGED` or `PRIORVALUE` so that it only checks the cases that need it and old records can still be saved.
- The formula should stay short, and a long one belongs in a Flow or in Apex.

## Comments

- Every class must start with an ApexDoc header that says why the class exists. The header should be one or two sentences of plain text, with no HTML tags such as `<p>`, and should not retell the business process, the history of the change or what other systems do, because that belongs in the pull request and the ticket. A header of more than two sentences is a finding. `@group` and `@example` are added only when they help. The header of a test class reads "Test class of {@link ClassName}" and uses the same `@group` as the class it tests.
- ApexDoc should not carry the author, dates or a list of changes, because Git already has them.
- Public and global methods should have an ApexDoc comment that says why the method exists, with one `@param` line for each parameter and a `@return` line when it returns something.
- A comment should explain why the code is there or why it is done that way. A comment that repeats what the code or a name already says should be removed.
- A workaround for a platform limit or bug should have a comment with a ticket number or a link, and a `TODO` should have a ticket number.
- A variable whose purpose is hard to see should have a short comment.

## Lightning Web Components

These rules follow Salesforce's [best practices for Lightning Web Components](https://developer.salesforce.com/docs/platform/lwc/guide/get-started-best-practices.html) and are not in the Code Conventions and Guideline document yet. Where the repo runs ESLint with `@salesforce/eslint-config-lwc`, leave what ESLint reports to ESLint.

### Data

- A component should read and write records through Lightning Data Service when it can do the job. The first choice is the `lightning-record-form`, `lightning-record-edit-form` and `lightning-record-view-form` base components, then a wire adapter such as `getRecord` or GraphQL, and Apex comes last.
- Apex should be used for what Lightning Data Service cannot do, such as objects the User Interface API does not support (Task and Event), a list of records picked by criteria, or several records saved in one transaction.
- An Apex method that only reads data should be marked `@AuraEnabled(cacheable=true)`.
- `getRecord` should ask for the fields the component uses and not for a layout, and `getRecordUi` should not be used when the component needs only record data.
- A query behind a component should set a `LIMIT` and page through large results.
- A component should not call the server to filter or sort data it already holds.
- Components that need the same data should share it through properties and events, or through one component that loads it, so that each one does not call the server on its own.
- Data the user may never look at should load only when it is needed, for example inside a `lightning-tab` or behind conditional rendering.
- After Apex changes data, the component should refresh what it shows, with `refreshApex()` for wired Apex data and `notifyRecordUpdateAvailable()` for records that Lightning Data Service holds.

### Communication

- A parent should pass data to a child through `@api` properties, and a child should tell its parent through events. Lightning Message Service should be used only between components that have no common parent the team controls.
- An `@api` property should be preferred over an `@api` method.
- A component should dispatch `CustomEvent`, with `bubbles` and `composed` left as false unless the event has to cross components. An event with both set to true becomes part of the component's public interface and needs a name that is unique everywhere.
- The `detail` of an event should hold primitive values. An object or array is copied before it goes in `detail`, a record is passed by its Id, and an object that came from `@api` or `@wire` should never go in `detail`.
- An object received through `@api` or `@wire` is read-only and must not be changed. The component works on a shallow copy made with the spread syntax or `Object.assign()`, and should not deep-copy with `JSON.parse(JSON.stringify())`.
- A component offered in Lightning App Builder should work on its own, without needing another component on the page.

### Rendering

- Every item in a `for:each` or `iterator` loop must have a `key` that is unique in the list.
- A long list should be paged, or should reuse a fixed number of item components, so that it does not render every record.
- A listener added to `window`, `document` or anything else outside the component must be removed in `disconnectedCallback`.
- The component should change what the user sees through fields and getters in the template. Direct DOM changes with `setAttribute`, `classList` or `style` should be used only when the template cannot express the change.
- A value that can be worked out from another field should be a getter and not a second field, and fields that change together should be grouped in one object.
- Logic that is not about the user interface should live in a separate module, so that it can be tested and reused without the component.
- Navigation should use `NavigationMixin` from `lightning/navigation` and not `window.location`.
- `console` calls should be removed before merging.

### Look and accessibility

- Base Lightning components and the Lightning Design System should be used before custom markup, custom CSS or a user interface library such as Bootstrap.
- Icons should come from `lightning-icon` and `lightning-button-icon` where one fits.
- Interactive elements should have labels and the accessibility attributes that screen readers need.
- Other images should have fixed dimensions and should not be larger than the size they are shown at.

### Libraries

- A third-party library should be added only when the browser and the platform cannot do the job, which rules out most uses of jQuery, Lodash and Moment.
- A library the component does need should be loaded as an LWC module, or from a static resource with `lightning/platformResourceLoader`, in its minified form.
- Another component framework, such as React, should not be used inside a component.

### Jest tests

- Every new component should have a Jest test.
- A test should check what the component does from the outside. It sets public properties and fires events, then checks the rendered DOM and the events the component dispatches.
- `@api` should not be added to a property or method only so that a test can reach it.

### Formatting

JavaScript and TypeScript should use 2 spaces for indentation, double quotes for strings and a semicolon at the end of each statement, with lines within 120 characters.

## Additions

These rules are not in the Code Conventions and Guideline document yet.

- A method must not be made `public` or given `@TestVisible` only so that a test can call it. Tests go through the public methods of a class, and logic that needs its own test moves to a class where it is part of the public interface. For each method that the pull request adds as `public` or `global`, or changes from `private`, check what calls it: when only test classes do, and it is not an interface or framework method, report it. A `@TestVisible` field or constructor is fine.
- A new metadata file must declare the newest API version the repo uses, which is `sourceApiVersion` in `sfdx-project.json`, and must not keep an older version copied from a neighboring file. `sourceApiVersion` should be kept at the latest Salesforce release, and a pull request that wants a newer version raises it in `sfdx-project.json` in the same change, so the new files and the project agree.
- A new Apex class behind a user interface, meaning a class with `@AuraEnabled` methods or the controller of a Visualforce page, must get Apex class access in a permission set or a profile in the same pull request.
- Tests must not depend on data or setup that happens to exist in the org, such as existing records, the currency setup, default record types or features that are switched on. A test creates or mocks what it needs, so it passes in an empty org.
- `System.LimitException` cannot be caught, so code must stay inside the governor limits and must not rely on a `try` and `catch` to recover from one.
- A class or method that a test replaces with a mock must be declared `virtual`, because Apex classes and methods cannot be extended or overridden by default.
- A Batch class, and any other job or script that changes or deletes many records in one run, should have a dry-run mode that is chosen by a parameter. In that mode the job runs the same query and the same logic, makes no DML, callouts or emails, and reports what it would have changed. A test should prove that the dry run writes nothing. This is for jobs that are started to process many records, and not for trigger or service code that handles the records of one save.
- A comment should not name other classes, methods, fields or triggers, because a rename makes the comment wrong. ApexDoc links such as `{@link}` and `@see` are fine.
- Only a pure function, whose result depends only on its parameters and which reads and changes nothing else, may be a static method. A method that runs SOQL, DML or a callout, or calls a selector or service that does, must be an instance method, and the class that uses it should receive the object through its constructor so that a test can pass a mock. Static methods cannot be mocked, so every caller and every test is forced to run the real query. For each new static method, check its body and what it calls for a query, a DML statement, a callout or a selector or service call. This does not apply to constants or to static variables such as a recursion guard. A service should also run its DML through a DML class it receives in the same way, so that its unit tests need no real DML.
- Each test should be either a unit test or an end-to-end test. A unit test replaces the selectors and the DML of the class under test with mocks, saves nothing to the database and runs fast. An end-to-end test saves real records so that the trigger and everything behind it run, belongs in the test class of the trigger or its handler, and runs inside `System.runAs` as a user created in the test with the profile or permission sets of the people who use the feature. A test that does real DML without `System.runAs`, or with `System.runAs` on the running user, should be reported, because it is as slow as an end-to-end test and proves nothing about permissions.
