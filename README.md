# Spartan Rottweilers — Website Design & Development

A website for Spartan Rottweilers, a KUSA-registered Rottweiler breeder in Cape Town, South Africa. It showcases the kennel's dogs and puppies, tells the kennel's story, and makes it easy for prospective buyers to get in touch.

**Live site:** [spartanrottweilers.co.za](https://spartanrottweilers.co.za)
**Status:** ✅ Completed and handed over to the client (December 2026)

---

## Project Brief

The client came in with two draft pages and no defined structure. This project covered planning, design, build, launch and handover.

### Client Goals
- Promote the kennel and show its dogs and puppies
- Build clientele and make it easy to start an enquiry
- Present the kennel as warm, trustworthy and professional

### Target Audience
- First-time dog owners and new puppy buyers
- Experienced dog owners and breed enthusiasts
- Existing clients looking for updates

---

## Screenshots

<p>
  <img src="screenshots/desktop.webp" alt="Spartan Rottweilers website on desktop" width="68%">
  &nbsp;
  <img src="screenshots/mobile.jpg" alt="Spartan Rottweilers website on a phone" width="24%">
</p>

---

## Features

- **Our Dogs:** cards for each dog that open a pop-up with photos, pedigree (sire and dam) and story
- **Puppy Gallery:** photo grid with a full-screen viewer, two photos per row on phones
- **Enquiry form:** sends enquiries to the client's email through Web3Forms, with a spam trap and a thank-you page
- **Direct contact:** WhatsApp, call and email buttons
- **Mobile-friendly:** works on phones, tablets and computers
- **SEO:** keyword-focused title and description, sharing previews for WhatsApp and Facebook, and business details for Google (LocalBusiness structured data)
- **Easy to update:** dogs and puppies are listed in `script.js`, with plain-English notes so a non-developer can add or change them

---

## My Role

I worked on this project from client discovery through to handover:
- Ran a client discovery questionnaire to define goals, structure and design direction
- Designed and built the site, and made changes from client feedback
- Moved the site from an unfinished WordPress install to a fast static site on the client's own hosting (Xneelo)
- Set up the secure https redirect, browser and home-screen icons, and the enquiry form
- Tested the live site on desktop and mobile, including a full enquiry and reply test
- Wrote a plain-English handover guide so the client and their IT team can run the site without me

## Tech Stack / Tools

- **Code:** HTML, CSS and JavaScript (no framework or build step)
- **Forms:** Web3Forms
- **Hosting:** Xneelo, files uploaded with FileZilla (FTP)
- **Editor:** VS Code
- **Version control:** Git / GitHub

## Repo Structure

```
spartan-rottweilers-website/
├── index.html        # the main page
├── thank-you.html    # shown after an enquiry is sent
├── style.css         # design and layout
├── script.js         # dog and puppy lists, pop-ups, menu
├── images/           # logo, dog photos and puppies/ folder
├── screenshots/      # README screenshots (not uploaded to the live site)
├── favicon.ico       # browser tab icon
├── apple-touch-icon.png  # phone home-screen icon
└── .htaccess         # redirects http:// to https://
```

---

## Notes

This project is part of my software engineering portfolio. It was real client work rather than a self-directed exercise, covering requirements gathering, feedback rounds, hosting migration, launch and handover, with version control from the start.
