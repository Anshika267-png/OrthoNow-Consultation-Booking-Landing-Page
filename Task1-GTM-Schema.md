# Task 1 – GTM Event Schema

## Overview

This document defines the Google Tag Manager (GTM) event tracking plan for the OrthoNow Consultation Landing Page. The objective is to capture important user interactions and send them to Google Analytics 4 (GA4) for reporting, funnel analysis, and Google Ads conversion tracking.

---

## GTM Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|------------|--------------|----------------|-----------------------|
| landing_page_view | Page View | page_name, page_type, campaign | Pages & Screens Report |
| consultation_form_submitted | Form Submit | patient_name, phone, lead_source | Conversions |
| click_call_now | Button Click | clinic_id, page_location, button_placement | Engagement Report |
| click_whatsapp_chat | Button Click | device_category, page_location, scroll_depth_at_click | Engagement Report |
| file_download_patient_guide | Button Click | file_name, file_extension, page_location | Engagement Report |

---

## Booking Funnel Tracking

The booking process is tracked as a funnel to identify where users drop off.

Step 1 → User visits the consultation landing page

↓

Step 2 → User fills Name and Phone

↓

Step 3 → User submits the consultation form

↓

Step 4 → Thank You message displayed

---

## Example dataLayer JSON

### Landing Page View

```javascript
window.dataLayer.push({
  event: "landing_page_view",
  page_name: "consultation_landing_page",
  page_type: "landing_page",
  campaign: "google_ads_consultation"
});
```

### Consultation Form Submitted

```javascript
window.dataLayer.push({
  event: "consultation_form_submitted",
  patient_name: "Rahul Sharma",
  phone: "9876543210",
  lead_source: "Google Ads",
  consultation_type: "Orthopaedic"
});
```

### Call Now Click

```javascript
window.dataLayer.push({
  event: "click_call_now",
  clinic_id: "bengaluru",
  page_location: "/consultation",
  button_placement: "header"
});
```

### WhatsApp Click

```javascript
window.dataLayer.push({
  event: "click_whatsapp_chat",
  device_category: "desktop",
  page_location: "/consultation",
  scroll_depth_at_click: 65
});
```

### Patient Guide Download

```javascript
window.dataLayer.push({
  event: "file_download_patient_guide",
  file_name: "patient-guide.pdf",
  file_extension: "pdf",
  page_location: "/consultation"
});
```

---

## Google Ads Conversion

The primary conversion imported into Google Ads is:

**consultation_form_submitted**

### Reason

This event represents a successful consultation enquiry, which is the primary business goal of the landing page. Optimizing Google Ads for this event improves lead quality and campaign performance compared to tracking secondary actions like Call or WhatsApp clicks.