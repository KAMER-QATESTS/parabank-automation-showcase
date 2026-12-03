
# ParaBank QA Automation Framework

> **Full source code is in a private repository.**  
> Read-only access available on request for interviewers.

---

## What This Project Is

A production-grade test automation framework built from scratch over 18 months,
testing ParaBank — a demo banking application by Parasoft.

Architecture and all design decisions are documented below.

---

## Tech Stack


| Layer            | Technology |
|------------------|---|
| Language         | Java 22 |
| Test Framework   | TestNG |
| UI Automation    | Selenium WebDriver 4 |
| API Testing      | REST Assured |
| BDD              | Cucumber + Gherkin  |
| Build Tool       | Maven (multi-module) |
| CI/CD            | GitHub Actions + Jenkins |
| Reporting        | Allure + ExtentReports |
| Test Management  | Jira + Confluence |
| Containerisation | Docker |

---

## Architecture — 4 Maven Modules

```text
pom.xml (parent)
├── core-framework
│   └── (WebDriver, Config, Base classes, Listeners)
├── shared-domain-objects
│   └── (Reusable domain models — Account, Customer, Transaction)
├── shared-resources
│   └── (Config files, Test data)
└── test-projects/parabank-tests
    └── (Full test suite — UI, API, Hybrid, E2E,BDD )
```

👉 [Full Architecture Documentation](docs/architecture.md)
👉 [Click here to view Java Code Snippets](java-evidence/code-snippets.md) 
-----

## Test Coverage

|Layer       |Count   |Groups                   |
|------------|--------|-------------------------|
|UI Tests    |60+     |smoke, sanity, regression|
|API Tests   |25+     |contract, business       |
|Hybrid Tests|5       |e2e, business            |
|E2E Tests   |3       |canary, regression       |
|**Total**   |**~120**|                         |

-----

## Key Design Decisions

### Application Behaviour Analysis

During testing, discovered that ParaBank’s form login accepts any non-empty
credentials (known demo app behaviour). Adapted test strategy accordingly —
negative login tests use the REST API endpoint which enforces proper validation.

### Contract vs Business Split

Demo server is shared and unstable. Contract tests check API format — safe for CI.
Business tests check financial logic — run locally with controlled data.

### RetryAnalyzer

Retries only environment exceptions (Timeout, StaleElement).
Never retries AssertionError — assertion failures indicate real application
defects, not environment issues.

### Hybrid Testing

API for setup (fast, stable), UI for verification (user-facing correctness).
One test validates the full stack without full E2E cost.

### 4-Layer ConfigManager

System properties → local.properties → environment file → framework defaults.
CI passes values via `-D` flags. Developers override locally. No hardcoded values.

-----

## CI/CD Pipeline

![GitHub Actions Pipeline](docs/ci-pipeline.png)

- **Every push:** Build + API smoke tests
- **Every PR:** API + UI smoke (Chrome + Firefox matrix)
- **Weekly:** Full regression (120+ tests, 2 browsers)
- **After main merge:** Allure report → GitHub Pages

-----

## Live Demo

![Demo](docs/demo.gif)

-----

## Framework Capabilities

- Page Object Model + Component Objects
- Data-driven testing (CSV + JSON + TestNG DataProvider)
- BDD support with Cucumber + Gherkin
- Configurable RetryAnalyzer (environment exceptions only)
- Parallel execution support (class-level, ThreadLocal WebDriver)
- Dual reporting: Allure + ExtentReports
- CI/CD ready: GitHub Actions + Jenkins in Docker
- Dockerised local test execution

-----

### BDD with Cucumber + Gherkin

To demonstrate BDD capability, I added Cucumber to the Java framework alongside
the existing TestNG suite.

- **Feature files:** Login and Fund Transfer scenarios written in Gherkin
- **Step definitions:** Reuse existing Page Objects and REST Assured clients
- **Runner:** CucumberRunner extends AbstractTestNGCucumberTests — integrates
  with the existing TestNG pipeline
- **Reporting:** HTML and JSON reports generated under target/cucumber-reports

**Example scenario:**

```gherkin
Scenario: Successful login with valid credentials
  Given I am on the ParaBank login page
  When I enter username "john" and password "demo"
  Then I should be redirected to the dashboard

```
**Cucumber Test Execution Report:**
👉 [Click here to view the full Cucumber BDD Test Execution Report (PDF)](./cucumber-evidence/Parabank_BDD_Automation_Test_Results_2026-12-03.pdf)

-----
## API Testing (Postman & Newman)

To complement the UI automation, I have built a comprehensive API test suite for the ParaBank services using **Postman** and **Newman**.

- **Tools:** Postman, Newman, JavaScript (for test scripts)
- **Advanced Features:**
    - **Variable Chaining:** Extracting IDs from responses and automatically saving them to the environment for subsequent requests.
    - **Dynamic Data Generation:** Using Pre-request scripts to generate random transfer amounts.
    - **State Verification:** Fetching account balances before and after a transfer to mathematically verify that the source account decreased and the target account increased.
- **Coverage:** 25 automated tests covering Authentication, Accounts, Transfers, and Negative scenarios.
- **Bug Discovery:** My negative tests uncovered **4 critical business logic bugs** in the API. For example, the system incorrectly allowed transfers that exceeded the account balance, zero amounts, negative amounts, and transfers to the same account.

**Postman Collection & Environment files are available in the [`postman/`](postman/) directory. You can also view the generated Newman HTML report in the same folder.**

**Collection Runner Results (Showing passed tests and failed bug assertions):**
![Postman Run Results](postman/postman-run-results.png)

---
## Python API Testing (Pytest)

To demonstrate my Python skills, I have written a small API testing suite using **Pytest** and **Requests**. The full source code is in the private repository.

- **Tools:** Python 3, Pytest, Requests.
- **Features:** Used Pytest Fixtures (`conftest.py`) for session management and `@pytest.mark.parametrize` for data-driven negative testing.
- **Bug Discovery:** Parametrized tests successfully confirmed the same business logic bugs found in Postman (e.g., accepting negative or zero transfer amounts).

**Pytest Execution Results (8 tests passed):**
![Pytest Results](python-evidence/pytest-results.png)

👉 [Click here to view the Code Snippets](python-evidence/code-snippets.md)

---

## Request Full Source Access

This repository is private to protect the work.  
For interview purposes, I can provide:

- A time-limited read-only viewer link (7 days)
- Direct GitHub collaborator access (temporary)
---
## Manual QA & Test Management

My test management and defect tracking work is hosted on a private Atlassian instance.
Below is evidence of my manual QA process across a 4-sprint project.

- **Test Case Design:** Structured test cases using Equivalence Partitioning and Boundary Value Analysis
- **Defect Management:** Bug reports with reproduction steps, severity classification, and root cause analysis
- **CI/CD Integration:** GitHub Actions configured to post test results directly to Jira
- **Documentation:** Confluence used for project overview, test strategy, and sprint planning

**Jira Backlog & Sprint Overview**
![Jira Backlog](docs/jira-evidence/jira-backlog.png)

**Test Case Example — PTS-8 (Preconditions, Steps, EP Analysis)**
![Jira Test Case](docs/jira-evidence/jira-testcase-PTS-8.png)

**Defect Report Example — PTS-46 (Steps to Reproduce, Root Cause, Fix)**
![Jira Bug](docs/jira-evidence/jira-bug-PTS-46.png)

**CI/CD to Jira Integration**
![Jira CI/CD](docs/jira-evidence/jira-cicd.png)

**Confluence Project Documentation**
![Confluence](docs/jira-evidence/confluence-summary.png)


**Contact:** kamerkonak@outlook.com


