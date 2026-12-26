# E-Commerce Web Application – Manual & API Testing Portfolio

## Project Overview
This repository showcases a complete Manual and API Quality Assurance testing project performed on a live e-commerce web application. It includes end-to-end test scenarios, requirement traceability, API validation, defect tracking, and a comprehensive test execution summary.

## Application Under Test
- **Application Name:** LambdaTest E-Commerce Playground
- **URL:** https://ecommerce-playground.lambdatest.io/
- **Environment:** Live Staging Web Application (Desktop & Mobile Viewports)

## Project Objectives
- Validate core customer workflows including homepage navigation, registration, login, account dashboard, search, product details, cart, and checkout.
- Verify backend API functionality and data-driven responses using Postman.
- Identify, document, and prioritize functional and UI defects with clear reproduction steps and evidence.
- Deliver structured, industry-standard QA documentation (RTM, Test Execution Summary, Bug Reports).

## Scope of Testing
**In Scope:**
- Homepage, Registration, Login, My Account / Dashboard, Search, Product Details, Add to Cart, and Checkout
- UI/UX consistency across desktop and mobile viewports
- API endpoint validation (functional and negative scenarios)

**Out of Scope:**
- Real payment gateway transactions
- Performance / Load testing and Security penetration testing

## Testing Types and Techniques
- **Testing Types:** Functional Testing, UI Testing, Regression Testing, Smoke Testing, API Testing, Cross-Browser / Responsive Testing
- **Techniques Used:** Equivalence Partitioning, Boundary Value Analysis, Positive & Negative Testing, Exploratory Testing

## Tools Used
- **Test Management & Defect Tracking:** Jira
- **API Testing:** Postman
- **Test Case & RTM Authoring:** Google Sheets 
- **Documentation & Version Control:** Google Docs, GitHub

## Manual Testing Summary
- **Total Scenarios Authored:** 478 (across manual and API modules)
- Covered positive, negative, edge-case, and UI validation scenarios for all in-scope customer journeys.
- Verified responsive layouts across desktop and mobile browsers.
- Detailed test cases: [https://docs.google.com/spreadsheets/d/1Ej_AeMwCv7AK9Q4rvRpuVGxLHEE2dD9uQBqEE3K0NIg/edit?usp=sharingt]

## API Testing Summary
- **Tool Used:** Postman
- **Authentication Type:** None (Unauthenticated / Public endpoints; data-driven testing without auth headers)
- **Validations Performed:** HTTP status codes (`200`, `302`, `404`), JSON response body structure, required fields, negative payloads, and response times.
- Detailed endpoint results: [View Postman Collection](LambdaTest-Ecommerce-Testing-Project/2-API-Testing/Lambdatest API.postman_collection.json)

## Bug Reporting and Tracking
All **66 identified defects** were logged in **Jira** with severity, priority, steps to reproduce, expected vs. actual results, and screenshot evidence.

| Priority | Bug Count | Percentage | Status | Notes |
| :--- | :---: | :---: | :--- | :--- |
| **High** | 24 | 36.4% | Open | Critical functional failures impacting core workflows |
| **Medium** | 28 | 42.4% | Open | Non-blocking functional or logic issues |
| **Low** | 14 | 21.2% | Open | Minor UI, cosmetic, or text issues |
| **Total** | **66** | **100%** | — | All defects logged in Jira |

## Requirement Traceability Matrix (RTM)
The RTM maps each application module and requirement to its corresponding test scenario IDs, execution status, and linked Jira defect IDs to ensure complete test coverage.
- View full matrix: [https://docs.google.com/spreadsheets/d/1WliLozGO2DVLK87hyR4qZCYmgwFO6Low-j0dLSU2Es8/edit?usp=sharing]

## Test Execution Summary

| Metric | Count | Percentage |
| :--- | :---: | :---: |
| **Total Test Scenarios** | 478 | 100% |
| **Passed Test Cases** | 381 | 79.7% |
| **Failed Test Cases** | 66 | 13.8% |
| **Blocked Test Cases** | 4 | 0.8% |
| **Not Applicable (N/A)** | 27 | 5.6% |

> **Effective Pass Rate (excluding N/A):** 381 / 451 = **84.5%**

### Top Failing Areas
| Module / Area | Failed Cases | % of Total Failures | Risk Level |
| :--- | :---: | :---: | :--- |
| **Homepage** | 21 | 31.8% | High |
| **Login Page** | 10 | 15.2% | High |
| **Register** | 9 | 13.6% | Medium |
| **API Testing** | 9 | 13.6% | Medium |
| **Add to Cart** | 8 | 12.1% | Medium |
| **My Account / Dashboard** | 5 | 7.6% | Low |
| **Checkout** | 4 | 6.1% | Low |
| **Total** | **66** | **100%** | — |

**Release Recommendation:** **No-Go (Not Ready for Release)** due to 24 open High-priority defects and 4 blocked test cases requiring fixes and retesting.

## Screenshots and Evidence
- UI and functional bug screenshots are stored in the [`3-Screenshots`](LambdaTest-Ecommerce-Testing-Project/3-Screenshots) folder in this repository and linked/attached to each Jira ticket.

## Jira Project Link
- [View Jira Board & Bug Report](https://rupakpal9163617599.atlassian.net/jira/software/projects/COM/boards/37?filter=&groupBy=none&atlOrigin=eyJpIjoiY2YxNzM4NDUzNTA2NGFjNGFiOGNiZTUyYTQ0MjcxYzciLCJwIjoiaiJ9)

## Postman Collection Link
- [View Postman API Collection](LambdaTest-Ecommerce-Testing-Project/2-API-Testing/Lambdatest API.postman_collection.json)

## Project Limitations
- Testing was performed on a public demo/staging environment without access to backend source code or database logs.
- Payment processing could not be validated end-to-end with real transactions.
- API testing covered public/unauthenticated endpoints only.

