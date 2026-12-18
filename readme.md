# 🧪 Online Book Store – Test Plan and Test Cases

**10Pearls Shine Internship – QA (Manual + Automation)**
**Assignment No. 2:** Test Plan and Test Cases
**Author:** Husnaak Mansoor

## Overview

This repository contains the test planning and manual test execution for the **Online Book Store** system, based on the requirements from Assignment 1. It includes a high-level test plan, test cases organised into test suites in **Testworthy**, a test run with execution results, and the exported reports.

## Deliverables

| File | Description |
|------|-------------|
| [`Online-Bookstore-Test-Plan.docx`](./Online-Bookstore-Test-Plan.docx) | High-level test plan: scope, objectives, environment, testing types, entry/exit criteria, risks, deliverables |
| [`Online-Bookstore-Test-Cases-Export.csv`](./Online-Bookstore-Test-Cases-Export.csv) | Test cases with ID, steps, expected result, priority, test type and execution status |
| [`Test-Execution-Report.pdf`](./Test-Execution-Report.pdf) | Test execution report generated in Testworthy |
| [`test-run-2045-results.json`](./test-run-2045-results.json) | Original execution results exported from Testworthy |

## Test Suites

| Suite | Test Cases |
|-------|:----------:|
| Registration & Login | 10 |
| Browse & Search | 7 |
| Book Details | 1 |
| Shopping Cart | 4 |
| Checkout & Payment | 6 |
| Orders & Profile | 3 |
| **Total** | **31** |

Test cases are classified as **Smoke (7)**, **Negative (12)**, **Regression** and **Automation Candidate (10)**.

## Execution Summary

**Test Run:** Online Book Store – Test Run 1 (Cycle 1)

| Total | ✅ Passed | ❌ Failed | ⛔ Blocked | Pass Rate |
|:-----:|:--------:|:--------:|:---------:|:---------:|
| 31 | 24 | 5 | 2 | 77.4% |

### Defects Logged

| Issue | Test Case | Summary |
|-------|-----------|---------|
| [#1](../../issues/1) | TC-REG-03 | Password shorter than 8 characters is accepted at registration |
| [#2](../../issues/2) | TC-LOGIN-03 | Account not locked after 5 failed login attempts |
| [#3](../../issues/3) | TC-FLT-01 | Sort "Price: Low to High" shows books in the wrong order |
| [#4](../../issues/4) | TC-CART-03 | Cart total not updated after changing quantity |
| [#5](../../issues/5) | TC-CHK-06 | Checkout continues with an empty shipping address |
| [#6](../../issues/6) | TC-CHK-01, TC-CHK-03 | Payment gateway sandbox unavailable – card payment tests blocked |

## Tools Used

- **Testworthy**: test case management, test runs and reporting
- **Microsoft Word**: test plan document
- **GitHub Issues**: defect tracking
