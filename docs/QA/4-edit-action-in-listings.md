# 4. Testing the Edit Action Across Listings

Several listings opened the edit form when a user clicked a row. The change moved editing to a pencil button in the **Actions** column. I reused the same Gherkin scenarios across 11 screens, with the screen and expected form title as test data.

## What to check

With edit access, the pencil (`sap-icon://edit`) should be visible and open the selected record. The test checks the form title and one identifying value from the record, so opening the wrong row is detectable. With a standard read-only account, the list should remain available and the pencil should be hidden. Clicking a data cell should leave the edit form closed.

I recorded six screens as OK during the manual pass: Authorizations, Branches, Employees, Service Orders, Goals, and Contracts. The follow-up list included Task Lists, Work Locations, Work Schedules, Notifications, and Job Titles. The test inventory also needed to use **Employees**, the label found in the menu.

### Gherkin example

```gherkin
Feature: Edit records from a listing

  @CT-01 @ui
  Scenario Outline: Open the selected record with the pencil
    Given the user has edit access to "<listing>"
    And the listing contains two records with different identifiers
    When the user points to the pencil for the second record
    Then the Edit tooltip is visible
    When the user clicks that pencil
    Then the form title matches "<form>"
    And the form shows the second record's identifier

    Examples:
      | listing        | form               |
      | Authorizations | Edit Authorization |
      | Branches       | Edit Branch        |
      | Contracts      | Edit Contract      |

  @CT-02 @permissions
  Scenario: Keep the pencil hidden for a standard user without edit access
    Given a standard user can view the listing but has no edit access
    When the user opens the listing
    Then the records are visible
    And the Edit action is hidden

  @CT-03 @regression
  Scenario: Click a data cell
    Given the user can edit records in the listing
    When the user clicks a data cell outside the Actions column
    Then the listing stays open
    And the edit form stays closed
```

## What I learned

A Super profile can have access independently of its groups. That makes it the wrong account for checking whether a standard user loses the pencil when group-level edit access is turned off. I kept the accounts explicit in the test cases so the same observation could be interpreted against the correct permission model.

[QA index](README.md)
