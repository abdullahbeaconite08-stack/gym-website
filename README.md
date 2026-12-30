# [Gym Name] website

A mobile-first, single-page gym website built as a lightweight static HTML/CSS/JavaScript site. The current page is intentionally filled with editable placeholders where the gym has not provided verified business details.

## Preview

Open `index.html` in a browser or enable GitHub Pages for the repository's `main` branch and root folder.

## Before launch

Replace all bracketed placeholders in `index.html`, including:

- Gym name, city/neighborhood, address, phone, email, hours, transit and parking details
- Plan prices, billing frequency, access hours, facilities, class inclusions, guest privileges, restrictions, and one-time fees
- Offer dates, eligible plans and locations, eligibility rules, monthly or upfront billing, free-month start, renewal, fees, limits, and required agreement
- Trainer names, approved photos, specialties, verified credentials, session options, and rates
- Live class information, availability, booking/cancellation rules, and accessibility details
- Privacy, terms, membership agreement, cancellation process, and other required policies

The hero and supporting photos use remote Unsplash image URLs. Replace them with gym-approved photos and descriptive alt text if available.

## Connections required

The current forms demonstrate layout and browser-side validation only. They do not submit data or create accounts.

1. Connect a secure payment provider and membership-management provider for enrollment, recurring billing, receipts, and member records. Do not collect or store raw payment-card details in this site.
2. Connect a scheduling provider for live classes, spaces, reservations, and cancellations.
3. Add secure authentication before displaying member-specific data or actions.
4. Connect an email/CRM service to deliver contact and join inquiries, and send signup confirmations with exact offer terms and next steps.
5. Connect the map and verify accessibility, hours, location, and contact information.
6. Add an approved analytics provider to the event hooks noted in the page.

## Offer and rewards configuration

Keep a single source of truth for offer terms across the offer banner, plan card, enrollment review, confirmation, and FAQ. Confirm what happens after the free month and disclose recurring amount, frequency, next charge date, fees, eligibility, and cancellation terms before payment. Obtain an affirmative recurring billing choice where applicable.

Set the Stronger Together Rewards point values, milestone rules, redemption values, limits, expiration, fraud controls, and opt-in/nudge preferences before enabling member rewards.

## Editing

All content and styles are in `index.html`. The page uses vanilla HTML, CSS, and JavaScript with no build step or third-party runtime dependency. Font and photo assets currently load from external providers.
