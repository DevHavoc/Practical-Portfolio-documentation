# 2. Testing a Unified Task List Form

A task list used to start in a wizard. The revised form puts employee selection and task editing on the same page. I built a 12-case test plan around what users could do without leaving that form and what they could still verify after saving.

## What I tested

The recorded layout check showed the **Employee** field, the **Tasks** section, and the **Save** and **Cancel** actions on one page. The form no longer showed the wizard labels, progress bar, or Back and Next buttons.

## Test design

| Area | Checks in the plan |
| --- | --- |
| Form and working state | Open the form, select an employee, add multiple tasks, and change one task's required flag independently. |
| Persistence | Save a list with required and optional tasks, reopen it, edit a task, and delete a task. |
| Validation | Require an employee, prevent a second list for the same employee, and preserve the form after a rejected save. |
| Access and reuse | Keep creation unavailable to a read-only profile. Copy tasks from an existing list and verify both records. |

### Gherkin example

```gherkin
Feature: Unified task list form

  Background:
    Given the user is authorized to create a task list
    And the user has opened the new task list form

  @CT-01 @ui
  Scenario: Open the unified form
    Then the Employee field and Tasks section are visible on the same page
    And the form offers Save and Cancel
    And wizard navigation is absent

  @CT-07 @persistence
  Scenario: Save required and optional tasks
    Given the user has selected an employee without a task list
    And the user has added one required and one optional task
    When the user saves and reopens the list
    Then both tasks retain their required or optional setting
```

## What I learned

The layout check was recorded. The rest of the table describes planned coverage. In particular, the test for recovering from a rejected save still needs a concrete validation rule and data that reliably triggers it. That distinction matters when a test plan is used as release evidence.

[QA index](README.md)
