# 1. QA and BDD Engineering Playbook

From a full-stack background in .NET and SAPUI5, I started applying QA and BDD to business workflows I could exercise in a browser. I use Gherkin to agree on what should happen before deciding how to test it or whether to automate it.

## How I write a scenario

1. Start with the business rule and identify where a user can observe the outcome.
2. Put the starting state in `Given`, the action in `When`, and the observable result in `Then`.
3. Use a shared `Background` for preconditions that apply to every scenario. Use a `Scenario Outline` when the same behavior needs to be checked on several screens or with several sets of data.
4. Keep the acceptance criteria short. Record the test account or role, environment, build, actual result, and evidence in the execution notes.

A `.feature` file holds the specification. Cucumber step definitions bind those steps to executable actions and assertions. I tag the example scenarios with test case IDs so an execution result can point back to the specification.

## What changed in my drafts

- My first drafts read like numbered click instructions. They worked as manual procedures, but some steps mixed prerequisites, actions, and checks. Rewriting them in Gherkin made it easier to spot missing expected outcomes.
- I started checking whether a field still existed before copying steps from an older screenshot. A selector that disappeared after a redesign can make an otherwise plausible test impossible to execute as written.
- I now record the exact response and recheck the saved record when persistence matters. A success notification can be visible even when the change disappears after reopening the form.

## Example: Unified goal registration form

The old form used a wizard. In this example, the goal details, validity period, and approval metrics belong on a single page. Both the saved record and the form state matter when the user adds or edits metrics.

## Code example

These scenarios are a portfolio specification. They have no step definitions or automated run.

```gherkin
Feature: Unified goal registration

  Background:
    Given the user is authorized to register goals for an active organization
    And the user has opened the new goal form

  @CT-01 @ui
  Scenario: Open the unified form
    Then the form displays the goal details, approval metrics and validity period on one page
    And the Save and Cancel actions are available
    And wizard navigation is absent

  @CT-02 @happy-path
  Scenario: Save a goal
    When the user saves a complete goal titled "Onboarding completion"
    Then "Onboarding completion" appears in the goals list

  @CT-03 @form-state
  Scenario: Edit metrics while retaining the goal details
    Given the user has selected an employee and entered a title
    And the form contains the metrics "Attendance" and "Punctuality"
    When the user adds "Schedule Compliance", renames "Attendance" to "Full Attendance", and removes "Punctuality"
    Then the metrics list contains "Schedule Compliance" and "Full Attendance"
    And the employee and title remain populated
```

## Further work

The case studies in the [QA index](README.md) cover manual validation and test design. My next automation steps are to bind a small set of stable scenarios in Cucumber.js or Reqnroll, then exercise the browser and API flows in CI.

## References

- [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)
- [Author and contact links](../../README.md#-author--connect)
