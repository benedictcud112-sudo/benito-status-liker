# BENITO BOT DEPLOY

A multi-user workspace prototype for configuring WhatsApp Business messaging automations through Meta's official WhatsApp Business Platform (Cloud API).

## Current dashboard
- Supabase email authentication
- Overview and deployment checklist
- Official Meta app onboarding guide
- Bot greeting and away-message draft editor
- Activity-log placeholder and workspace settings
- No personal contact book or personal WhatsApp QR-session pairing

## Important implementation status
The dashboard is currently a frontend workspace prototype. It does not yet connect to Meta, send WhatsApp messages, receive webhooks, or persist bot drafts to a cloud database. Bot drafts are stored in the current browser only. The connection status remains "Not connected" until the Meta Embedded Signup/OAuth flow, secure server-side token exchange, webhook verification, and message handlers are implemented and tested.

This project is intended for the official WhatsApp Business Platform. It does not use unofficial personal-account session libraries or promise unsupported WhatsApp Status reactions/likes.

## Local development
```bash
npm install
npm run dev
```

## Supabase authentication
1. Create a Supabase project.
2. Copy the Project URL and anon/public key from Project Settings → API.
3. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in Vercel for Production, Preview and Development.
4. In Supabase Authentication → URL Configuration, set the Site URL to the production deployment URL and add approved preview redirect URLs.

Never expose the Supabase service-role key in frontend code.

## Meta integration — next implementation phase
The real integration will require:
- A Meta developer app with the WhatsApp product and approved configuration.
- WhatsApp Business Account and eligible phone-number onboarding.
- Meta Embedded Signup or approved OAuth flow.
- Server-side storage for Meta app secret and access tokens.
- HTTPS webhook verification and event processing.
- Per-workspace data isolation and Row Level Security.
- Compliance with WhatsApp Business Platform messaging policies and opt-in requirements.

Meta developer portal: https://developers.facebook.com/apps/
WhatsApp Cloud API documentation: https://developers.facebook.com/docs/whatsapp/cloud-api/
