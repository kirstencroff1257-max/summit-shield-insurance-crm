# Summit Shield Insurance CRM

### Salesforce Administration & Business Analysis Portfolio

**Project Type:** Independent Salesforce Implementation  
**Platform:** Salesforce Lightning Experience – Developer Edition  
**Project Timeline:** November – December 2026  
**Status:** Core implementation completed

## Project Overview

Summit Shield Insurance CRM is a custom Salesforce solution designed for a simulated insurance agency to centralize policy management, improve data integrity, automate renewal reminders, and provide executive-level business intelligence.

This project combines Salesforce Administration, Business Analysis, CRM configuration, process automation, and functional testing.

## Business Objectives

- Centralize insurance policy and customer information.
- Reduce manual premium calculations.
- Improve data accuracy through validation rules.
- Configure role-based access and record-level security.
- Automate policy renewal reminders.
- Provide management with actionable reporting and dashboards.

## Technical Implementation

| Component | Implementation |
|---|---|
| Application | Custom Lightning CRM application |
| Data Modeling | Custom objects and lookup relationships |
| Custom Fields | Currency, date, picklist, formula, and lookup fields |
| Data Integrity | Validation rules |
| User Interface | Page layouts, custom tabs, and list views |
| Security | Permission sets, role hierarchy, and record sharing |
| Automation | Record-triggered Flow with scheduled paths |
| Reporting | Five custom Salesforce reports |
| Analytics | Six-component executive dashboard |
| Testing | Functional testing and UAT documentation |

## Salesforce Data Model

The custom Insurance Policy object connects to standard Salesforce objects:

- Accounts – Customer information
- Contacts – Policyholder information
- Opportunities – Related sales opportunities
- Tasks – Renewal follow-up activities

### Formula Field

Monthly Premium:

    Annual_Premium__c / 12

### Validation Rules

- Prevent invalid policy effective and expiration dates.
- Prevent negative annual premium amounts.
- Prevent negative coverage amounts.

## Process Automation

Configured Salesforce Flow automation to support policy renewal management:

1. Evaluate insurance policy records.
2. Identify qualifying active policies.
3. Schedule renewal follow-up 30 days before expiration.
4. Create a renewal follow-up task through the scheduled path.

Scheduled automation was confirmed in Salesforce. Actual future task execution remains an outstanding test.

## Reports and Dashboards

Five custom reports:

1. Active Insurance Policies
2. Upcoming Policy Renewals
3. Premium Revenue by Policy Type
4. Policies by Insurance Carrier
5. Policies by Status

### Executive Dashboard

| KPI | Demonstration Result |
|---|---:|
| Active Insurance Policies | 3 |
| Total Annual Premium | $9,000 |
| Total Monthly Premium | $750 |
| Auto Insurance Premium | $4,800 |
| Homeowners Insurance Premium | $4,200 |
| Upcoming Renewals | 1 |

All financial figures represent simulated demonstration data.

## Testing and Validation

Conducted functional testing to verify formula calculations, validation rules, user permissions, reporting accuracy, and dashboard updates.

### Verified Dashboard Test

| Metric | Before | After |
|---|---:|---:|
| Auto Policy Annual Premium | $3,600 | $4,800 |
| Auto Policy Monthly Premium | $300 | $400 |
| Total Annual Premium | $7,800 | $9,000 |

The executive dashboard successfully reflected updated policy information following a refresh.

## Project Documentation

| Document | Description |
|---|---|
| [Professional Portfolio Case Study](Summit_Shield_Portfolio_Case_Study.docx) | Project overview, Salesforce screenshots, and demonstrated results |
| [Business Requirements Document (BRD)](Summit_Shield_Business_Requirements.docx) | Business objectives, functional requirements, and acceptance criteria |
| [Technical Configuration Document](Summit_Shield_Technical_Configuration.docx) | Salesforce architecture, security, automation, and configuration |
| [User Acceptance Testing (UAT)](Summit_Shield_User_Acceptance_Testing.docx) | 22 test scenarios, testing outcomes, and defect documentation |
## Skills Demonstrated

### Salesforce Administration

- Salesforce Lightning Experience
- Object Manager
- Custom Objects and Fields
- Salesforce Flow
- Formula Fields
- Validation Rules
- Permission Sets
- Role Hierarchies
- Record-Level Security
- Reports and Dashboards

### Business Analysis

- Business Requirements Documentation
- Functional Requirements
- Process Analysis
- Acceptance Criteria
- User Acceptance Testing
- Defect Documentation
- Data Validation
- KPI Reporting
- Technical Documentation

## Future Enhancements

- Complete end-to-end scheduled renewal execution testing.
- Expand the demonstration dataset.
- Enhance renewal reporting and performance metrics.
- Explore additional workflow automation.
- Export Salesforce metadata for version control.

## About the Project

This project was independently developed as a professional portfolio demonstration of Salesforce Administration and Business Analysis capabilities.

It is a simulated insurance CRM implementation, not a production deployment or client engagement.

## Author

Kirsten Croff

[LinkedIn Profile](https://www.linkedin.com/in/kirsten-croff/)
