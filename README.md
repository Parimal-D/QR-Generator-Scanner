# QR Code Generator & Scanner

A simple Next.js web app for **generating, downloading, and scanning QR codes** directly in the browser.

## Tech Stack

* Next.js 14
* React 18
* TypeScript
* Tailwind CSS
* qrcode.react
* html5-qrcode
* html-to-image

## Project Structure

```text
app/
├── page.tsx
├── globals.css
├── generator/
│   ├── page.tsx
│   ├── layout.tsx
│   └── style.css
└── scanner/
    ├── page.tsx
    └── layout.tsx

public/
└── assets/
    └── images/

next.config.mjs
tailwind.config.ts
package.json
```

## Features

* Generate QR codes from text or URLs
* Download generated QR codes as PNG
* Scan QR codes using the device camera
* Copy scanned results to the clipboard
* Responsive UI with Tailwind CSS

## Getting Started

### Install

```bash
git clone <YOUR_GIT_URL>
cd <PROJECT_NAME>
npm install
```

### Development

```bash
npm run dev
```

Open `http://localhost:3000`.

### Production

```bash
npm run build
npm run start
```

### Lint

```bash
npm run lint
```

## Routes

| Route        | Description                    |
| ------------ | ------------------------------ |
| `/`          | Home page                      |
| `/generator` | Generate and download QR codes |
| `/scanner`   | Scan QR codes using the camera |

## Environment Variables

No environment variables are required for the core functionality.

> Camera access requires browser permission and may require HTTPS in production.
