
## 🚀 Featured Projects
### 🌃 Star Party 🌐 **[Live site](https://star-party.thenugespeaks.workers.dev/)**
**Star Party** is a cross-platform Flutter web, mobile, and desktop app featuring a searchable database of star parties and permanent dark sky sites for amateur astronomers and stargazers. 
<details open>
<table>
  <tr>
    <td width="70%" valign="top">

**Star Party** Easily filter locations by event type, darkness rating (using color-coded **Bortle 1–9** badges), and map bounds, toggle a global light pollution overlay, plan multi-stop stargazing itineraries, and log your observing sessions—all inside a dark-adapted glassmorphic UI with a one-click **Night Vision** red-shift mode.

Anyone can browse the database immediately in **Guest Mode** with no login required. Signing in with email or Google OAuth (powered by Supabase) unlocks saving and community contributions: RSVP to upcoming star parties, submit or edit star parties and dark sky sites (with URL auto-extraction and automatic geocoding), keep an observation log with RA/DEC coordinates, and manage your personal gear list.

### Highlights
- **Searchable Star Party & Dark Sky Site Database:** Filter by **All**, **Star Parties** (Stellar Teal), or **Dark Sky Sites** (Purple Moon), search by location or target, sort chronologically or alphabetically, and filter by maximum **Bortle Class (1–9)** with standard color-coded darkness badges.
- **Instant Guest Mode:** Explore the full directory, interactive map, event galleries, and Night Vision mode right from the home page without signing in; sign-in prompts appear only when saving changes.
- **Interactive Map & Light Pollution Overlay:** Browse sites on a dark map with a toggleable World Atlas 2022 light pollution layer, map-bounds filtering, and chronological travel routes connecting your RSVP'd events.
- **Community Submissions & Galleries:** Add new star parties or dark sky sites manually or by pasting a website URL for auto-extraction, complete with geocoding, Bortle estimation, site amenities, and multi-photo carousels.
- **Observation Log, Gear Locker & Night Vision Mode:** Record targets with Right Ascension/Declination coordinates and field notes, track your telescopes and cameras, and switch on crimson red-shift mode to protect dark-adapted vision at the eyepiece.

    </td>
    <td width="30%" valign="top">

### Tech Stack

**Core Framework & State**<br>
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-00B4D8?style=flat-square&logo=dart&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google%20Fonts-4285F4?style=flat-square&logo=googlefonts&logoColor=white)

