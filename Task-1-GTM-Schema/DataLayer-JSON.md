## Implementation Note

The following examples show the actual `window.dataLayer.push()` payloads that the frontend application should execute when the corresponding user interactions occur.
# Booking Form dataLayer JSON Events
## 1. booking_started

```javascript 
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: "booking_started",
  booking_id: "BK-20260703-001",
  form_name: "book_consultation",
  clinic_location: "Koramangala",
  specialty: "Knee Replacement",
  page_location: "https://orthonow.com/book-consultation",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:15:12Z"
});
```


## 2. booking_step_1_completed
```javascript 
window.dataLayer.push({
  event: "booking_step_1_completed",
  booking_id: "BK-20260703-001",
  form_name: "book_consultation",
  step_number: 1,
  step_name: "location_specialty_selected",
  clinic_location: "Koramangala",
  specialty: "Knee Replacement",
  page_location: "https://orthonow.com/book-consultation",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:15:28Z"
});
```
## 3. booking_step_2_completed
```javascript
window.dataLayer.push({
  event: "booking_step_2_completed",
  booking_id: "BK-20260703-001",
  form_name: "book_consultation",
  step_number: 2,
  step_name: "patient_details_entered",
  patient_details_provided: true,
  phone_provided: true,
  preferred_date: "2026-07-08",
  clinic_location: "Koramangala",
  specialty: "Knee Replacement",
  page_location: "https://orthonow.com/book-consultation",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:16:04Z"
});
```

## 4. booking_step_3_completed
```javascript 
window.dataLayer.push({
  event: "booking_step_3_completed",
  booking_id: "BK-20260703-001",
  form_name: "book_consultation",
  step_number: 3,
  step_name: "booking_confirmation",
  booking_status: "confirmed",
  clinic_location: "Koramangala",
  specialty: "Knee Replacement",
  page_location: "https://orthonow.com/book-consultation",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:16:18Z"
});
```

## 5. booking_completed
```javascript 
window.dataLayer.push({
  event: "booking_completed",
  booking_id: "BK-20260703-001",
  form_name: "book_consultation",
  clinic_location: "Koramangala",
  specialty: "Knee Replacement",
  booking_status: "confirmed",
  page_location: "https://orthonow.com/thank-you",
  traffic_source: "google_ads",
  device_type: "desktop",
  conversion_value: 1.0,
  currency: "INR",
  timestamp: "2026-07-03T10:16:20Z"
});
```



# STEP 2
## Call Now Button Event
```javascript 
window.dataLayer.push({
  event: "call_now_clicked",
  clinic_location: "Koramangala",
  phone_number: "+91-9876543210",
  page_location: "https://orthonow.com/koramangala",
  traffic_source: "google_ads",
  device_type: "mobile",
  timestamp: "2026-07-03T10:18:45Z"
});
```
---

## GTM Trigger Configuration

### call_now_clicked

Trigger Type:
- Click - Just Links

Condition:
- Click URL starts with `tel:`

Fire Event:
- call_now_clicked

```javascript 
window.dataLayer.push({
  event: "whatsapp_chat_opened",
  clinic_location: "Koramangala",
  whatsapp_number: "+91-9876543210",
  page_location: "https://orthonow.com/book-consultation",
  traffic_source: "google_ads",
  device_type: "mobile",
  timestamp: "2026-07-03T10:20:15Z"
});
```

### whatsapp_chat_opened
Trigger Type:

- Click - Just Links

Condition:

- Click URL contains `wa.me`

Fire Event:

- whatsapp_chat_opened


```javascript 
window.dataLayer.push({
  event: "patient_guide_form_submitted",
  form_name: "patient_guide_download",
  guide_name: "Knee Replacement Patient Guide",
  page_location: "https://orthonow.com/patient-guide",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:22:05Z"
});
```
```javascript 
window.dataLayer.push({
  event: "patient_guide_downloaded",
  file_name: "knee-replacement-patient-guide.pdf",
  file_type: "pdf",
  page_location: "https://orthonow.com/patient-guide",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:22:12Z"
});
```
### patient_guide_form_submitted

Trigger Type:

- Form Submission

Condition:

- Form ID equals `patient-guide-form`

Fire Event:

- patient_guide_form_submitted

---

### patient_guide_downloaded

Trigger Type:

- Link Click

Condition:

- Click URL ends with `.pdf`

Fire Event:

- patient_guide_downloaded




```javascript 
window.dataLayer.push({
  event: "clinic_location_page_viewed",
  clinic_location: "Koramangala",
  page_title: "Koramangala Clinic",
  page_location: "https://orthonow.com/koramangala",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:24:15Z"
});
```

### clinic_location_page_viewed

Trigger Type:

- Page View

Condition:

- Page Path matches one of the clinic location pages

Example Page Paths:

- /koramangala
- /whitefield
- /indiranagar
- /hsr-layout
- /jayanagar
- /electronic-city
- /banashankari
- /gachibowli
- /adyar

Fire Event:

- clinic_location_page_viewed

```javascript 
window.dataLayer.push({
  event: "blog_article_viewed",
  article_title: "5 Signs You Need Knee Replacement Surgery",
  article_category: "Knee Replacement",
  page_location: "https://orthonow.com/blog/knee-replacement-signs",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:26:15Z"
});
```
```javascript 
window.dataLayer.push({
  event: "blog_scroll_25",
  article_title: "5 Signs You Need Knee Replacement Surgery",
  scroll_depth: 25,
  page_location: "https://orthonow.com/blog/knee-replacement-signs",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:26:40Z"
});
```
```javascript 
window.dataLayer.push({
  event: "blog_scroll_50",
  article_title: "5 Signs You Need Knee Replacement Surgery",
  scroll_depth: 50,
  page_location: "https://orthonow.com/blog/knee-replacement-signs",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:27:05Z"
});
```
window.dataLayer.push({
  event: "blog_scroll_75",
  article_title: "5 Signs You Need Knee Replacement Surgery",
  scroll_depth: 75,
  page_location: "https://orthonow.com/blog/knee-replacement-signs",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:27:32Z"
});

window.dataLayer.push({
  event: "blog_scroll_90",
  article_title: "5 Signs You Need Knee Replacement Surgery",
  scroll_depth: 90,
  page_location: "https://orthonow.com/blog/knee-replacement-signs",
  traffic_source: "google_ads",
  device_type: "desktop",
  timestamp: "2026-07-03T10:28:01Z"
});

### blog_article_viewed

Trigger Type:

- Page View

Condition:

- URL contains `/blog/`

Fire Event:

- blog_article_viewed

---

### blog_scroll_25

Trigger Type:

- Scroll Depth

Condition:

- Vertical Scroll = 25%

Fire Event:

- blog_scroll_25

---

### blog_scroll_50

Trigger Type:

- Scroll Depth

Condition:

- Vertical Scroll = 50%

Fire Event:

- blog_scroll_50

---

### blog_scroll_75

Trigger Type:

- Scroll Depth

Condition:

- Vertical Scroll = 75%

Fire Event:

- blog_scroll_75

---

### blog_scroll_90

Trigger Type:

- Scroll Depth

Condition:

- Vertical Scroll = 90%

Fire Event:

- blog_scroll_90

