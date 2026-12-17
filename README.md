# DodoFile

**Every tool for every file.**

I built DodoFile because I kept needing small file jobs done — merge a PDF, shrink a photo to an exact KB for an exam form, convert PNG to JPG — and every site I found wanted uploads, sign-ups, watermarks or payment. So this one does all of it in your browser. Your files never leave your device.

## Try it live

**[dodofile.vercel.app](https://dodofile.vercel.app)** — just open it, no sign-up.

Mirror: [dodofile.manish-dhurandhar1.workers.dev](https://dodofile.manish-dhurandhar1.workers.dev)

## What you can do

110 tools, grouped so you can find things fast:

- **PDF** — merge, split, compress, rotate, extract, reorder, watermark, page numbers, sign, redact, compare, edit and fill forms
- **Format converter** — PDF ↔ Word, Excel/PowerPoint → PDF, PDF → Excel, image ↔ PDF, PNG ↔ JPG and more
- **Images** — resize/compress to exact KB, crop, filters, collage, background remover, HEIC → JPG
- **Exam & form presets** — custom size first, then JEE, NEET, SSC, CUET, UPSC, CAT and other exam photo/signature sizes
- **Scan & OCR** — document scanner and OCR in English, Hindi and more
- **Video & audio** — trim, merge, captions, GIF conversion
- **Everyday stuff** — QR codes, resume builder, JSON/CSV tools, calculators, ZIP/unzip, batch jobs

Search by what you want to do ("png to jpg", "neet photo", "sign pdf") or browse by category.

## Why browser-local

- Files are opened, processed and saved inside your browser tab — nothing is uploaded
- No account, no password, no daily limit, no watermark
- Works on phone and computer, can be installed as an app
- 12 languages, light/dark mode

One honest note: Office conversion and OCR run on your device and rebuild the layout cleanly, so results may not be pixel-identical to Microsoft Office.

## Run it yourself

It's a static site — one `index.html`, no build step:

```bash
npx serve .
```

Or deploy it free on Vercel / Cloudflare. Heavy engines load from public CDNs only when a tool needs them. There are no API keys or secrets in this repo.

## Support

DodoFile is free for everyone. If it saved your time, you can
[buy me a coffee](https://buymeacoffee.com/manishdhurandhar).

Found a bug, want a new tool, or want to advertise? Use the **Mail us** /
**Advertise here** buttons on the site, or write to manish.dhurandhar1@gmail.com.

## Licence

Open source. Third-party libraries keep their own licences; notices are in the code.
