# tryfolio.live

Minimalist photo delivery platform for photographers, clients, and guests.

Preview watermarked galleries, pin revision notes, confirm off-platform payments, and deliver full-resolution originals directly via Google Drive.

---

## Features

- **Workspace Roles** — Separate flows for Photographer Studio, Client Vault, and Guest Invite links.
- **Gallery Protection** — Watermark overlays (diagonal, corner, center), optional 4-digit PIN gate, and scheduled premiere drops.
- **Tweak Pins** — Clients pin coordinates and notes directly on photos; photographers reply, upload revisions, and resolve.
- **Direct Payments** — Off-platform payout links (Cash App, Venmo, Zelle) with manual confirmation and approval queues.
- **Full-Res Delivery** — Originals stored in the photographer's Google Drive (`drive.file` scope) and downloaded client-side as a `.zip`.
- **Referral Perks** — Unlock custom watermark styles, default invite messages, and daily feature voting.

---

## Files

```text
folio-updated-v5.html   # Main application (Auth, Studio, Client Vault, Gallery, Guest view)
folio-preview.html      # Interactive preview mode (no Firebase login required)
privacy_2.html          # Privacy Policy
terms_2.html            # Terms of Use
```

---

## Quick Start

1. Open `folio-preview.html` in a browser to inspect the UI with sample data.
2. Deploy `folio-updated-v5.html`, `privacy_2.html`, and `terms_2.html` together to any static host.
3. Ensure Firebase Auth (Google + Email/Password), Cloud Firestore, and the Google Drive API are enabled on your Firebase project.

---

## Legal

- [Privacy Policy](privacy_2.html)
- [Terms of Use](terms_2.html)
