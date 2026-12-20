# Royal Tulip Kathmandu — Hotel Website Concept

A front-end website concept for a hotel in Kathmandu, Nepal. This independent demo explores a premium hospitality website experience with an interactive booking journey, room and venue discovery, guest enquiries, and a browser-based staff portal prototype.

> **Unofficial concept / portfolio project.** This project was created independently for learning and demonstration purposes. It is not an official Royal Tulip / Louvre Hotels Group website, is not commissioned or endorsed by the hotel, and does not accept real reservations or payments.

## Preview

Open `index.html` in a modern browser, or deploy the repository with GitHub Pages to view the static demo online.

## 🌐 Live Demo

[**View Royal Tulip Kathmandu Website →**](https://sushantdeo7-byte.github.io/royal-tulip-kathmandu/)

## 📸 Project Showcase

### Homepage
![Homepage](screenshots/homepage.png)

### Rooms & Accommodation
![Rooms](screenshots/rooms.png)

### Interactive Booking
![Booking](screenshots/booking.png)

### Admin Dashboard
![Dashboard](screenshots/dashboard.png)

### Mobile Experience
![Mobile](screenshots/mobile.jpg)

## Features

- Responsive hotel landing page and navigation
- Room and venue discovery sections
- Booking-flow interface with dates, guests, room selection, add-ons, and promotional pricing
- Event, wedding, dining, and contact enquiry forms (demonstration only)
- Gallery with interactive viewing
- English / Nepali interface text switching
- NPR, INR, and USD currency display
- Staff portal interface prototype with reservation and property-management-style views
- Browser-side demo state persistence using `localStorage`
- Motion and scroll effects, including `IntersectionObserver`

## Tech stack

- HTML5
- CSS3 (custom responsive styling and animations)
- Vanilla JavaScript
- Local image and font assets (WebP, JPEG, PNG, WOFF2)

No build step or package installation is required.

## Run locally

1. Clone this repository.
2. Open `index.html` in a modern browser.

For a local HTTP server, run this from the project directory:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Demo limitations

This is a static front-end prototype, not a production booking platform.

- Booking, enquiry, and staff-portal interactions are demonstrations.
- Demo state is stored in the browser with `localStorage`; it is not shared across devices or users.
- There is no backend, database, account authentication, email delivery, or live room inventory.
- No real payment is processed. Payment-related UI must not be used to submit real payment details.
- Any displayed rates, availability, reviews, business details, or calculated revenue examples should be treated as illustrative and independently verified.

## Deployment with GitHub Pages

1. Push the repository to GitHub.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and `/ (root)`, then save.
5. GitHub Pages will provide the published URL after deployment completes.

## Assets and brand notice

The project includes image, logo, and font assets in `img/` and `fonts/`. Before making this repository public or deploying it, confirm that you have permission to redistribute and publicly display every third-party photograph, logo, and font file. Do not assume that publicly viewable hotel imagery is free to reuse. If permissions are unclear, replace the assets with material you own or have licensed, and retain the relevant attribution/licence notices.

The Royal Tulip name and related marks belong to their respective owners. They are referenced only to identify the subject of this independent concept.

## Author

Created as an independent portfolio / learning project.
