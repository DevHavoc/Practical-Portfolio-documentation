# 6. Checking Whether the Super Flag Persists

The user-edit form showed a Super toggle and let the tester change it from off to on. The save notification said the update had succeeded. Reopening the same record showed why the notification alone was a poor test result.

## Expected and observed

| Expected if the actor is authorized to change the flag | Observed |
| --- | --- |
| The flag remains on after saving and reopening the same user. | The screen displayed **“Atualizado com sucesso!”** (“Updated successfully”). The reopened user still had the flag off. |

This is a failed persistence check under the rule that editing is allowed to change the flag. The recorded UI behavior is also useful if the business rule goes the other way. In that case, the form should present the flag as read-only or omit the edit control so the user knows what can be saved.

### Gherkin example

```gherkin
Feature: Super flag in user editing

  @CT-01 @persistence
  Scenario: Activate the Super flag
    Given the actor is authorized to change the Super flag
    And the selected test user has the flag off
    When the actor turns the flag on and saves the user
    Then reopening the same user shows the flag on
```

## What I learned

I keep the before value, the exact message, and the value after reopening in the result. The recording establishes what the user saw. It leaves open which part of the application dropped or ignored the change.

[QA index](README.md)
