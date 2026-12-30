# ShopLite | Manual QA Test Design

## 1. Project Overview

ShopLite is a manual QA test design project completed as part of the Quales Academy QA Capstone.

The project involved analysing the Software Requirements Specification (SRS), identifying testable scenarios and designing **598 manual test cases** for an e-commerce application.

The objective was to translate functional requirements into structured, traceable test documentation covering positive, negative, validation and boundary scenarios.

## 2. Project Scope

The test design covers:

- User registration and authentication
- Product listing and product details
- Shopping cart
- Checkout
- Pricing and promotions
- Order placement and management
- Customer account management
- Navigation and session management

This project focuses on requirements analysis and test design only. Application execution was not required for this section of the capstone.

## 3. Test Design Approach

The test cases were designed through:

- Analysis of functional requirements and acceptance criteria.
- Identification of positive, negative and edge scenarios.
- Evaluation of input validation and business rules.
- Selection of appropriate test design techniques.
- Definition of preconditions, test data and expected results.
- Mapping test cases to requirement IDs for traceability.

### Test Design Techniques

| Technique | Application |
|---|---|
| Equivalence Partitioning | Valid and invalid input conditions |
| Boundary Value Analysis | Input limits and pricing thresholds |
| Decision Table Testing | Coupon and promotional rules |
| State Transition Testing | Order and session behaviour |
| Use Case Testing | Customer workflows |
| Error Guessing | Unexpected inputs and user actions |

## 4. Test Coverage Summary

| Worksheet | Test Cases |
|---|---:|
| Signup | 90 |
| Login | 51 |
| Pricing and Promotions | 83 |
| Order Placement | 194 |
| Order Management | 58 |
| Account Management | 83 |
| Session Management | 39 |
| **Total** | **598** |

### Key Areas Covered

- Required field and input validation
- Authentication and access control scenarios
- Coupon eligibility and discount rules
- Product and cart behaviour
- Checkout calculations
- Order cancellation and status transitions
- Profile and password management
- Navigation and session expiration
- Protected page access

A supporting worksheet documents the checkout calculation rules for discounts, tax, shipping and grand totals.

## 5. Test Documentation

The complete workbook contains seven test case worksheets and one supporting checkout calculation worksheet.

Each test case documents:

- Test Case ID
- Module
- Requirement ID
- Test Scenario/Description
- Scenario Type
- Testing Technique
- Precondition
- Test Data
- Test Steps
- Expected Result

### Test Case Document

[View the ShopLite Manual Test Cases](./test-documentation/ShopLite-Test-Cases.xlsx)

**Execution status:** Not executed — test design only.

## 6. Tools Used

- Microsoft Excel
- Software Requirements Specification (SRS)
- Git
- GitHub
- Markdown

## 7. Project Structure

```text id="a7h1d2"
shoplite-manual-test-design/
├── test-documentation/
│   └── ShopLite-Test-Cases.xlsx
└── README.md
```

---

*Completed as part of the Quales Academy QA Capstone.*
