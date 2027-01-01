# Bel Sorriso Dental Assistant 🦷

**Appointment booking, patient follow-up and a clinic dashboard, built with Make.com, Google Workspace and plain HTML/JavaScript.**

Designed and built by **Hassan Haider**, AI Automation Developer.

## The problem

A dental clinic loses time answering the same questions, writing down bookings by hand and chasing patients who don't show up. My first version used an AI chat agent for everything. It worked, but a simple "hello" cost about as much as a real request, and it could confirm an appointment without knowing the patient's name or phone number.

So I rebuilt it around one idea: **use automation where the clinic needs action, and use nothing where a button is enough.**

## What it does

**For patients**
- A chat window with 10 quick options: services, fees, timings, emergencies and more
- Live free time slots read from the clinic calendar
- Booking only with name, phone and email
- Email confirmation for bookings and cancellations
- Cancel or move a visit using the Booking ID and phone number
- Request a call back from the team

**For clinic staff**
- Dashboard with appointments, patients and cases needing attention
- Mark a patient as **Arrived** or **No-show**
- Send a follow-up email with one click
- Close call back requests with **Resolved**

## How it works

```mermaid
flowchart LR
    P[Patient chat] --> B[Make: Booking System]
    B --> C[Google Calendar]
    B --> S[(Google Sheets)]
    B --> G[Gmail]
    D[Staff dashboard] <--> A[Make: Dashboard API]
    A <--> S
    A --> G
```

## Results

| Action | Make credits |
|---|---|
| Earlier AI version, per message | about 11 to 20 |
| Menu questions now | 0 |
| Loading free time slots | 4 |
| Confirming a booking | about 8 |

## Screenshots

### Patient chat
| Menu | Booking form | Booked |
|---|---|---|
| ![Chat menu](screenshots/01-chat-menu.png) | ![Booking form](screenshots/02-booking-form.png) | ![Booking success](screenshots/03-booking-success.png) |

| Duplicate blocked | Cancelled | Reschedule | Call back |
|---|---|---|---|
| ![Duplicate blocked](screenshots/07-duplicate-blocked.png) | ![Cancel success](screenshots/08-cancel-success.png) | ![Reschedule](screenshots/10-reschedule.png) | ![Call back request](screenshots/11-callback-request.png) |

### Emails
![Confirmation email](screenshots/04-confirmation-email.png)
![Cancellation email](screenshots/09-cancel-email.png)
![Follow-up email](screenshots/16-followup-email.png)

### Calendar and sheet
![Calendar event](screenshots/05-calendar-event.png)
![Sheet record](screenshots/06-sheet-appointment.png)

### Staff dashboard
![Overview](screenshots/12-dashboard-overview.png)
![Appointments](screenshots/13-dashboard-appointments.png)
![Resolved case](screenshots/14-staff-resolved.png)
![Attendance](screenshots/15-attendance.png)
![Follow-ups](screenshots/17-followups-page.png)

### Make scenarios
![Booking scenario](screenshots/18-make-booking-scenario.png)
![Dashboard scenario](screenshots/19-make-dashboard-scenario.png)

## Challenges I faced

**Credits were burning fast.** I thought the AI model was the reason. The run history showed most of the cost came from the number of modules each message passed through. Moving common questions into the chat itself fixed it.

**Bookings without patient details.** Instructions alone were not enough. A form plus checks inside Make made name, phone and email compulsory.

**Empty IDs in my sheet.** I was reading values from a module that didn't return them. I now build the IDs from data I already have: the phone number and the calendar event.

**Cancel kept failing.** The calendar event ID was going into the wrong field. Reading the failed run module by module showed me where.

**Appointments showing at 6 AM.** The bookings were right, but my calendar was on UTC instead of Karachi time.

**Only two active scenarios.** My plan limit pushed me to a cleaner design: one scenario for patients and one for staff.

## Setup

1. Create a Google Sheet with these tabs: `Patients`, `Appointments`, `Handoff_Log`, `Followup_Tasks`, `Conversation_Log`, `Treatment_Cases`, `Services_FAQ`, `Doctors`.
2. Build the two Make scenarios shown above and connect Google Calendar, Sheets and Gmail.
3. Select your own sheet and calendar, and set a long random access key in the Dashboard API.
4. In `chat/index.html`, replace `YOUR_WEBHOOK_URL` and the clinic details.
5. Open `dashboard/index.html`, click **Connect** and enter your Dashboard API URL and key.
6. Turn both scenarios on.

## What's next

- Staff login for the dashboard
- Protection against two people taking the same slot at the same moment
- Online hosting
- Reminders before the appointment

---

**Hassan Haider** · [GitHub](https://github.com/HassanHaider-ai)
