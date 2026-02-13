# 🤖 AI-Powered QR Code Generator

A **comprehensive, AI-enhanced QR Code Generator Web Application** built
as a **single HTML file**, designed to create highly customizable,
secure, and intelligent QR codes directly in the browser.

This project combines **QR generation, AI-based analysis, security
intelligence, and advanced customization** into a lightweight,
installation-free application.

------------------------------------------------------------------------

## 🚀 Overview

The **AI-Powered QR Code Generator** allows users to generate QR codes
for multiple data types while performing **real-time AI analysis**,
including:

-   🔒 URL threat detection
-   📊 Text sentiment analysis
-   🔗 Smart URL shortening
-   ⏱️ Time-based and one-time QR validation

All processing happens **client-side**, ensuring privacy, speed, and
offline usability.

------------------------------------------------------------------------

## ✨ Core Features

### Multiple Content Types

-   🌐 URL (with AI security scanning & shortening)
-   📝 Plain Text (with AI sentiment analysis)
-   📶 WiFi Credentials (SSID, password, encryption)
-   👤 vCard Contact (name, phone, email, organization)

------------------------------------------------------------------------

## 🧠 AI-Based Smart Analysis

### 🔒 AI URL Security Scanner

Automatically analyzes URLs using intelligent rule-based AI detection:

-   HTTPS verification
-   Suspicious domain detection (.tk, .ml, .ga)
-   IP address usage detection
-   URL shortener identification
-   Phishing keyword detection
-   Threat scoring (0--100)
-   Real-time risk reporting

### 📊 AI Sentiment Analysis

Real-time sentiment classification:

-   Positive / Neutral / Negative detection
-   Sentiment scoring (0--100)
-   Keyword-based NLP analysis
-   Live visual indicators

------------------------------------------------------------------------

## 🔗 Smart URL Shortener

Integrated with **is.gd API**: - Permanent shortened URLs - One-click
copy functionality - Clickable test links - Automatic fallback system -
LocalStorage tracking

------------------------------------------------------------------------

## 🎨 Customization System

### Visual Design Controls

-   Custom foreground & background colors
-   Custom QR eye colors
-   Size options (256px, 512px, 1024px)
-   Quiet zone adjustment
-   Error correction levels (L, M, Q, H)

### Templates

-   Business Card
-   Event Ticket
-   Product Label
-   Restaurant Menu
-   Social Media

------------------------------------------------------------------------

## 🔐 Advanced Security Features

### One-Time Use QR Codes

-   QR becomes invalid after first scan
-   Unique tracking link generated
-   Scan status stored locally

### ⏱️ Time-Based Expiry

-   Presets: 5min, 15min, 30min, 1hr, 6hrs, 24hrs
-   Custom duration support
-   Live countdown timer
-   Automatic invalidation

------------------------------------------------------------------------

## 💾 Export Options

-   🖼 PNG Download
-   🧾 SVG Vector Export
-   📋 Copy to Clipboard

------------------------------------------------------------------------

## 🛠️ Technical Implementation

**Technologies Used** - HTML5 - CSS3 - Vanilla JavaScript - QRCode.js -
Canvas API - LocalStorage - is.gd API

**Key Highlights** - Single-file application - Fully client-side
processing - Privacy-focused - Responsive design - Offline support
(except shortening)

------------------------------------------------------------------------

## 📦 Data Storage Structure

``` javascript
localStorage:
qrDataStore = {
  [qrId]: {
    originalData: string,
    created: timestamp,
    scans: number,
    oneTime: boolean,
    used: boolean,
    expires: timestamp,
    targetUrl: string
  }
}
```

------------------------------------------------------------------------

## 🎯 Use Cases

-   Business cards & branding
-   Event ticketing systems
-   Restaurant menus
-   Marketing campaigns
-   Secure sharing
-   WiFi access sharing
-   Contact exchange

------------------------------------------------------------------------

## 🚀 How to Run

1.  Download `qr-code-generator.html`
2.  Open in any modern browser

✅ No installation required.

------------------------------------------------------------------------

## 🧩 Project Information

  Property        Value
  --------------- -------------------------
  File Type       Single HTML Application
  Processing      Client-Side
  Backend         None
  Compatibility   All Modern Browsers
  License         Open Source

------------------------------------------------------------------------

## 🎉 Project Highlights

-   🤖 AI-Enhanced QR Generation
-   🔒 Built-in Security Intelligence
-   📊 Real-Time Smart Analysis
-   ⚡ Zero Setup Required
-   🌐 Works Offline
-   🎨 Highly Customizable
-   🖨 Print-Ready Export
-   🔐 Privacy-Focused Design

------------------------------------------------------------------------

## 💡 Why This Project Matters

This project demonstrates practical integration of:

-   AI-based analysis systems
-   Frontend engineering
-   Security-focused design
-   Real-time data processing
-   Advanced browser APIs

Ideal for: - AI / ML Internships - Data Analytics Roles - Software
Engineering Positions
