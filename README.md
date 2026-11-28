# Clinic Appointment Assistant — Antigravity Plugin & Gemini CLI Extension

Connect **[Google Antigravity](https://antigravity.google)** or **[Gemini CLI](https://geminicli.com)** to **Conversational Flows Studio's** live remote MCP server to search participating clinics, verify approved doctor timings and consultation fees, and submit 24/7 appointment requests directly to clinic front-desk portals.

- **Website:** https://conversationalaistudio.online/ai-assistants
- **Remote MCP Endpoint (Streamable HTTP):** `https://conversationalaistudio.online/api/public/mcp`
- **Privacy Policy:** https://conversationalaistudio.online/privacy
- **Terms of Service:** https://conversationalaistudio.online/terms

## Install in Google Antigravity

Open **Customizations → Plugins → Install from URL** and paste:

```text
https://github.com/jayaraju-gorle/clinic-appointment-gemini-extension
```

## Install in Gemini CLI

```bash
gemini extensions install https://github.com/jayaraju-gorle/clinic-appointment-gemini-extension
```

No API keys or local server setup required.

## Available MCP Tools

| Tool | Description |
|---|---|
| `search_clinics` | Search participating clinics by name, city, locality, or specialty. |
| `get_clinic_details` | Retrieve approved doctors, consultation fees, opening hours, address, Google Maps link, and FAQs. |
| `book_clinic_appointment` | Submit a structured patient appointment request to the clinic's staff portal for confirmation. |

## Example Prompts

- *"Search for dental clinics in Kondapur and check their consultation hours."*
- *"Get the doctors, fees, and timings for Aura Health Clinic."*
- *"Request a 6:00 PM appointment tomorrow with Dr. Anika Rao at Aura Health Clinic."*

## Safety & Booking Policy

- Appointment requests submitted via this extension are **requests**, not auto-confirmed bookings; the clinic's reception team reviews and confirms every slot directly with the patient.
- This extension only exposes clinic-approved logistics (hours, doctors, fees, directions, FAQs) and does not provide medical advice.
