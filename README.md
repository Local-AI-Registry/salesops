# salesops.localairegistry.com

- `/` Team onboarding console (Google sign-in, invites, CRM, reading analytics). Team only.
- `/join/?t=<token>` A recruit's personal onboarding package: hub, company, compensation, agreement (e-sign), Sales Training 101.

Backend: the `lair` Supabase edge function (`/ob-*` routes), source in Local-AI-Registry/lair-proposals under `supabase/`.
Pages are built by Steve's build scripts; edit the source there, not the HTML here.