**Backend & Database**<br>
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Mapping & Geospatial**<br>
![Esri ArcGIS](https://img.shields.io/badge/Esri%20ArcGIS-0079C1?style=flat-square&logo=esri&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap%20Nominatim-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)

**Hosting, CI/CD & Tooling**<br>
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-4285F4?style=flat-square&logo=google&logoColor=white)
![Google Stitch](https://img.shields.io/badge/Google%20Stitch-1A73E8?style=flat-square&logo=google&logoColor=white)

</td>
</tr>
</table>


<summary><strong>Screenshots</strong></summary>

<table>
  <tr>
    <td width="33%"><img src="https://github.com/thenugespeaks/software-portfolio/blob/main/star-party-dashboard.png" alt="Star Party dashboard"></td>
    <td width="33%"><img src="https://github.com/thenugespeaks/software-portfolio/blob/main/star-party-search.png" alt="Find a Star Party map and list"></td>
    <td width="33%"><img src="https://github.com/thenugespeaks/software-portfolio/blob/main/star-party-event-details.png" alt="Star Party event details"></td>    
  </tr>
  <tr>
    <td width="33%"><img src="https://github.com/thenugespeaks/software-portfolio/blob/main/star-party-user-profile.png" alt="Star Party user profile"></td>
  </tr>
</table>

</details>

---

### 🎭 Scriptocracy

**A submissions tracker and reminder bot for playwrights.** Scriptocracy keeps a database of theaters, festivals, and contests a playwright has submitted to, tracks each submission's status, and sends automatic reminders so deadlines and follow-ups never slip.
<details open>
<table>
  <tr>
    <td width="70%" valign="top">

## Overview

Playwrights spend a lot of time hunting down submission opportunities, keeping track of deadlines, and remembering which scripts went where. Scriptocracy brings all of that into one web app:

1. **A crowdsourced opportunities database:** Playwrights share submission opportunities from theater companies, festivals, retreats, and residencies, so everyone benefits from what the community finds.
2. **A submissions tracker:** Assign your scripts to opportunities and track each submission from "watching" to "sent" to "accepted."
3. **A personal bot:** Scriptocracy watches your deadlines for you and sends email reminders, so you can set it and forget it.

## Features

### 🔍 Browse and Search Opportunities
- Browse a shared database of submission opportunities, with or without deadlines
- Search instantly by name (for example, "The Flea Theater")
- Filter by category, location (New York, Chicago, San Francisco, and more), electronic submissions only, retreats, and other tags
- Show deadline-based opportunities only, or reset all filters with one click

### ➕ Submit Opportunities
- Post new opportunities with a name, start date, deadline (or mark as open-ended), category, location, and tags
- **Recurring opportunities:** Mark annual opportunities (like the O'Neill) as recurring, and the system automatically creates next year's entry after the deadline passes
- **Private opportunities:** Keep an opportunity visible only to you, or share it publicly with the community

### 📧 Submit Opportunities by Email
- Forward any submission opportunity email to Scriptocracy's email bot, even from your phone
- The system parses the email, creates an opportunity, and links it to your account
- Emailed opportunities land in your dashboard queue and are set to private by default, so you can clean them up before publishing

### 👀 Watch List and Reminders
- Watch any opportunity with one click, much like "liking" a post
- Get a **weekly email report** with an inspirational quote, newly added opportunities, and your upcoming deadlines
- Get **final notice emails** a day or two before each deadline you're watching
- Add any opportunity to **Google Calendar** with one click

### 📝 Script Submission Tracker
- Add your scripts (with type, such as full-length play, and optional character lists)
- Assign scripts to the opportunities you're watching
- Set a status for each submission (watching, sent, accepted)
- Add notes to each submission, shown as hover tooltips
- Sort by deadline and filter by text or status

### 📊 Dashboard
- See active scripts, sent scripts, and acceptances at a glance
- Review opportunities you've emailed in that are waiting to be edited

### ⚙️ Account Settings
- Upload a profile image
- Manage email subscriptions for weekly reports and final notices

## Tech Stack

<!-- Fill in the technologies used, for example: -->
- **Front end:** Meteor.js and Handlebars
- **Back end:** Node.js
- **Database:** MongoDB
- **Email:** Mailgun (inbound email parsing and scheduled reports)

## Getting Started

New users join by email invitation:
1. Click **Accept Invitation** in the invite email
2. Choose a username and password
3. Start browsing the submissions database

    </td>
    <td width="30%" valign="top">
[![Scriptocracy demo video](https://img.youtube.com/vi/93nW1sh3V8I/maxresdefault.jpg)](https://www.youtube.com/watch?v=93nW1sh3V8I)

▶️ *Click the image to watch the full 12-minute demo on YouTube.*
### Tech Stack

**Core Framework & State**<br>
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![Riverpod](https://img.shields.io/badge/Riverpod-00B4D8?style=flat-square&logo=dart&logoColor=white)
![Google Fonts](https://img.shields.io/badge/Google%20Fonts-4285F4?style=flat-square&logo=googlefonts&logoColor=white)

**Backend & Database**<br>
![Supabase](https://img.shields.io/badge/Mongodb-3FCF8E?style=flat-square&logo=mongodb&logoColor=white)

**Mapping & Geospatial**<br>
![Esri ArcGIS](https://img.shields.io/badge/Esri%20ArcGIS-0079C1?style=flat-square&logo=esri&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap%20Nominatim-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)

**Hosting, CI/CD & Tooling**<br>
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-4285F4?style=flat-square&logo=google&logoColor=white)
![Google Stitch](https://img.shields.io/badge/Google%20Stitch-1A73E8?style=flat-square&logo=google&logoColor=white)

</td>
</tr>
</table>


<summary><strong>Screenshots</strong></summary>

<table>
  <tr>
    <td width="33%"><img src="https://github.com/thenugespeaks/software-portfolio/blob/main/star-party-dashboard.png" alt="Star Party dashboard"></td>
    <td width="33%"><img src="https://github.com/thenugespeaks/software-portfolio/blob/main/star-party-search.png" alt="Find a Star Party map and list"></td>
    <td width="33%"><img src="https://github.com/thenugespeaks/software-portfolio/blob/main/star-party-event-details.png" alt="Star Party event details"></td>    
  </tr>
  <tr>
    <td width="33%"><img src="https://github.com/thenugespeaks/software-portfolio/blob/main/star-party-user-profile.png" alt="Star Party user profile"></td>
  </tr>
</table>

</details>

<table>
  <tr>
    <td width="33%"><img src="./screenshots/scriptocracy-1.png" alt="Scriptocracy dashboard"></td>
    <td width="33%"><img src="./screenshots/scriptocracy-2.png" alt="Scriptocracy submissions list"></td>
    <td width="33%"><img src="./screenshots/scriptocracy-3.png" alt="Scriptocracy reminder settings"></td>
  </tr>
</table>

▶️ **[Watch the video demo](https://youtu.be/TODO)** &nbsp;·&nbsp; 🌐 **[Live site](https://TODO)** &nbsp;·&nbsp; 💻 **[Source code](https://github.com/thenugespeaks/TODO)**

**Tech stack**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
<!-- TODO: confirm these badges match what Scriptocracy is actually built with -->

<br>

### 🎬 Actors DB

**A private actor database for a theater lab.** Actors DB lets the lab's organizers search, filter, and manage their roster of actors (headshots, contact details, and casting notes) in one secure, members-only place. It's built on the Scriptocracy platform, so it reuses that codebase for a second real-world client.

<table>
  <tr>
    <td width="33%"><img src="./screenshots/actorsdb-1.png" alt="Actors DB roster view"></td>
    <td width="33%"><img src="./screenshots/actorsdb-2.png" alt="Actors DB actor profile"></td>
    <td width="33%"><img src="./screenshots/actorsdb-3.png" alt="Actors DB search and filters"></td>
  </tr>
</table>

▶️ **[Watch the video demo](https://youtu.be/TODO)** &nbsp;·&nbsp; 💻 **[Source code](https://github.com/thenugespeaks/TODO)**
<!-- Private app? Keep the demo video and delete the source link. -->

**Tech stack**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
<!-- TODO: confirm -->

<br>

### 📈 Full-Stack Stock Quotes App

**Real-time stock quotes with a personal watchlist.** Users look up any ticker, see live price data and charts, and save the stocks they follow to a watchlist that persists between visits.

<table>
  <tr>
    <td width="33%"><img src="./screenshots/stocks-1.png" alt="Stock app quote search"></td>
    <td width="33%"><img src="./screenshots/stocks-2.png" alt="Stock app price chart"></td>
    <td width="33%"><img src="./screenshots/stocks-3.png" alt="Stock app watchlist"></td>
  </tr>
</table>

▶️ **[Watch the video demo](https://youtu.be/TODO)** &nbsp;·&nbsp; 🌐 **[Live site](https://TODO)** &nbsp;·&nbsp; 💻 **[Source code](https://github.com/thenugespeaks/TODO)**

**Tech stack**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-0EA5E9?style=flat-square&logo=fastapi&logoColor=white)
<!-- TODO: confirm, and add the market-data API you use (e.g. Finnhub, Alpha Vantage) -->

<!-- ─── Copy this block to add another project ───────────────────────
<br>

### 🔧 Project Name

**One-line hook.** Two sentences on what it does and who it's for.

<table>
  <tr>
    <td width="33%"><img src="./screenshots/project-1.png" alt=""></td>
    <td width="33%"><img src="./screenshots/project-2.png" alt=""></td>
    <td width="33%"><img src="./screenshots/project-3.png" alt=""></td>
  </tr>
</table>

▶️ **[Watch the video demo](https://youtu.be/TODO)** &nbsp;·&nbsp; 💻 **[Source code](https://github.com/thenugespeaks/TODO)**

**Tech stack**

![Tech](https://img.shields.io/badge/Tech-111827?style=flat-square)
───────────────────────────────────────────────────────────────────── -->

---

## 🏢 Professional Highlights

> Client work is private. Here's what I've built for the companies I've worked with.

- **ATS integration platform (Symphony Talent).** Designed and built 30+ integrations connecting an assessment platform to major applicant tracking systems with REST APIs, OAuth, webhooks, Java, and AWS Lambda. The Bullhorn integration is one reusable, configurable build that serves 20–30 clients.
- **E-commerce and payments.** Redesigned the checkout flow and added Stripe payment processing, generating $500K+ in revenue within three years. Earlier, I integrated MeS Payment Systems.
- **Enterprise career sites (Hodes).** Led architecture for high-traffic recruiting platforms for Bank of America, Microsoft, the FBI, and UTC, and owned the SmartPost recruitment platform end to end.
- **Defense software (Litton/PRC).** Contributed to a cross-platform intrusion detection system adopted by two government agencies.

---

## 🧰 Tech Toolbox

**Languages & frameworks**<br>
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Meteor](https://img.shields.io/badge/Meteor.js-DE4F4F?style=flat-square&logo=meteor&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Integrations, cloud & APIs**<br>
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![REST](https://img.shields.io/badge/REST_APIs-0EA5E9?style=flat-square)
![OAuth](https://img.shields.io/badge/OAuth-EB5424?style=flat-square&logo=auth0&logoColor=white)
![Webhooks](https://img.shields.io/badge/Webhooks-6366F1?style=flat-square)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white)

**Databases & platforms**<br>
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![WordPress](https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white)
![Sitecore](https://img.shields.io/badge/Sitecore-EB1F1F?style=flat-square)

**AI-assisted development**<br>
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/GitHub_Copilot-000000?style=flat-square&logo=githubcopilot&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

---

<div align="center">

### 📫 Let's talk

I'm looking for my next senior engineering role. Integrations, full-stack, or platform work is a great fit.<br>
**[thenugespeaks@gmail.com](mailto:thenugespeaks@gmail.com)** · **[LinkedIn](https://www.linkedin.com/in/don-nguyen-980a9074)**

</div>
