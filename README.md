
# Visit Saver AI

### AI-Powered WhatsApp Site Visit Management Platform

<p align="center">
  <strong>BOOK SMART. VISIT ON TIME. CLOSE BETTER.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-COMING%20SOON-8BC34A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-SaaS-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-Multi--Tenant-purple?style=for-the-badge" />
</p>

---

## COMING SOON

Visit Saver AI is an upcoming AI-powered SaaS
platform designed to automate WhatsApp communication,
appointment scheduling, site visit management and
customer follow-ups.

Our mission is to help businesses convert more
booked appointments into successful visits through
intelligent automation.

**The future of appointment management is automated.**

---

## 1. About the Project

Visit Saver AI is a standalone, multi-tenant SaaS
platform built for businesses that manage customer
appointments and site visits.

The platform combines:

- WhatsApp Business automation
- AI-powered customer conversations
- Appointment scheduling
- Lead management
- Sales representative coordination
- Automated reminders
- Customer follow-ups
- Business analytics

Each business gets its own workspace, team,
projects, WhatsApp integration and AI configuration.

## 2. Product Vision

Our goal is to eliminate appointment-management
friction and help businesses improve their
customer engagement.

### Core objectives

- Reduce missed appointments.
- Automate appointment confirmations.
- Simplify rescheduling.
- Improve customer communication.
- Prepare sales representatives before visits.
- Automate post-visit follow-ups.
- Measure appointment-to-sale performance.

## 3. Core Features

### Dashboard
- Business overview
- Appointment analytics
- Lead statistics
- Visit performance
- No-show reports
- Conversion tracking

### Lead Management
- Create and manage leads
- CSV lead import
- Lead assignment
- Customer profiles
- Lead source tracking
- Conversation history

### Project Management
- Multiple projects
- Project information
- Location and Google Maps links
- Project-specific configurations
- Assigned sales teams

### Appointment Management
- Book appointments
- Confirm visits
- Reschedule visits
- Cancel appointments
- Calendar integration
- Appointment history
- Visit outcomes

### WhatsApp Automation
- Official WhatsApp Business API
- Appointment confirmations
- Automated reminders
- Interactive messages
- Location sharing
- Message templates
- Delivery tracking
- Customer opt-out handling

### AI Agent
- Natural-language conversations
- English, Hindi and Marathi support
- Customer intent detection
- Lead requirement extraction
- Appointment assistance
- FAQ responses
- Human handoff

### Sales Representative Management
- Staff management
- Appointment assignments
- Customer briefing
- Visit status updates
- Follow-up tasks
- Performance reports

### Automation Engine
- 24-hour reminders
- 2-hour reminders
- Rescheduling workflows
- Post-visit follow-ups
- Automated notifications
- Background job processing

### SaaS Administration
- Multi-tenant architecture
- Subscription management
- Usage monitoring
- Role-based permissions
- Billing and invoices
- Platform administration

## 4. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js |
| Language | TypeScript |
| UI | Tailwind CSS |
| Components | shadcn/ui |
| Backend | Node.js |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| Storage | Supabase Storage |
| Queue | Redis + BullMQ |
| AI | OpenAI API |
| Messaging | WhatsApp Cloud API |
| Automation | Custom Engine / n8n |
| Hosting | Vercel |
| Version Control | GitHub |

## 5. System Architecture

```text
CUSTOMER
   |
   v
WHATSAPP CLOUD API
   |
   v
WEBHOOK GATEWAY
   |
   v
MESSAGE PROCESSOR
   |
   v
CONVERSATION ENGINE
   |
   +------ AI AGENT
   |
   +------ BUSINESS RULES
   |
   +------ APPOINTMENT ENGINE
   |
   +------ AUTOMATION ENGINE
              |
              v
         REDIS + BULLMQ
              |
              v
        BACKGROUND WORKERS
              |
              v
       SUPABASE DATABASE
              |
              v
       SAAS DASHBOARD
```

