# Faculty of Engineering Canteen Food Ordering Application

12-week software engineering project scheduling plan for an integrated cashless canteen food ordering and daily revenue reporting platform at the Faculty of Engineering.

## End-to-End Business Flow

1. Select Menu across Faculty of Engineering canteens
2. Digital Payment via dynamic QRIS and bank transfer
3. Tenant Processing with real-time incoming order updates
4. Revenue Recap with automated daily tenant reports

## Stakeholders

- Decision Makers and Operations: Faculty of Engineering Leadership, Canteen Tenants, IT Unit, and Payment Gateway
- Ordering Users: Students, Lecturers, and Educational Staff

## 3-Tier Architecture

- Tier 1 Client: Web and Mobile Application
- Tier 2 Application: REST API and Payment Gateway Integration
- Tier 3 Data: Order and Revenue Database

## Functional Requirements

- Campus SSO Authentication for students, lecturers, and educational staff
- Multi-Canteen Catalog with canteen location filtering and real-time menu stock
- Payment Gateway supporting dynamic QRIS and bank transfer
- Daily Revenue Recap with automated per-tenant report export

## Non-Functional Requirements

- Peak Load Performance: sustain 500 concurrent transactions during lunch hours
- Response Speed: validate payment status in under 3 seconds
- Transaction Security: TLS encryption and webhook signature verification
- Availability: minimum 99.5 percent uptime during operating hours

## Project Team and Active Weeks

- Project Manager: Weeks 1 to 12 - WBS, critical path control, Gantt chart, and S-Curve
- System Analyst: Weeks 1 to 2 - requirement elicitation, SRS document, and ERD
- UI/UX Designer: Weeks 3 to 4 - ordering wireframes, tenant dashboard, and high-fidelity prototype
- Backend Dev: Weeks 3 to 9 - database schema, REST API, SSO, QRIS, bank transfer, and revenue recap
- Frontend Dev: Weeks 5 to 9 - multi-canteen catalog, order flow, and reporting charts
- QA Tester: Weeks 10 to 12 - integration testing, load testing, canteen UAT, and sign-off

## Schedule Overview

- Start Date: 2026-12-07 - Week 1
- Target Go-Live: 2027-02-28 - Week 12
- S-Curve Targets: Phase 1 and 2 reach 25 percent by Week 4, Phase 3 reaches 88 percent by Week 9, Phase 4 and 5 reach 100 percent by Week 12