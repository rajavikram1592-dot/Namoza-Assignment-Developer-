# Task 1 - GTM Event Schema

## 1. Objective

The objective of this implementation is to establish a complete measurement framework for OrthoNow's website using Google Tag Manager (GTM) and Google Analytics 4 (GA4).

The implementation will measure the complete patient journey from landing on the website until successfully booking an appointment.

This tracking framework enables the marketing team to:

- Measure appointment conversion rate
- Identify booking funnel drop-offs
- Measure user engagement
- Understand clinic-wise demand
- Optimize Google Ads campaigns
- Build remarketing audiences
- Improve landing page performance

---

## 2. Business Problem

OrthoNow currently operates a legacy WordPress website with limited analytics implementation.

The current setup only records page views in Google Analytics 4, resulting in no visibility into user interactions such as appointment booking progress, call button clicks, WhatsApp engagement, PDF downloads, clinic interest, or blog engagement.

Without this data, the marketing team cannot:

- Measure campaign effectiveness
- Identify where patients abandon the booking process
- Optimize Google Ads campaigns
- Build remarketing audiences
- Improve landing page conversion rate

The objective of this GTM implementation is to establish complete end-to-end event tracking for every critical patient interaction across the website.

---

## 3. Business Goals
The analytics implementation aims to answer the following business questions:

1. Which marketing campaigns generate appointment bookings?

2. Which clinic receives the highest user interest?

3. Which specialty is selected most frequently?

4. At which booking step do users abandon the process?

5. Which CTA generates the highest conversion?

6. How many users prefer WhatsApp compared to phone calls?

7. Which blog articles generate patient engagement?

8. Which landing pages generate the highest conversion rate?

---

## 4. Website User Journey

The following journey represents the expected user flow for a patient visiting the OrthoNow website.

```text
Google Ads / Organic Search
          │
          ▼
Landing Page / Homepage
          │
          ▼
Read Headline & Trust Content
          │
          ▼
Choose an Action
      ┌──────────────┬──────────────┬──────────────┐
      ▼              ▼              ▼
Book Consultation   Call Clinic   WhatsApp Chat
      │
      ▼
Booking Form
      │
      ▼
Step 1
Select Clinic + Specialty
      │
      ▼
Step 2
Enter Name + Phone + Preferred Date
      │
      ▼
Step 3
Confirm Booking
      │
      ▼
Booking Completed
```

---

## 5. Measurement Strategy

Every significant user interaction that contributes to engagement, lead generation, or appointment booking will be tracked as a GA4 event through Google Tag Manager.

The measurement strategy follows four principles:

1. Every important user interaction should generate an event.

2. Every event should contain sufficient contextual parameters for analysis.

3. Every booking step should be individually measurable to identify funnel drop-offs.

4. Every event should support either reporting, audience creation, remarketing, or conversion optimization.


## 5.1 Tracking Architecture

The following diagram illustrates how user interactions are captured and flow through the analytics stack.

```text
Patient Interaction
        │
        ▼
OrthoNow Website
        │
        ▼
window.dataLayer.push()
        │
        ▼
Google Tag Manager
(Custom Event Triggers)
        │
        ▼
Google Analytics 4
        │
        ├──────────────► Funnel Exploration
        ├──────────────► Standard Reports
        ├──────────────► Audiences
        └──────────────► Conversions
                            │
                            ▼
                      Google Ads
                (Conversion Import)
```

This architecture separates data collection from analytics configuration. The front-end developer is responsible for pushing structured events into the `dataLayer`, while Google Tag Manager listens for those events using Custom Event Triggers and forwards them to Google Analytics 4. Google Ads then imports the primary conversion (`booking_completed`) for campaign optimization.

---

