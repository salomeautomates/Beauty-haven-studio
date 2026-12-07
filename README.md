# Beauty Haven Studio — WhatsApp Booking & Operations Automation

A WhatsApp booking, deposit-verification, and salon operations system built with n8n, Supabase (PostgreSQL), Paystack, and Evolution API for a multi-service beauty salon (Hair, Nails, Lashes, and Makeup).

It handles text messages, books single and multi-service appointments, collects deposits, notifies staff, and escalates to the manager when a person needs to step in.

**Status:** Demo project running on Paystack test mode with sample data (not deployed in a live salon).  
* **Video Walkthrough:** [Beauty Haven Studio — WhatsApp AI Booking & Deposit Demo](https://www.loom.com/share/be08cb2f2ed844a3b61e065ee28b40f6) 

## What It Does

- **WhatsApp chat (text):** Pulls services and prices directly from PostgreSQL and calculates totals and deposits for single or multi-service bookings.
- **Closed-day and availability checks:** Verifies business hours, schedules, and staff availability in the database before placing a booking hold. Rejects closed days and suggests available alternatives.
- **Deposit collection and verification:** Generates a Paystack deposit link for the exact quoted amount. Verification accepts payments from the exact deposit up to 2% above it to cover Paystack charges; anything below or more than 2% above is flagged as `REFUND_REVIEW` and logged in an audit table. Underpayment is never accepted. A separate workflow handles Paystack's `charge.success` webhook, verifies the transaction via the Paystack API, and confirms the booking—chat messages or payment screenshots alone never confirm an appointment.
- **Multi-service scheduling:** Coordinates bookings across multiple services, departments, and staff using transactional SQL functions.
- **Staff acknowledgement (30-minute SLA):** Messages the assigned stylist on WhatsApp and gives them 30 minutes to reply `ACK`.
- **Manager escalation:** If a stylist misses the 30-minute window, a scheduled check alerts the manager once with the staff details and booking reference so they can reassign manually.
- **Manager assistant:** Gives the manager WhatsApp access to daily bookings, customer records, and staff availability.
- **Hold expiry and owner alerts:** Releases expired unpaid holds every 15 minutes and sends the owner a breakdown of total price, deposit paid, and remaining balance on confirmed bookings.

## How It Works

Incoming WhatsApp messages hit the Evolution API webhook (`MESSAGES_UPSERT`) and route through the main n8n workflow based on the sender's role:

- **Customers** talk to the booking assistant to check services, availability, and place holds in Supabase.
- **Managers** use the operations assistant to inspect bookings, customers, and staff availability.
- **Staff** reply `ACK` to confirm assignments.

When a customer pays via Paystack, the Payments & Housekeeping workflow catches `charge.success`, verifies the transaction against the Paystack API, confirms the booking via a PostgreSQL transaction, and notifies the customer, staff, manager, and owner. A separate 15-minute cron trigger cleans up expired unpaid holds and escalates missed staff acknowledgements.

## Workflows

- `01-database-setup.json` — Creates the PostgreSQL tables, transactional SQL functions, and initial salon settings. Run once on an empty database only.
- `02-whatsapp-receptionist.json` — Normalizes incoming text payloads, ignores self/group/broadcast messages, and routes senders by role (Customer, Staff, Manager). Voice note and photo nodes exist in the JSON but are disabled.
- `03-payments-and-housekeeping.json` — Verifies Paystack webhooks, updates bookings in PostgreSQL, sends confirmations, and runs 15-minute checks for expired holds and missed staff SLAs.

## Database (Supabase / PostgreSQL)

PostgreSQL holds salon settings, departments, staff, services, customers, managers, bookings, audit logs, and scheduling records. Transactional SQL functions handle conflict-free holds, multi-service group scheduling, deposit confirmation, expired-hold cleanup, and staff acknowledgement tracking.

## Design Decisions & Edge Cases

- **Chat never confirms payment:** A booking only moves to confirmed after the Paystack webhook is verified against the Paystack API.
- **2% charge tolerance:** The checkout link charges the exact deposit, while verification allows up to +2% for Paystack fees. Anything outside that window goes to `REFUND_REVIEW` in the audit table.
- **Late payments & race conditions:** Payments arriving after a hold expires still confirm the booking and reassign available staff (or flag for review if the slot is gone). Duplicate webhooks for already-confirmed bookings are ignored, and per-department/per-date database locks stop two payments from claiming the same slot.
- **Human-in-the-loop exceptions:** Missed staff acknowledgements alert the manager instead of auto-reassigning, and payment mismatches go to manual review.

## Problems Solved During the Build

- **Switched from Twilio to Evolution API:** Twilio kept failing with error `21654`, so I migrated outbound WhatsApp messaging to Evolution API.
- **Fixed lost conversation memory:** The bot was dropping context across turns because I had disabled the chat memory node during testing; re-enabling and wiring the session key restored multi-turn memory.
- **Stopped wasted webhook runs:** Evolution API was firing executions on typing indicators and presence updates, so I filtered the webhook strictly to `MESSAGES_UPSERT`.

## Setup & Import Guide

1. **Provision Supabase:** Create a new Supabase project, import `01-database-setup.json` into n8n, and run it once on the empty database to create the tables, SQL functions, and initial settings.
2. **Import Workflows:** Import `02-whatsapp-receptionist.json` and `03-payments-and-housekeeping.json` into n8n.
3. **Replace Placeholders & Credentials:**
   - Rebind PostgreSQL, WhatsApp, and OpenAI/AI Gateway credentials on nodes marked `REPLACE_ME`.
   - Replace `REPLACE_WITH_YOUR_OWN_RANDOM_PATH` on webhook triggers with unique paths.
   - Replace `https://YOUR_EVOLUTION_API_HOST/...` and `YOUR_EVOLUTION_API_KEY` in HTTP Request nodes.
   - Add your Paystack test keys for payment initialization and verification.
4. **Connect Webhooks:** Point Evolution API to the Main workflow webhook URL (`MESSAGES_UPSERT` only) and point your Paystack test webhook to the Payments & Housekeeping workflow URL.
5. **Activate:** Turn on both workflows. Note that the 15-minute housekeeping schedule runs continuously once active, which counts toward n8n execution limits.

## Known Limitations

- Group booking notifications are not split per individual stylist yet, so acknowledgement tracking and escalation are conservative on multi-service bookings.
- The staff branch only recognizes `ACK` replies.
- Escalations fire once with no repeat reminders or automatic reassignment, and SLA alerts may take 30–45 minutes to arrive because housekeeping runs every 15 minutes.
- **Text only:** Voice note and image nodes are in the Main workflow JSON but disabled; transcription and vision processing are not implemented or tested yet.
- Tested with Paystack test keys and sample salon data, not live payments or a production salon.

## Tech Stack

n8n · Supabase (PostgreSQL) · Paystack API & Webhooks · Evolution API · AI Agents (n8n) · PostgreSQL Transactional Functions

## Author

**Salome Edose Okoedo** — AI Automation Builder  
[GitHub](https://github.com/salomeautomates) | [LinkedIn](https://www.linkedin.com/in/salome-okoedo-85770640b) | [Email](mailto:salomeokoedo19@gmail.com)
