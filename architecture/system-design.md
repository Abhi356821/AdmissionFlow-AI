
# AdmissionFlow AI — System Design

## 1. Project Overview

AdmissionFlow AI is an automated admission enquiry and lead management platform for coaching institutes.

## 2. High-Level Architecture

1. Student submits an enquiry through the form.
2. n8n receives and processes the enquiry.
3. OpenAI assists with enquiry processing.
4. Lead information is stored in Supabase (PostgreSQL).
5. Google Sheets maintains a lead-tracking view.
6. Gmail sends communication and notifications.
7. Follow-up records are created and their status is updated.

## 3. Technology Components

- n8n: Workflow orchestration
- OpenAI: AI processing
- Supabase: Backend and database API
- PostgreSQL: Data storage
- Google Sheets: Lead tracking
- Gmail: Email communication

## 4. Current Status

This architecture is under development and will evolve as the platform gains more features.
