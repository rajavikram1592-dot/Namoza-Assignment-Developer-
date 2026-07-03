# Booking Funnel Tracking

## Funnel Objective

Track patient progression through the complete three-step appointment booking process and identify abandonment between each stage.

---

## Funnel Stages

| Funnel Stage | GTM Trigger | dataLayer Event |
|--------------|-------------|-----------------|
| Booking Started | Custom Event Trigger | booking_started |
| Step 1 Completed | Custom Event Trigger | booking_step_1_completed |
| Step 2 Completed | Custom Event Trigger | booking_step_2_completed |
| Step 3 Completed | Custom Event Trigger | booking_step_3_completed |
| Booking Completed | Custom Event Trigger | booking_completed |

---

## Funnel Drop-off Tracking

Drop-off between stages will be measured using the difference between the number of users triggering consecutive events.

Examples:

- Users who trigger `booking_started` but not `booking_step_1_completed`
- Users who complete Step 1 but never complete Step 2
- Users who complete Step 2 but never complete Step 3
- Users who complete Step 3 but never complete `booking_completed`

This allows the marketing team to identify the exact stage where users abandon the appointment booking process.

---

## GTM Trigger Configuration

Each booking stage is fired using a Custom Event Trigger that listens for the corresponding dataLayer event.

| Booking Stage | GTM Trigger |
|---------------|-------------|
| Booking Started | booking_started |
| Step 1 | booking_step_1_completed |
| Step 2 | booking_step_2_completed |
| Step 3 | booking_step_3_completed |
| Completed | booking_completed |

---

# GA4 Funnel Exploration Configuration

GA4 Funnel Exploration should be configured using the following event sequence.

| Funnel Step | GA4 Event |
|-------------|-----------|
| Step 1 | booking_started |
| Step 2 | booking_step_1_completed |
| Step 3 | booking_step_2_completed |
| Step 4 | booking_step_3_completed |
| Step 5 | booking_completed |

GA4 will automatically calculate:

- Funnel completion rate
- Step-wise abandonment rate
- User progression
- Conversion percentage
- Drop-off between every booking step

This visualization enables the marketing team to identify where users leave the booking journey and optimize the highest drop-off stage.