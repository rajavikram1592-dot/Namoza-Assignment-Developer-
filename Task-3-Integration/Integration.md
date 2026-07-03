# Task 03 – Integration Design

## End-to-End Integration Architecture

I would implement this using a **direct backend API integration with HubSpot CRM**, rather than HubSpot's native embedded forms or an automation platform such as Zapier or Make.

The landing page submits the form via an HTTPS POST request to a backend endpoint (for example, a Node.js, Java Spring Boot, or Python FastAPI service). The backend acts as the single integration layer between the landing page and all downstream services.

When a consultation request is received, the backend first validates and sanitizes the submitted data. Since this landing page only collects **Name** and **Phone**, I would **not rely on HubSpot's default deduplication**, because HubSpot deduplicates contacts using email by default. Instead, the backend first searches HubSpot using the **CRM Search API** for an existing contact with the submitted phone number. If a contact exists, it updates that record; otherwise, it creates a new contact with the required properties:

- Name
- Phone
- Source = "Google Ads - Consultation Landing Page"
- Lead Status = "New Enquiry"

After HubSpot successfully responds, the backend places a WhatsApp notification request onto a message queue. A worker service immediately processes the queue and invokes Karix's WhatsApp Business API to send the confirmation message. Using a queue decouples CRM operations from messaging and improves reliability during traffic spikes.

Finally, after the backend confirms successful processing, the frontend fires the **`consultation_form_submitted`** dataLayer event. Google Tag Manager captures this event and forwards it to GA4, where it is marked as a conversion and imported into Google Ads for campaign optimisation.

## Biggest Failure Point

The biggest failure point is duplicate contact creation caused by phone-only submissions. Since HubSpot does not automatically deduplicate on phone numbers, relying on native contact creation could generate multiple contacts for the same patient. Implementing a backend lookup using the CRM Search API before every create/update operation eliminates this issue.

## WhatsApp SLA Monitoring

The 2-minute WhatsApp SLA could fail because of backend outages, queue delays, HubSpot API latency, Karix API failures, or temporary network issues. I would monitor queue processing time, API response times, delivery status, and failed retries using centralized application logs and metrics. Automatic retries with exponential backoff, dead-letter queues, and alerting whenever message latency exceeds two minutes ensure operational reliability while allowing rapid investigation of delivery failures.