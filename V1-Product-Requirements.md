# 🧬 Fem Entity MVP – Product Requirements Document (PRD)

**Version:** v1.0  
**Last Updated:** March 31, 2024  
**Owner:** Ivana Wang  
**Team:**  
- Michelle (Backend & Solution Architect)  
- Jocelyne (ML & Full Stack)  
- Onyinyechi (Frontend & Prompt Engineering)  
- Shreya (Frontend Intern)  
- Jessica (Frontend Intern – May 12 to Jul 21)  
- Samriddhi (Design & Frontend Intern – May 12 to Jul 21)

---

## 🔥 1. Goal

Build and launch a functional MVP of Fem Entity by **July 21, 2024** that enables:

- Clients to register, complete wellness profiles, book appointments, and join secure online therapy sessions.
- Practitioners to register, upload credentials, get approved, manage availability, and host sessions.
- AI-based personalization (developed in parallel by ML) to enhance recommendations and matching.

---

## 👥 2. User Types

| User Type     | Capabilities |
|---------------|-------------|
| **Client**        | Register → Setup profile → Browse practitioners → Book appointment → Join session |
| **Practitioner**  | Register → Upload credentials → Get verified → Set availability → Host sessions |

---

## 🧭 3. Core User Flows

1. **Client Onboarding**: Sign up → Select wellness focus → Skip/complete profile  
2. **Practitioner Registration**: Sign up → Upload certifications → Wait for approval  
3. **Booking Flow**: Client browses → Selects available practitioner → Books → Receives confirmation  
4. **Video Session Flow**: Enter Waiting Room → Wait until session begins → Join via video

---

## 🧱 4. MVP Feature Scope

### ✅ App Functionality

| Module        | Requirement |
|---------------|-------------|
| **Auth** | Sign up via email/phone; separate flows for clients & practitioners |
| **Profile Setup** | Clients: Wellness goals; Practitioners: Bio, specialties |
| **Verification** | Certification upload + manual approval via admin panel |
| **Booking System** | Availability setup, booking, reschedule, cancel, email confirmations |
| **Waiting Room + Video** | Twilio/WebRTC integration, pre-session UI |
| **Payments** | Stripe or PayPal; basic transaction view |
| **Admin Panel** | View & approve practitioner profiles, manage bookings |

### 🧠 AI (Developed in Parallel)

| Feature              | Description |
|----------------------|-------------|
| **Personalized Recommendations** | Based on user profile and wellness focus |
| **Smart Matching** | Client–Practitioner matching engine |
| **Onboarding Assistant** | AI-driven support during client onboarding |

---

## 📅 5. Timeline & Milestones

| Milestone | Dates | Description |
|----------|--------|-------------|
| **M1**: Core Infra Setup | Apr 1–21 | Auth, DB schema, sign-up flows |
| **M2**: Profile & Verification | Apr 22–May 11 | Profile setup & approval process |
| **M3**: Booking + Intern Ramp-up | May 12–May 31 | Calendar, availability, booking |
| **M4**: Waiting Room + Video | Jun 1–16 | Integrate video session & Waiting Room UI |
| **M5**: QA & Polish | Jun 17–Jul 7 | Final polish, responsiveness, error handling |
| **M6**: Soft Launch | Jul 8–Jul 21 | Real user onboarding, feedback loop |

---

## 🧑‍💻 6. Team Responsibilities

| Name         | Role                     | Focus |
|--------------|--------------------------|-------|
| Michelle     | Backend & Architecture   | Auth, APIs, Admin, Booking, Payments |
| Jocelyne     | ML & Full Stack          | AI personalization & matching |
| Onyinyechi   | Frontend & Prompts       | Booking, Forms, Integration |
| Shreya       | Frontend Intern          | UI components, support |
| Jessica      | Frontend Intern (May)    | Booking, Waiting Room UI |
| Samriddhi    | Design & Frontend (May)  | Figma, Handoff, Mobile responsiveness |

---

## ✅ 7. Acceptance Criteria Example

**Booking Flow**
- [ ] Clients can search practitioners by specialty
- [ ] Available time slots are loaded dynamically
- [ ] Booking triggers confirmation email
- [ ] Cancellations are possible & notify both parties
- [ ] Time zone is accounted for in appointment display

---

## ⛔ 8. Out of Scope (for MVP)

- Reviews & testimonials
- Recurring session support
- Automated refund processing (?)

---

## 📎 9. Resources

- 🔗 [Figma Prototype](https://www.figma.com/design/xEJ1Lm3HjWU0TzH88d3EQN/MVP-Design?node-id=1-2&t=7jjDxC9aup6JvKYr-1)  
- 🗂️ [Timeline Gantt (Google Sheets)]()  
- ✅ [Weekly Task Tracker (Trello/JIRA)]()

---