## 6. Appointment Automation Workflow

1. Customer books a visit.
2. System creates an appointment.
3. WhatsApp confirmation is sent.
4. Customer receives a reminder 24 hours before.
5. Customer confirms or requests rescheduling.
6. System checks actual available slots.
7. Customer receives directions two hours before.
8. Sales representative receives customer details.
9. Visit outcome is recorded.
10. Post-visit follow-up is initiated.

## 7. Multi-Tenant Architecture

Every registered business operates in an
isolated workspace.

Each tenant has:

- Independent users
- Independent projects
- Independent leads
- Independent appointments
- Independent WhatsApp accounts
- Independent AI configurations
- Independent reports
- Independent subscription

Tenant isolation will be enforced through
PostgreSQL Row Level Security (RLS).

## 8. Database Modules

Planned database tables:

- tenants
- profiles
- tenant_members
- subscriptions
- plans
- projects
- leads
- lead_sources
- appointments
- appointment_events
- sales_reps
- conversations
- messages
- whatsapp_accounts
- whatsapp_templates
- automation_rules
- scheduled_jobs
- follow_up_tasks
- visit_outcomes
- ai_agent_configs
- ai_action_logs
- usage_records
- audit_logs

## 9. Security

Security is a core design requirement.

- Tenant-level data isolation
- Role-based access control
- Secure authentication
- Encrypted integration credentials
- Verified WhatsApp webhooks
- API rate limiting
- Audit logging
- Data retention controls
- Secure background job processing
- Backup and recovery

## 10. Development Roadmap

### Phase 1 — Foundation
- [ ] Repository setup
- [ ] Next.js configuration
- [ ] Supabase setup
- [ ] Authentication
- [ ] Multi-tenant database
- [ ] Dashboard foundation

### Phase 2 — CRM
- [ ] Business management
- [ ] Project management
- [ ] Lead management
- [ ] Sales representatives
- [ ] Appointment calendar

### Phase 3 — WhatsApp
- [ ] Meta onboarding
- [ ] WhatsApp Cloud API
- [ ] Webhook integration
- [ ] Template management
- [ ] Message delivery tracking

### Phase 4 — Automation
- [ ] Appointment confirmation
- [ ] 24-hour reminders
- [ ] 2-hour reminders
- [ ] Rescheduling
- [ ] Sales rep notifications
- [ ] Post-visit follow-ups

### Phase 5 — AI Agent
- [ ] AI configuration
- [ ] Multilingual conversations
- [ ] Intent detection
- [ ] Appointment tools
- [ ] FAQ knowledge base
- [ ] Human handoff

### Phase 6 — SaaS
- [ ] Subscription plans
- [ ] Payment integration
- [ ] Usage tracking
- [ ] Super admin dashboard
- [ ] Billing management

### Phase 7 — Production
- [ ] Security testing
- [ ] Performance testing
- [ ] Integration testing
- [ ] Deployment
- [ ] Production monitoring

## 11. Deployment

Planned deployment infrastructure:

- Frontend: Vercel
- Database: Supabase
- Workers: Dedicated Node.js hosting
- Queue: Redis
- Source code: GitHub
- Communication: Meta WhatsApp Cloud API

## 12. Project Status

<p align="center">
  <strong>COMING SOON</strong>
</p>

Visit Saver AI is currently in the planning
and development preparation stage.

The platform is not yet available for public use.

More updates, development milestones and
product announcements will be published here.

---

## 13. Future Possibilities

- Advanced AI sales assistant
- CRM integrations
- Custom automation builder
- Multiple communication channels
- Advanced business intelligence
- White-label SaaS
- Enterprise integrations

## 14. License

All rights reserved.

License and commercial usage terms will be
published before the first public release.

---

<p align="center">
  <strong>VISIT SAVER AI</strong><br/>
  Automate Appointments. Improve Engagement.
  <br/><br/>
  <strong>COMING SOON</strong>
</p>
