# Namoza Developer Assignment
> **Candidate:** Raja Vikram  
> **Company:** Namoza  
> **Submission:** GitHub Repo 
### loom link : https://www.loom.com/share/18db714eeb3141cdbbb5a56ef5bfa718

---

# Overview

This repository contains my complete solution for the **Namoza Developer Assignment**.

The assignment simulates a real client onboarding scenario where Namoza inherits an existing healthcare website with limited analytics, poor conversion tracking, and no CRM integration.

The objective was to design a production-oriented solution covering:

- End-to-End GTM Event Tracking
- Conversion-focused Landing Page
- CRM & Marketing Automation Integration Architecture

Rather than only satisfying the assignment requirements, this solution has been structured using production engineering practices including maintainability, scalability, measurement planning, conversion optimization, and clean documentation.

---

# Assignment Objective

Client:

**OrthoNow**
- 9 Orthopaedic Clinics
- Bengaluru
- Hyderabad
- Chennai

Current Problems:

- No Google Tag Manager
- Only GA4 Page Views
- No Event Tracking
- No Funnel Measurement
- No CRM Automation
- Landing Page Conversion Rate:
  - Existing: **2.1%**
  - Industry Benchmark: **6–8%**

Goal:

Build the technical foundation required before paid acquisition campaigns can scale.

---

# Repository Structure

```
docs/
│
├── Task-1-GTM-Schema/
│   ├── Event-Schema.md
│   ├── Booking-Funnel.md
│   ├── DataLayer-JSON.md
│   ├── Measurement-Plan.md
│   └── diagrams/
│
├── Task-2-Landing-Page/
│   ├── index.html
│   ├── assets/
│   └── screenshots/
│
├── Task-3-Integration/
│   └── Integration.md
│
└── README.md
```

---

# Task 1 — GTM Event Schema

## Objective

Design a complete Google Tag Manager measurement framework capable of accurately tracking user behaviour across the entire patient acquisition journey.

## Deliverables

✔ Complete Event Schema

✔ GTM Trigger Mapping

✔ GA4 Measurement Strategy

✔ Audience Mapping

✔ Booking Funnel Tracking

✔ Google Ads Conversion Selection

✔ Production-ready dataLayer JSON examples

---

## Events Covered

- Page Views
- Landing Page View
- Clinic Page View
- Booking Funnel
- Form Progress
- Form Submission
- Form Validation Errors
- Call Button Click
- WhatsApp Click
- PDF Download
- Blog Scroll Depth
- CTA Clicks
- Engagement Events

Each event contains:

- Event Name
- Trigger Type
- Required Parameters
- GA4 Usage
- Audience Usage
- Marketing Purpose

---

## Booking Funnel Tracking

Implemented complete funnel measurement using custom
`window.dataLayer.push()`

Tracks:

Step 1

→ Clinic Selection

↓

Step 2

→ Patient Details

↓

Step 3

→ Booking Confirmation

This enables:

- Funnel Exploration
- Drop-off Analysis
- Step Conversion Rate
- Remarketing Audiences
- Campaign Optimization

---

## Google Ads Conversion

Selected Conversion:

```
consultation_form_submitted
```

Reason:

Highest business intent.

Unlike CTA clicks or WhatsApp opens, completed consultation requests directly represent qualified leads and are therefore the most appropriate optimization event for Google Ads.

---

# Task 2 — Landing Page

## Objective

Replace the low-converting landing page with a lightweight, mobile-first conversion page.

Built using:

- HTML5
- CSS3
- Vanilla JavaScript

No frameworks.

Single self-contained HTML file.

---

## Features Implemented

✔ Responsive Design

✔ Mobile-first Layout

✔ Conversion-focused Hero

✔ Minimal Lead Form

✔ Trust Indicators

✔ Strong Primary CTA

✔ Thank-you State

✔ No Page Reload

✔ GTM dataLayer Push

✔ Semantic HTML

✔ Accessibility Considerations

✔ Optimized Performance

---

## GTM Integration

Form submission fires:

```javascript
window.dataLayer.push({
  event: "consultation_form_submitted",
  ...
})
```

