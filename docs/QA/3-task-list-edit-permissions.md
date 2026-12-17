# 3. Saving Task List Edits Without Creation Access

Opening a task list for editing worked with view, edit, and save access. Saving the change produced an access error when creation access was disabled.

## Reproduction

I used an existing list and a profile with **View Tasks**, **Edit Tasks**, and **Save Tasks** enabled and **Create Tasks** disabled. I changed a task description, clicked Save, and reopened the same list.

| Expected | Observed |
| --- | --- |
| The authorized edit is saved. The updated description appears after reopening the list. Creation remains unavailable. | The system displayed **“Acesso negado”** (“Access denied”). The reopened list still showed the previous description. |

### Gherkin example

```gherkin
Feature: Task list edit permissions

  @CT-01 @permissions
  Scenario: Save an existing list without creation access
    Given the user can view, edit and save task lists
    And the user has no task list creation access
    When the user changes a task description and saves the existing list
    Then the reopened list shows the updated description
    And the new-list action is unavailable

  @CT-02 @regression
  Scenario: Keep editing unavailable to a read-only profile
    Given a standard user can view the task list but has no edit access
    When the user opens the list
    Then the user can view the list
    And the Edit action is unavailable
```

## What I learned

In a permission defect, “save failed” leaves too many questions open. The exact message, permission combination, and value after reopening gave the team a reproducible report. The browser result established the symptom. The authorization check responsible for it still needed investigation.

[QA index](README.md)
