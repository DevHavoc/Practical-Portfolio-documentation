# 1. Quality Assurance & BDD Engineering Playbook

I came to QA from full-stack development with .NET, C#, SAPUI5, SQL, and Clean Architecture. This playbook records what I learned while turning business requirements into Gherkin scenarios and preparing those scenarios for automation with Cucumber.

## Why I use Gherkin

When something looks wrong in the UI, I start with the business rule and work out what would prove it holds. Gherkin gives me something I can review with the people who define the requirement before I write any automation.

```text
Business rule → Gherkin scenario → Step definition → Observable result
```

## Gherkin and Cucumber

I write the expected behavior in a `.feature` file using `Given`, `When`, and `Then`. If the requirement is about the interface, the scenario describes what the user should see or be able to do.

Step definitions are the code that runs the steps and checks their results. A step definition can use Playwright to operate the browser and make an assertion.

### What goes in a feature file

| Keyword | Use |
| --- | --- |
| `Feature` | Names the capability being tested and the business value it delivers. |
| `Background` | Sets up the state shared by the scenarios in a feature or rule. |
| `Scenario` | Describes one rule, workflow, or expected outcome. |
| `Given` | Describes the state that exists before the action. |
| `When` | Describes the action or event under test. |
| `Then` | Describes the observable result that shows whether the behavior worked. |
| `Scenario Outline` | Runs the same behavior with each set of data in `Examples`. |
| `@tags` | Filters suites or links runs to cases, such as `@smoke`, `@regression`, and `@CT-01`. |

## What I changed in my first drafts

### Numbered instructions and Gherkin

My first drafts followed a manual test template with preconditions, numbered instructions, and an expected result. That was useful in the test management tool. To make the same case readable by Cucumber, I rewrote it using `Given`, `When`, `Then`, `And`, and `But`.

### Separating setup, actions, and checks

I used to write “Given I fill in all fields” and put the click on Save in the `Then`. Reading the steps back made it clear that the setup, the action, and the check needed their own lines.

- `Given I am authenticated and on the New Goal screen` establishes the starting point.
- `When I fill in the form and click Save` describes the action under test.
- `Then the goal should be registered` states the expected result. In the example below, I verify this by looking for the goal in the list.

### Feature file syntax

I put a scenario above its feature, left out `# language: pt` when using Portuguese keywords, and used `CT-01:` as a scenario header. I learned to start with a single `Feature`, add an optional `Background` for shared setup, and use `Scenario` or `Example` for an individual case. For data-driven cases I use `Scenario Outline` with `Examples`. A tag such as `@CT-01` preserves the link to the test case.

### Testing a screen after a redesign

I initially spent time looking for old wizard buttons before checking what the redesign was supposed to change. Now I compare the old and new workflows and write down the behaviors I need to verify.

1. Check which parts of the screen were removed or consolidated.
2. Complete the workflow with valid data.
3. Add, edit, and delete items in the form and check that the other inputs stay populated.
4. Test empty required fields, invalid date ranges, whether input survives a validation error, and which actions each profile can access.

## Case study: Moving goal registration to one form

The goal registration workflow used a multi-step wizard. The single-page version removed the progress bar and step navigation. The test design also covered the existing business rules, validation, and access permissions.

## Code example

I wrote the scenarios below as a portfolio example. Step definitions and an automated run are still pending.

```gherkin
# language: en
Feature: Unified Goal Registration Form
  As an authenticated system user
  I want to register a new goal on a single unified screen
  So that I can complete the workflow faster without multi-step Wizard navigation

  Background:
    Given I am authorized to register goals for an active organization
    And I am on the new goal form

  @CT-01 @ui @smoke
  Scenario: Validate unified form layout and Wizard removal
    Then the goal details, approval metrics and validity period should be visible on one page
    And the form should offer Save and Cancel actions
    But the form should not display wizard navigation

  @CT-02 @happy-path
  Scenario: Successfully register a complete goal
    When I submit a complete goal titled "Onboarding completion"
    Then the application should confirm that the goal was saved
    And "Onboarding completion" should appear in the goals list

  @CT-03 @metrics @state
  Scenario: Manage multiple approval metrics without losing form data
    Given I have already filled in the "Employee" and "Title" fields
    When I add the metrics "Schedule Compliance", "Attendance", and "Punctuality"
    And I edit the metric "Attendance" to "Full Attendance"
    And I remove the metric "Punctuality"
    Then the metrics table should display only "Schedule Compliance" and "Full Attendance"
    And the "Employee" and "Title" fields should remain populated
```

## Testing roadmap

* [x] **BDD Fundamentals & Gherkin Syntax** (`Feature`, `Background`, `Scenario Outline`, `Tags`)
* [x] **Test Case Design & PBI Analysis** (Happy Path, Boundary Analysis, State Persistence, Regression)
* [ ] **Cucumber Step Definitions** (C# / Reqnroll & JavaScript / Cucumber.js)
* [ ] **End-to-End UI Automation** (Playwright)
* [ ] **API Testing & CI/CD Integration** (REST API validation & automated smoke runs on GitHub Actions)

## References

- [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)
- [Author and contact links](../../README.md#-author--connect)
