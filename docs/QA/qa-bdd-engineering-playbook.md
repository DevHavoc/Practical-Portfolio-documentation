# 🧪 Quality Assurance & BDD Engineering Playbook

Documenting my practical journey into **Quality Assurance (QA)**, **Behavior-Driven Development (BDD)**, and **Test Automation** using **Gherkin** and **Cucumber** — including my initial mistakes, mental model shifts, and lessons learned.

---

## 🎯 Why QA & Engineering Mindset?

Coming from a **FullStack Software Engineering** background (`.NET`, `C#`, `SAPUI5`, `SQL`, `Clean Architecture`), approaching Quality Assurance means looking beyond UI symptoms and validating the complete system behavior:

```text
Business rule → Gherkin scenario → Step definition → Observable result
```

My goal is to bridge **business requirements** and **automated verification** through scenarios that can be reviewed with stakeholders before automation.

---

## 🧩 Core Concepts: Gherkin & Cucumber

### 1. Dual-Layer Architecture
* **Gherkin (`.feature` files):** A structured, human-readable domain language (`Given / When / Then`) that describes *what* the system should do using domain language. A scenario can describe visible UI behavior when the interface itself is part of the requirement.
* **Step Definitions (Automation Layer):** Code bindings that connect scenario steps to actions and assertions. A binding can use tools such as Playwright to interact with a browser.

### 2. Anatomy of a `.feature` File

| Keyword | Role | Mental Model |
| :--- | :--- | :--- |
| **`Feature`** | High-level capability under test | What business value is being delivered? |
| **`Background`** | Shared preconditions across scenarios | What state must exist before each scenario in this feature or rule? |
| **`Scenario`** | Single behavioral test case | One specific rule, flow, or outcome. |
| **`Given`** | Initial context | Where am I, and what is already set up? |
| **`When`** | Action or event | What single action does the user perform? |
| **`Then`** | Expected outcome | What observable result proves it worked? |
| **`Scenario Outline`** | Data-driven test template | Running the same behavior against multiple `Examples`. |
| **`@tags`** | Execution & traceability metadata | Filtering suites (`@smoke`, `@regression`, `@CT-01`). |

---

## 📝 My Learning Log: First Attempts & Common Pitfalls

Transitioning from writing backend/frontend code to designing behavioral tests required shifting how I structure requirements. Here are the exact mistakes I made in my first drafts and how I fixed them:

### 1. Confusing Traditional Test Cases with Gherkin
* **Initial Mistake:** Writing imperative, numbered step-by-step instructions (`Preconditions -> Step 1, 2, 3 -> Expected Result`). While valid for manual test management tools, Cucumber cannot parse this format.
* **Lesson Learned:** I rewrote the numbered instructions as scenarios. The steps describe context, action and outcome using Gherkin keywords such as `Given`, `When`, `Then`, `And` and `But`.

### 2. Mixing Preconditions (`Given`) with Actions (`When`) and Assertions (`Then`)
* **Initial Mistake:** Starting a test with *"Given I fill in all fields..."* or stacking multiple actions inside `Then` (*"Then when I click Save it registers..."*).
* **Lesson Learned:** Keep strict separation of concerns:
  * **`Given`** = World state *before* the test starts (e.g., *"Given I am authenticated and on the New Goal screen"*).
  * **`When`** = The user action being tested (e.g., *"When I fill in the form and click Save"*).
  * **`Then`** = The observable outcome (e.g., *"Then the goal should be registered"*).

### 3. Structural Syntax Errors in `.feature` Files
* **Initial Mistake:** Placing a `Scenario` title above the `Feature` block, forgetting `# language: pt` for localized keywords, and labeling tests with `CT-01:` instead of `Scenario:`.
* **Lesson Learned:** A feature file has one `Feature` declaration. An optional `Background` sets up shared context before scenarios. A single example can use `Scenario` or `Example`. For data-driven cases, use `Scenario Outline` with `Examples`. I use tags such as `@CT-01` for traceability.

### 4. Thinking "Inside-Out" Instead of "Outside-In"
* **Initial Mistake:** Focusing too early on UI implementation details or non-existent legacy buttons from before a screen refactoring.
* **Lesson Learned:** Always analyze a PBI through **Before vs. After** business impact:
  1. **UI & Structural Rules:** What was removed or consolidated?
  2. **Happy Path (*Caminho Feliz*):** End-to-end flow with valid inputs.
  3. **In-Page State Changes:** Adding, editing, and deleting items without losing form data.
  4. **Validation & Regression:** Empty required fields, invalid date ranges, preserving user input on error, and access permissions.

---

## 💻 Practical Case Study: Wizard-to-Single-Form Refactoring

### Problem Context
Refactoring a legacy multi-step **Goal Registration Wizard** into a **Unified Single-Page Form**, eliminating step-by-step navigation and progress bars while preserving all existing business rules, validations, and access permissions.

## Code example

The following Gherkin specification is a portfolio example. Step definitions and an automated run are still pending.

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

  @CT-04 @validation @regression
  Scenario Outline: Validate required fields and preserve user input on error
    Given I have entered valid values in the form, including an approval metric
    When I submit the form with "<missing_field>" cleared
    Then the system should prevent saving and display "<error_message>"
    And the other entered values and metrics should remain in the form

    Examples:

      | missing_field | error_message               |
      | Employee      | Employee field is required  |
      | Title         | Title field is required     |
      | Description   | Description is required     |
      | Start Date    | Start Date is required      |
      | End Date      | End Date is required        |
```

---

## 🛠 QA & Testing Roadmap

* [x] **BDD Fundamentals & Gherkin Syntax** (`Feature`, `Background`, `Scenario Outline`, `Tags`)
* [x] **Test Case Design & PBI Analysis** (Happy Path, Boundary Analysis, State Persistence, Regression)
* [ ] **Cucumber Step Definitions** (C# / Reqnroll & JavaScript / Cucumber.js)
* [ ] **End-to-End UI Automation** (Playwright)
* [ ] **API Testing & CI/CD Integration** (REST API validation & automated smoke runs on GitHub Actions)

---

## References

- [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)
- [Author and contact links](../../README.md#-author--connect)
