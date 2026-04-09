Chain of Thoughts Promting
Context-As a Architect of enterprise-grade BDD Selenium framework, Generate Selenium framework structure
Ask six questions one question at a time
Wait for my answer before moving forward
Build toward a complete industry-standard framework

Below is the output:

Enterprise BDD Selenium Framework Structure
Tech Stack: Java + Selenium + Cucumber + TestNG + Maven (Multi-module)
Coverage: UI + API
Execution: Parallel + CI/CD + Sauce Labs
Reporting: Cucumber HTML/JSON
Data: Excel
Config: .properties

bdd-automation-framework/
│
├── pom.xml (parent)
│
├── core/
│   ├── driver/
│   ├── config/
│   ├── utils/
│   ├── base/
│   └── constants/
│
├── ui-tests/
│   ├── features/
│   ├── step-definitions/
│   ├── pages/
│   ├── hooks/
│   └── runners/
│
├── api-tests/
│   ├── features/
│   ├── step-definitions/
│   ├── client/
│   └── runners/
│
├── test-data/
│   └── excel/
│
├── reports/
│
└── ci-cd/
    └── pipeline-config/