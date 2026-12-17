# Certificate Generator

A free, browser-based certificate maker: pick a category and design, add logos and signatures, and download print-ready certificates — for one person or for a whole event at once.

Live: https://certificate-generator-woad-nine.vercel.app

## The Problem

Organisers of hackathons, workshops, competitions and training events need certificates for dozens or hundreds of people, but the usual options are slow or costly: design tools take one certificate at a time, paid tools charge for bulk export, and uploading recipient lists and signatures to a server raises privacy concerns.

## Why I Built It

I built Certificate Generator so any organiser can make professional certificates in minutes, for free, without signing up and without sending anyone's name, photo or signature to a server.

## How It Works

Everything runs in the browser, in a single `index.html` page. The user chooses one of 10 categories — Cyber Security, Technology, Science, Academic, Sports, Arts & Culture, Corporate, Workshop, Hackathon or Training — then picks a design from the design engine: 8 colour palettes x 6 frames x 4 layouts x 5 fonts x 4 textures, giving 3,840 distinct variants per category, with a live design count, a variant gallery and a "Surprise Me" randomiser that never repeats the current design. The user enters the recipient, event, date and certificate text, chooses a position or rank (Participation, 1st, 2nd or 3rd Position, or a custom label such as "Winner"), and can upload 0–4 logos, a full-cover background image, a watermark, and up to 3 signatories with signature photos, names and titles. Signature photos get automatic paper-background removal, so only the ink strokes are kept. The certificate is previewed live and downloaded as a PNG or as a PDF (A4 landscape). For bulk use, recipients are imported from an Excel/CSV file, from a photo of a printed or handwritten list (OCR), or by pasting a list; each row is reviewed and edited in a table, then every certificate is generated and downloaded as a single ZIP file, one PNG per recipient. Optional email sending uses the organiser's own free EmailJS account; without it, per-person mailto Compose buttons are offered instead.

## Technologies Used

- HTML, CSS and vanilla JavaScript in a single page
- SheetJS for reading Excel/CSV files
- Tesseract.js for OCR of photographed recipient lists
- JSZip for the bulk ZIP download
- EmailJS (optional) for sending certificates by email
- Vercel for hosting

## Architecture

The whole application is one self-contained page, `index.html`, plus `vercel.json` for deployment. There is no build step, no server and no database: the design engine, logo and signature handling, background-removal, live preview, PNG/PDF export, bulk import (Excel/CSV, OCR and pasted lists), the review table and ZIP generation all run as client-side JavaScript in the browser. EmailJS settings, when the organiser chooses to use them, are stored only in the browser's localStorage. Because there is no server, the files in the repository are exactly the files that are deployed.

## Privacy

Recipient names, uploaded logos, background images and signature photos are processed locally in the browser and are never uploaded to a server. The only exception is optional bulk email: if the organiser configures their own EmailJS account, the generated certificate image and the recipient's email address are sent through EmailJS to deliver that email. Without EmailJS configured, nothing leaves the device except the files the user downloads.

## How to Run It

There is no build step and nothing to install. Open `index.html` in a browser, or serve the folder with any static server (the `npx` command below requires Node.js):

```bash
npx serve .
```

To deploy, import the repository into Vercel. No environment variables are needed; EmailJS is configured in the browser by the organiser, not in the deployment.

## Limitations

- All work happens in one browser session; there are no saved projects or accounts, so a closed tab loses unsaved work.
- Bulk email sending needs the organiser's own EmailJS account and template, with an attachment variable named `certificate_image` and `to_email` for the recipient.
- OCR of photographed lists depends on the quality of the photo and handwriting, so imported names should be checked in the review table.
- PDF export is A4 landscape only.

## What I'd Improve Next

- Add saveable templates and projects in the browser so a design can be reused for the next event.
- Add more certificate sizes and orientations.
- Improve OCR accuracy and add a spell-check pass on imported names.
- Add a direct print option alongside PNG and PDF download.

## Engineering Decisions

- **Fully client-side over a server and database:** uploads — including signatures and recipient lists — never leave the user's device, so the tool is free to run, needs no accounts and raises no privacy concerns.
- **A single self-contained page over a framework:** one `index.html` with no build step is easy to host, easy to copy and hard to break, which fits a tool that should just open and work.
- **A combinatorial design engine over a fixed set of templates:** 8 palettes x 6 frames x 4 layouts x 5 fonts x 4 textures gives 3,840 variants per category, so organisers get variety without anyone having to design thousands of templates by hand.
- **Bulk import from Excel, OCR and pasted lists over one import format:** organisers already have their lists in different forms, so accepting all three removes the step of reformatting a list before certificates can be made.
- **EmailJS configured by the organiser over a built-in mail service:** sending email needs the organiser's own account, so there is no shared mail key to abuse and no server cost, with mailto Compose buttons as the no-setup fallback.
