# ShopLite | Manual QA Test Design

## Project Overview

ShopLite is a manual QA test design capstone project focused on analysing software requirements and developing structured test cases for an e-commerce platform.

The project involved reviewing the Software Requirements Specification (SRS), identifying testable scenarios, evaluating validation rules and business logic, and documenting expected outcomes across key customer workflows.

A total of **598 test cases were designed across seven functional worksheets**, covering positive, negative, boundary and exception scenarios, with requirement-level traceability.

## Project Scope

This project was limited to requirements analysis and manual test case design. Test execution was outside the defined scope of the capstone.

The test design covers the following functional areas:

- User registration and authentication
- Product listing and product details
- Shopping cart
- Pricing, discounts and promotions
- Checkout and order placement
- Order management
- Account management
- Navigation and session management

## Test Design Approach

The following approach was used throughout the project:

- Reviewed the SRS to identify functional requirements and acceptance criteria.
- Broke down requirements into testable scenarios.
- Identified positive, negative, boundary and exception scenarios.
- Analysed input validation rules, business logic and customer workflows.
- Applied appropriate test design techniques.
- Documented preconditions, test data, test steps and expected results.
- Mapped test cases to their corresponding requirement IDs to ensure traceability.

## Test Design Techniques

| Technique | Application |
|---|---|
| Equivalence Partitioning | Valid and invalid input combinations |
| Boundary Value Analysis | Input limits and pricing conditions |
| Decision Table Testing | Discounts, promotions and conditional business rules |
| State Transition Testing | Order and session behaviour |
| Use Case Testing | End-to-end customer workflows |
| Error Guessing | Unexpected inputs and potential failure scenarios |

## Test Coverage

| Test Case Worksheet | Test Cases |
|---|---:|
| Signup | 90 |
| Login | 51 |
| Pricing and Promotions | 83 |
| Order Placement | 194 |
| Order Management | 58 |
| Account Management | 83 |
| Session Management | 39 |
| **Total** | **598** |

## Key Scenarios Covered

- Mandatory and optional field validation
- Valid and invalid authentication attempts
- Product selection and cart behaviour
- Coupon and discount validation
- Checkout and order placement conditions
- Order cancellation and status transitions
- Profile updates and password management
- Logout, session handling and protected page access

## Checkout Calculation Reference

A separate supporting worksheet was included to document checkout calculation rules and provide a reference for designing pricing-related test cases.

This covers:

- Discount calculations
- Subtotal calculations
- Tax calculations
- Shipping charges
- Free shipping conditions
- Grand total calculations

## Test Documentation

The complete test documentation is available here:

[ShopLite Manual Test Cases](./test-documentation/ShopLite-Test-Cases.xlsx)

Each test case is structured to provide clear requirements traceability, preconditions, test data, execution steps and expected results.

## Tools Used

- Microsoft Excel — Test case documentation
- Software Requirements Specification (SRS) — Requirements analysis
- Git — Version control
- GitHub — Project documentation and portfolio
- Markdown — README documentation

## Repository Structure

```text
shoplite-manual-test-design/
│
├── README.md
│
└── test-documentation/
    └── ShopLite-Test-Cases.xlsx
```

## Project Status

**Completed — Test Design Phase**

The test cases were developed based on the documented requirements. Test execution and defect reporting were not required within the defined project scope.
