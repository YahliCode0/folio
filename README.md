# folio

**[tryfolio.live](https://tryfolio.live)** · Minimalist photo delivery and booking for photographers, clients, and guests.

Get booked, share watermarked previews, collect edit notes, get paid directly, and deliver full-resolution originals from Google Drive.

---

## Contents

- [How it works](#how-it-works)
- [For photographers](#for-photographers)
- [For clients](#for-clients)
- [For guests](#for-guests)
- [Booking and chat](#booking-and-chat)
- [Accounts and sign-up](#accounts-and-sign-up)
- [Design and mobile](#design-and-mobile)
- [In progress](#in-progress)
- [Tech stack](#tech-stack)
- [Setup](#setup)
- [Legal](#legal)

---

## How it works

1. **Book:** a client finds a photographer, builds an instant estimate, and starts a chat.
2. **Preview:** the photographer publishes a watermarked gallery and sends the link.
3. **Revise:** the client favorites photos and pins edit notes to exact spots.
4. **Pay:** the client pays the photographer directly by Cash App, Venmo, or Zelle.
5. **Deliver:** the photographer confirms payment, the watermark comes off, and full-resolution downloads unlock.

---

## For photographers

### Studio dashboard
- Five clickable stats: revenue collected, pending balance, open tweaks, unlocked shoots, and inquiries
- Gallery filters: All, Unpaid, Pending, and Paid
- Guest access requests to approve or deny from the main screen

### Galleries
- Three-step gallery creation: basics, pricing and access, photos
- Upload multiple photos straight to your own Google Drive, with a folder created for each gallery
- Or link an existing Google Drive folder (up to 100 images)
- Lightweight previews created automatically for uploaded photos
- Separate full price and guest price for each gallery
- Optional client @handle on each gallery
- Edit the title, prices, and watermark at any time
- Delete single photos or whole galleries
- Personalized client invite, copied as a ready-to-send message with the gallery link

### Watermarks
- Custom watermark text for each gallery
- Three gallery styles: diagonal (default), corner mark, and center badge
- Removed automatically once the viewer's access is approved

### Project view
- One pop-up per gallery with Details, Tweaks, and Guests tabs
- Price, photo count, favorites, approved guests, guest price, and open/resolved tweaks at a glance
- The client's payment note
- Mark as paid, invite, and edit shortcuts

### Tweaks (revision queue)
- Every client edit note in one place, with a photo thumbnail
- Filter by open or resolved, and by gallery
- Reply to notes and mark them resolved
- Upload a revised full-resolution version
- Counts for open notes, resolved notes, and revisions uploaded

### Clients
- Directory of every client, with shoot count and total paid
- Search by @handle
- Total clients, repeat clients, and average spend per shoot
- Private notes for each client

### Payments
- Cash App, Venmo, and Zelle payout details
- Collected, pending, and average-per-shoot totals
- Collection progress bar
- Manual payment confirmation, so nothing unlocks until you approve it

### My Page (public booking page)
- Shareable bio link: `#/p/your-name`, with a check that the name is available
- Banner and profile photo with a built-in crop, drag, and zoom tool
- 10-photo portfolio
- Area, specialty, and short bio
- Preview before saving
- **Five brand kits:** Minimal, Editorial, Bold, Warm Film, and Darkroom
- **Custom styling:** 5 fonts, 4 animations, accent color, background color, and corner radius
- **Four pricing models:** per photo (plus travel), per person or team, hourly with a minimum, and flat package
- **Four optional add-ons:** extra retouching, rush delivery, extra location or outfit, and extended travel
- **Client reward badges:** 2 bonus retouched photos, a free guest download pass, and priority 48h delivery
- Choose whether to be listed on Find Photographers

### Founding Circle (referrals)
- Personal invite link: `#/join/your-handle`
- Animated typewriter invite that names the photographer who sent it
- Photographers who join through the link are counted automatically
- Progress tracker and unlockable perks:

| Photographers joined | Perk |
|---|---|
| 1 | Corner and center watermark styles |
| 3 | Custom default invite message *(in progress)* |
| 5 | Daily feature voting *(in progress)* |

---

## For clients

### Gallery vault
- Every gallery linked to your account in one place
- Separate section for galleries you were invited to as a guest
- Status on each gallery: preview, pending, or unlocked

### Viewing and feedback
- Full-screen photo viewer with previous and next
- Favorite photos with a heart
- Tap any spot on a photo to pin an edit note
- Read the photographer's replies on each note
- See which notes are pending or resolved
- Before and after slider for revised photos
- Filter a gallery by all photos, favorites, or open tweaks

### Paying and downloading
- Copy the photographer's payment details in one tap
- Tap "I've Paid" and add a payment note
- Download one full-resolution photo or the whole gallery as a ZIP with a folder name you choose
- Revised photos replace the originals in downloads

### Sharing
- Share a gallery with friends and family
- Add a personal message of up to 120 characters that types itself out when they open the link

---

## For guests

- Animated invite showing the message and who sent it
- Watermarked preview after signing in
- Unlock the gallery at its own guest price
- Request sent to the photographer for approval
- Full-resolution downloads once approved
- Invited galleries saved in the vault

---

## Booking and chat

### Find Photographers
- Directory searchable by area, handle, specialty, or bio
- Cards showing portfolio photos, starting price, and reward badges
- Full profiles with a paged portfolio and tap-to-enlarge photos

### Instant estimates
- Three-step quote builder: shoot type, details, and request
- Live total as you change the quantity and add-ons
- Itemized estimate with a preferred date and notes
- Quick question box for anything else

### Private chat
- Conversations visible only to the client and photographer in them*
- Quote, date, and status shown with each chat
- Photographers can send a meeting spot that opens in maps
- Photographers can mark a shoot completed, which closes the chat
- Messages typed before signing up are saved, then opened ready to send after the welcome tour

<sub>*Requires the current Firestore security rules. See [Setup](#setup).</sub>

---

## Accounts and sign-up

- Sign in with Google or email and password
- Password reset by email
- Photographer and client account types
- Unique @handles with live availability checks and automatic suggestions
- Guided photographer setup for payouts, public page, pricing, and add-ons
- Interactive welcome tour for each account type, with keyboard controls
- Self-service account deletion for photographers

---

## Design and mobile

- Clean black-and-white interface with smooth motion
- Layouts built for phones, tablets, and desktop
- Swipe between photos in the full-screen viewer
- Touch-friendly buttons and tap-to-open help tips
- Pop-ups designed to stay clear of the on-screen keyboard

---

## In progress

These are partly built but not ready to use yet:

- **PIN-protected galleries:** the 4-digit PIN screen exists, but photographers can't set a PIN yet
- **Scheduled gallery drops:** the countdown screen exists, but photographers can't set a release time yet
- **Default invite message:** the perk unlocks, but can't save a message yet
- **Feature voting:** votes are saved only on the voter's own device
- **Drag-and-drop upload:** click to choose photos for now
- **Side-by-side photo compare**

---

## Tech stack

- Single-page HTML, CSS, and JavaScript app with no build step
- Firebase Authentication and Cloud Firestore
- Google Drive API with the limited `drive.file` scope
- JSZip for in-browser ZIP downloads
- Google Fonts

### Files

```text
index.html      Main application
privacy.html    Privacy policy
terms.html      Terms of use
favicon.png     Site icon
```

---

## Setup

1. In Firebase, enable **Authentication** (Google and Email/Password) and **Cloud Firestore**.
2. Add your domain to Firebase's authorized domains.
3. Enable the **Google Drive API** and set up the OAuth consent screen with the `drive.file` scope.
4. Publish Firestore security rules covering the `users`, `galleries`, and `inquiries` collections.
5. Replace the Firebase config in `index.html` if you're using your own project.
6. Upload all four files to the same folder on any static host.

### Good to know

- Payments happen outside folio. It never processes cards or holds money.
- Originals stay in the photographer's Google Drive, shared as "Anyone with the link" so downloads work. Photographers can remove that access in Drive at any time.
- Deleting a gallery in folio does not delete its files from Google Drive.

---

## Legal

- [Privacy Policy](privacy.html)
- [Terms of Use](terms.html)

Questions? **support@tryfolio.live**