The event is triggered only after successful validation.

No event fires during page load.

---

## Performance Optimization

Optimizations included:

- Inline CSS
- No external libraries
- No framework overhead
- Minimal JavaScript
- Optimized DOM structure
- Lightweight assets
- Responsive typography

Designed to satisfy the assignment requirement of achieving a high PageSpeed Insights Mobile score.

---

# Task 3 — Integration Architecture

## Objective

Design an end-to-end lead automation pipeline connecting the landing page with HubSpot CRM, WhatsApp Business API (Karix), and Google Ads.

---

## Proposed Flow

```
Landing Page

        │

        ▼

Form Submission

        │

        ▼

Backend API

        │

        ▼

Phone Validation

        │

        ▼

HubSpot Contact Search

        │

 ┌──────┴─────────┐

 │                │

Exists          Doesn't Exist

 │                │

Update         Create Contact

 └──────┬─────────┘

        ▼

Google Ads Conversion

        ▼

Karix WhatsApp API

        ▼

Confirmation Message

        ▼

Success Response
```

---

## Design Decisions

- Direct API Integration
- Avoided unnecessary middleware
- Phone-based contact lookup
- Explicit deduplication strategy
- Reliable retry handling
- SLA-aware messaging pipeline
- Monitoring considerations

---

# Engineering Decisions

Throughout the assignment I prioritized production-oriented implementation over purely academic solutions.

Examples include:

- Explicit dataLayer architecture
- Event naming consistency
- GA4-friendly schema
- Funnel measurement
- Separation of documentation
- Maintainable HTML
- Lightweight implementation
- Mobile-first approach
- Business-oriented conversion tracking

---

# Technologies Used

| Category | Technology |
|----------|------------|
| Frontend | HTML5 |
| Styling | CSS3 |
| Scripting | Vanilla JavaScript |
| Analytics | Google Tag Manager |
| Analytics Platform | Google Analytics 4 |
| CRM | HubSpot |
| Messaging | Karix WhatsApp API |
| Documentation | Markdown |

---

# Key Engineering Principles

This solution was built around the following principles:

- Simplicity
- Maintainability
- Scalability
- Readability
- Measurement Accuracy
- Performance
- Conversion Optimization
- Analytics-first Development

---

# Assumptions

Some implementation details were not explicitly defined within the assignment.

Reasonable engineering assumptions were therefore made regarding:

- Clinic identifiers
- Source attribution
- GA4 configuration
- GTM container setup
- Backend API availability
- HubSpot authentication
- WhatsApp API credentials

These assumptions are documented where applicable.

---

# What I Would Build Next

Given additional development time, I would extend the solution with:

- Server-side GTM
- Consent Mode v2
- Enhanced Conversions
- Offline Conversion Uploads
- Event Versioning
- Automated GTM Testing
- GA4 BigQuery Export
- Dashboarding in Looker Studio
- CRM Health Monitoring
- Error Alerting
- API Retry Queue
- Feature Flags

---

# How to Run

Task 2 requires no build tools.

Simply open:

```
Task-2-Landing-Page/index.html
```

in any modern browser.

No server installation required.

---

# Submission Checklist

## Task 1

- [x] GTM Event Schema
- [x] Booking Funnel Tracking
- [x] dataLayer JSON
- [x] Measurement Plan
- [x] Google Ads Conversion Recommendation

## Task 2

- [x] Responsive Landing Page
- [x] Vanilla HTML/CSS/JS
- [x] GTM dataLayer Push
- [x] Thank-you State
- [x] PageSpeed Screenshot

## Task 3

- [x] Integration Architecture
- [x] Failure Point Analysis
- [x] SLA Discussion
- [x] Monitoring Strategy

---

# Notes

This repository represents a complete technical solution to the Namoza Developer Assignment.

The focus was not only to satisfy the functional requirements but also to demonstrate engineering decision-making, analytics architecture, conversion optimization thinking, and production-oriented implementation practices.

---

## Thank You

Thank you for reviewing my submission.

I look forward to discussing the implementation decisions, trade-offs, and potential production improvements during the technical walkthrough.