## 6. GTM Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|------------|--------------|----------------|------------------------|
| booking_started | Custom Event (dataLayer) | booking_id, form_name, clinic_location, specialty, page_location, traffic_source, device_type, timestamp | Funnel Exploration; Audience: Started Booking |
| booking_step_1_completed | Custom Event (dataLayer) | booking_id, form_name, step_number, step_name, clinic_location, specialty, page_location, traffic_source, device_type, timestamp | Funnel Exploration |
| booking_step_2_completed | Custom Event (dataLayer) | booking_id, form_name, step_number, step_name, patient_details_provided, phone_provided, preferred_date, clinic_location, specialty, page_location, traffic_source, device_type, timestamp | Funnel Exploration |
| booking_step_3_completed | Custom Event (dataLayer) | booking_id, form_name, step_number, step_name, booking_status, clinic_location, specialty, page_location, traffic_source, device_type, timestamp | Funnel Exploration |
| booking_completed | Custom Event (dataLayer) | booking_id, form_name, booking_status, clinic_location, specialty, page_location, traffic_source, device_type, conversion_value, currency, timestamp | Conversions; Funnel Exploration; Audience: Booking Completed |
| call_now_clicked | Click Trigger (Link Click - `tel:`) | clinic_location, page_location, phone_number, traffic_source, device_type | Engagement; Conversions; Audience: Phone Call Intent |
| whatsapp_chat_opened | Click Trigger (Link Click - `wa.me`) | clinic_location, page_location, whatsapp_number, traffic_source, device_type | Engagement; Audience: WhatsApp Intent |
| patient_guide_form_submitted | Form Submission Trigger | form_name, page_location, guide_name, traffic_source, device_type | Lead Generation; Engagement |
| patient_guide_downloaded | Click Trigger (File Download) | file_name, file_type, page_location, traffic_source, device_type | File Downloads; Engagement; Audience: Patient Guide Downloaded |
| clinic_location_page_viewed | Page View Trigger | clinic_location, page_location, page_title, traffic_source, device_type | Pages & Screens Report; Engagement; Audience: Interested in Clinic Location |
| blog_article_viewed | Page View Trigger | article_title, article_category, page_location, traffic_source, device_type | Pages & Screens; Engagement |
| blog_scroll_25 | Scroll Depth Trigger | article_title, scroll_depth, page_location, traffic_source, device_type | Engagement Report |
| blog_scroll_50 | Scroll Depth Trigger | article_title, scroll_depth, page_location, traffic_source, device_type | Engagement Report |
| blog_scroll_75 | Scroll Depth Trigger | article_title, scroll_depth, page_location, traffic_source, device_type | Engagement Report |
| blog_scroll_90 | Scroll Depth Trigger | article_title, scroll_depth, page_location, traffic_source, device_type | Engagement Report; Audience: Highly Engaged Readers |

All events follow a consistent naming convention using lowercase snake_case to align with GA4 custom event naming best practices.

---


## 7. Frontend Implementation Note

Google Tag Manager (GTM) cannot automatically detect progress through a multi-step booking form. Instead, the front-end developer must implement `window.dataLayer.push()` calls in the website code whenever a user completes a booking step.

Each booking step pushes a custom event into the dataLayer. Google Tag Manager listens for these events using **Custom Event Triggers** and forwards the data to Google Analytics 4.

### GTM Trigger Mapping

| Booking Step | GTM Trigger Type | Custom Event Name |
|--------------|------------------|-------------------|
| Booking Started | Custom Event Trigger | `booking_started` |
| Step 1 Completed | Custom Event Trigger | `booking_step_1_completed` |
| Step 2 Completed | Custom Event Trigger | `booking_step_2_completed` |
| Step 3 Completed | Custom Event Trigger | `booking_step_3_completed` |
| Booking Completed | Custom Event Trigger | `booking_completed` |

### Responsibility Breakdown

- **Front-end Developer:** Implements `window.dataLayer.push()` after each booking step is successfully completed.
- **Google Tag Manager:** Uses Custom Event Triggers to listen for each booking event and maps dataLayer variables to GA4 event parameters.
- **Google Analytics 4:** Receives the events for Funnel Exploration, reporting, audience creation, and conversion tracking.

This implementation provides reliable step-level funnel tracking, enables accurate drop-off analysis, and allows marketing teams to optimize booking conversions without modifying the website code after GTM is deployed.



# 8. Google Ads Conversion Action

## Primary Conversion

**booking_completed**

The `booking_completed` event represents the successful completion of an appointment booking and is the primary business objective for OrthoNow.

Importing this event into Google Ads allows Smart Bidding strategies (such as Maximize Conversions or Target CPA) to optimize campaigns toward actual appointment bookings rather than intermediate user interactions.

Benefits include:

- Smart Bidding optimization
- Accurate campaign ROI measurement
- High-quality conversion reporting
- Better audience optimization
- Improved automated bidding performance

## Secondary Conversions

The following events should be tracked as secondary conversions for reporting and audience building, but should **not** be used as the primary optimization goal:

| Event | Purpose |
|--------|---------|
| `booking_started` | Measures initial booking intent and identifies users entering the booking funnel. |
| `call_now_clicked` | Measures users who prefer contacting the clinic by phone. |
| `whatsapp_chat_opened` | Measures users initiating conversations through WhatsApp. |
| `patient_guide_downloaded` | Measures engagement with educational healthcare content and identifies potential future patients. |

Using both primary and secondary conversions provides complete visibility into the patient journey while ensuring Google Ads optimizes campaigns toward the most valuable business outcome: **completed appointment bookings**.