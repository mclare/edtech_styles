# Brightspace Custom Widgets (Brock University)

A collection of custom D2L Brightspace widgets built primarily for Brock University projects and experiments. Not all widgets in this repository are actively deployed in production.

---

## Get Site Status
Displays course availability details—such as start/end dates and active/published status—directly to instructors on a Course Offering Homepage. 

* **Status:** Retired / Not in active use. Superseded by [ActivateCourse 2.0](https://github.com/Imangazin/ActivateCourse-2.0) and D2L's native November 2026 release feature, [Display course status and dates in course banners and titles](https://community.d2l.com/brightspace/kb/articles/35700-november-2026-20-26-11#:~:text=top-,Homepages%20and%20Navbars%20%E2%80%93%20Display%20course%20status%20and%20dates%20in%20course%20banners%20and%20titles).

---

## Mobile Tools
Helps learners and instructors connect Brightspace to their mobile devices by pairing a personalized calendar subscription handoff ("All Calendars and Tasks") with direct download links for the **Brightspace Pulse** app.

* **How it works:** Fetches the logged-in user's private `.ics` feed URL from Brightspace's Calendar Subscription endpoint using `{OrgUnitId}` and session cookies—no external server or API keys required.
* **Platform-aware handoff:** Renders a one-tap `webcal://` subscription button on iOS, iPadOS, and desktop browsers, while automatically switching to a **Copy Feed URL** (`https://`) button on Android (where `webcal://` links are not reliably supported by Google Calendar).
* **Requirements:** Must be deployed **unsandboxed** so same-origin `fetch()` requests can read the user's calendar feed endpoint.

### Screenshots

**iOS (`webcal://` Handoff)**  
![Mobile Tools widget on iPhone 16](sample%20images/Mobile%20Tools%20widget-iPhone%2016.png)

**Android (Before Copying)**  
![Mobile Tools widget on Samsung Galaxy A55 before copying](sample%20images/Mobile%20Tools%20widget-Samsung%20Galaxy%20A55-pre-copy.png)

**Android (After Copying)**  
![Mobile Tools widget on Samsung Galaxy A55 after copying](sample%20images/Mobile%20Tools%20widget-Samsung%20Galaxy%20A55-copied.png)

### Variants
* **Mobile-Only (Auto-Hiding):** Detects desktop browsers and hides the entire parent `.d2l-widget` card (and skips the background network request) so only mobile and tablet users see the prompt. Append `?showMobileTools=1` to the homepage URL to force-display the widget on a desktop browser for testing.
* **Always-Visible (Standard):** Displays the widget across all devices, allowing desktop users (such as macOS Calendar or Outlook users) to subscribe directly alongside mobile users.