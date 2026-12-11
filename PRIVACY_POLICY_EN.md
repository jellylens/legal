# Privacy Policy

**JellyLens - visionOS Media Player**

**Effective Date:** 2026-12-10
**Version:** 1.6

---

## 1. Data Controller

The data controller responsible for data processing under GDPR is:

**Thies Schneider, Beyond Digital**
Germany

**Email:** vision@jellylens.com

The full postal address (Impressum, § 5 DDG) is available in the app under Settings → Legal; in the EU it is also shown in the trader information on the App Store product page.

---

## 2. General Information

JellyLens is a client application for self-hosted Jellyfin media servers. The app processes data exclusively to provide the contractually agreed functions (connecting to your server, playing media, storing playback positions).

**Important:** JellyLens does not send any data to the developer on its own, and it contains no analytics, tracking, or advertising. Your account and playback data is exchanged exclusively between the app and your own Jellyfin server. The exceptions are the public metadata lookups described in Section 5a (Wikipedia and TVmaze), which your device makes directly to those services only after your explicit consent, the App Store purchases described in Section 5b, and diagnostic information that reaches the developer only if you choose to share it (Section 4.6).

---

## 3. Legal Basis for Processing

Most processing is based on **Art. 6(1)(b) GDPR** (contract fulfillment): it is necessary to provide the app functions that you use by using the app.

The handling of a diagnostics file or e-mail you choose to send to the developer (Section 4.6) is based on **Art. 6(1)(f) GDPR** (legitimate interests: answering your request and fixing defects). You can object to this processing at any time (Section 7.5).

The lookups at Wikipedia and TVmaze (Section 5a) are based solely on your **consent under Art. 6(1)(a) GDPR**. Without your consent the app sends nothing to these services. You can withdraw your consent at any time with effect for the future (Section 7.6).

---

## 4. What Data is Processed?

### 4.1 Server Connection Data
- **What:** Server URL, username, authentication token
- **Purpose:** Establish connection to your Jellyfin server
- **Storage Location:** Locally on your device (Keychain, encrypted). So that the widgets can load your content, a copy of the server URL, user ID and access token is also kept in a file in the app's shared container on your device, protected by the system's data protection (encrypted at rest)
- **Transmission:** Only to your own Jellyfin server

### 4.2 Playback Data
- **What:** Playback positions, progress, "watched" status
- **Purpose:** Synchronization between devices, resume playback
- **Storage Location:** Locally on your device (on-device database) + on your Jellyfin server
- **Transmission:** Only to your own Jellyfin server

### 4.3 User Preferences
- **What:** Language, subtitle settings, audio track preferences
- **Purpose:** Personalization of app functions
- **Storage Location:** Locally on your device (UserDefaults)
- **Transmission:** None

### 4.4 Network Data
- **What:** Local network connections (for server discovery)
- **Purpose:** Automatic discovery of Jellyfin servers on local network
- **Storage Location:** No persistent storage
- **Transmission:** Only broadcast on local network

### 4.5 Trial and Purchase Status
- **What:** Whether the free trial was started and when, whether the one-time unlock was purchased, and a cached copy of this status
- **Purpose:** Decide whether playback is unlocked
- **Storage Location:** Locally on your device (UserDefaults); the purchase itself is recorded by Apple in your Apple Account
- **Transmission:** None by JellyLens (see Section 5b)

### 4.6 Diagnostics
- **What:** Technical logs, playback reports and session summaries written by the app, and the performance and crash diagnostics that visionOS provides to the app on the device (MetricKit)
- **Purpose:** Finding and fixing playback and stability problems
- **Storage Location:** Locally on your device; log files are size-limited and overwritten continuously
- **Transmission:** None automatically. Under Settings → About → Share diagnostics you can build a diagnostics file and send it with the system share sheet to a recipient you choose (for example by e-mail to the developer). Server host names are replaced by placeholders, and media titles and server or local network addresses are left out unless you switch them on; the screen lists everything the file contains before you share it. The file is deleted from your device the next time the app starts.
- **If you send it to the developer:** the developer uses it only to handle your report. Legal basis: Art. 6(1)(b) GDPR (support for the app you use) and Art. 6(1)(f) GDPR (legitimate interest in fixing defects). It is deleted when your request has been handled.
- **If you contact the developer by e-mail:** the developer processes your e-mail address, the content of your message and any attachments to answer you (Art. 6(1)(b) GDPR, and Art. 6(1)(f) GDPR for general enquiries) and deletes them when your request has been handled, unless statutory retention obligations apply.
- **Apple crash reports:** if you have allowed visionOS to share analytics with app developers (Settings → Privacy & Security → Analytics & Improvements), Apple provides the developer with crash reports and usage statistics that do not identify you, under Apple's privacy policy. You can switch this off at any time in the system settings.

---

## 5. To Whom is Data Transmitted?

**JellyLens transmits your account and playback data exclusively to your own Jellyfin server.**

There is **no transmission** to:
- The developer (Thies Schneider, Beyond Digital), except a diagnostics file or e-mail that you choose to send yourself (Section 4.6)
- Apple (except standard visionOS system functions and App Store purchases, see Section 5b)
- Third parties, with the sole exception of the public metadata services listed in Section 5a (only with your consent)
- Tracking services
- Analytics services
- Advertising networks

**You have full control:** All data transmitted by JellyLens to your server is subject to your own server configuration and privacy policy.

---

## 5a. Third-Party Metadata Services (Wikipedia and TVmaze) – only with your consent

The app can contact two public third-party services **directly from your device** to display biographies and supplementary show and episode information. Both are **off by default (opt-in)**: the app asks you first and sends nothing before you agree. The developer receives none of this data and has no access to it.

### Wikipedia (Wikimedia Foundation)
- **Service:** `<language>.wikipedia.org` (REST API), operated by the Wikimedia Foundation, Inc., USA
- **Consent:** The first time you open a person page for which your Jellyfin server has no biography, the app shows a dialog ("Load biography from Wikipedia?") that explains which data is sent to whom and points out the risk of the transfer to the USA. A request is sent only after "Allow"; with "Don't load" the page stays without a biography and nothing is sent. Your choice is stored on your device.
- **When:** Only after your consent, and only when you open a person page for which your Jellyfin server has no biography
- **Data sent:** Your **IP address**, the **person's name** (as the article title), the language code of your device (which selects the Wikipedia language edition), and a User-Agent header containing the **app name and version** (`JellyLens/<version>`) and a link to this project's public legal page, as the Wikimedia API usage policy requires
- **Purpose:** Showing a short biography of the person
- **Transfer to the USA:** The Wikimedia Foundation is based in the USA, a country outside the EU. We found no entry for the Wikimedia Foundation in the EU-U.S. Data Privacy Framework list (dataprivacyframework.gov), and its privacy policy names no such basis. The transfer is therefore based on your **explicit consent under Art. 49(1)(a) GDPR**, given after the dialog informed you that data protection in the USA may be weaker than in the EU (for example, access by US authorities and limited legal remedies).
- **Privacy policy:** https://foundation.wikimedia.org/wiki/Special:MyLanguage/Policy:Privacy_policy

### TVmaze
- **Service:** `api.tvmaze.com`, operated by TVmaze (Netherlands)
- **Consent:** After the first sign-in to a server, the app asks once whether it may use TVmaze; the switch starts **off**. If you set up the app before this version, you get the same question once at the next start; until you answer, TVmaze stays off.
- **When:** Only after your consent, and only when you open a series, season or episode page. There are **no automatic background lookups**, for example none for the rows of the Home screen or the library (Continue Watching included).
- **Data sent:** Your **IP address**, an **external ID (IMDb or TVDB)** or the **show name** of the item, and the system default HTTP User-Agent (the app sets no User-Agent of its own; the default header added by the system networking stack contains the app's bundle name and build number and the system's network-library and operating-system versions)
- **Purpose:** Completing episode and show metadata (upcoming episodes, air dates, episode titles, episode images) that your Jellyfin server does not provide. TVmaze episode images are loaded on that page directly from TVmaze's image servers (which receive your IP address).
- **Privacy policy:** https://www.tvmaze.com/privacy

**For both services:** The legal basis is your consent (Art. 6(1)(a) GDPR). You can withdraw it at any time with effect for the future, or give it, in **Settings → Legal → Privacy** (switches "Wikipedia biographies" and "TVmaze episode data"); withdrawing stops the lookups at once and discards that service's cached answers. The lookups do not include your Jellyfin server address, your credentials, or any identifier of your account or device. The app uses dedicated connections for these services **without cookies**, without credential storage and without a disk cache: no cookies or identifiers from these services are stored or sent back, and their answers are kept only in the app's memory. These services process your IP address under their own privacy policies. **Settings → Legal → Delete All Data** also removes all of the app's cookies and resets both choices; the app then asks again before anything is sent.

---

## 5b. Purchases through the App Store

JellyLens is free to download. The free 7-day trial and the one-time unlock are in-app purchases that are processed by **Apple** through the App Store. Apple handles the sale and processes your payment and Apple Account data under its own privacy policy (https://www.apple.com/legal/privacy/).

- JellyLens checks the trial and purchase status **on your device** using Apple's StoreKit framework and does not send it to the developer or to any other server.
- The developer receives **no payment details and no personal data** from these purchases, only the anonymous, aggregated sales reports that Apple provides to all developers.
- The legal basis is Art. 6(1)(b) GDPR (performance of the purchase contract).

---

## 6. Storage Duration

- **Server connection data:** Until manual logout or app deletion
- **Playback data:** Until manual deletion or app deletion
- **User preferences:** Until manual reset or app deletion
- **Diagnostics on the device:** Log files are overwritten continuously; a diagnostics file you build is deleted at the next app start
- **Cached metadata and images:** Until the cache is cleared by the system, Delete All Data, or app deletion; answers from Wikipedia and TVmaze only in memory, until the app quits or you turn that service off
- **Your choices for Wikipedia and TVmaze:** Until you change them in Settings, Delete All Data, or app deletion
- **Trial and purchase status (on the device):** Until app deletion; the purchase stays in your Apple Account and can be restored
- **Diagnostics or e-mails you sent to the developer:** Deleted when your request has been handled, unless statutory retention obligations apply

**Data deletion:** When you uninstall the app, visionOS deletes the app's files, settings, database and cache. Entries in the visionOS Keychain can remain on the device after uninstalling (system behaviour); if you reinstall, the app removes leftover sign-in credentials at its first start. To remove your credentials immediately, use Settings → Legal → Delete All Data before uninstalling. A random device identifier the app generated for your Jellyfin server can remain in the Keychain; it contains no personal data beyond identifying this installation to your own server.

---

## 7. Your Rights (Data Subject Rights under GDPR)

You have the following rights regarding your personal data:

### 7.1 Right of Access (Art. 15 GDPR)
You have the right to obtain information about the data processed by the app.

**Implementation:** All data the app processes is listed in Section 4. It is held only on your device and on your own Jellyfin server — the developer holds no copy, except a diagnostics file or e-mail that you chose to send (Section 4.6); you can request information about it at vision@jellylens.com. Data on your server is fully accessible to you through your server's own interface.

### 7.2 Right to Rectification (Art. 16 GDPR)
You have the right to have incorrect data corrected.

**Implementation:** Edit your settings directly in the app or on your Jellyfin server.

### 7.3 Right to Erasure (Art. 17 GDPR)
You have the right to request deletion of your data.

**Implementation:**
- Local data: Settings → Legal → Delete All Data (signs you out and erases all local app data)
- Server data: manage or delete it directly on your own Jellyfin server

### 7.4 Right to Data Portability (Art. 20 GDPR)
You have the right to receive your data in a structured, machine-readable format.

**Implementation:** The app keeps no central copy of your data. Your media and playback data reside on your own Jellyfin server, from which you can export them using your server's own tools. Local app data can be erased via Settings → Legal → Delete All Data.

### 7.5 Right to Object (Art. 21 GDPR)
**You have the right to object at any time, on grounds relating to your particular situation, to processing based on Art. 6(1)(f) GDPR** (Section 3): the handling of diagnostics or e-mails you sent to the developer (Section 4.6). Send your objection to vision@jellylens.com. The developer then stops processing your data concerned unless there are compelling legitimate grounds that override your interests or the processing serves the establishment, exercise or defence of legal claims. You can also ask at any time for a sent diagnostics file to be deleted. The lookups at Wikipedia and TVmaze are based on your consent; the right of withdrawal in Section 7.6 applies to them.

Processing based on contract fulfillment (Art. 6(1)(b) GDPR) is not subject to objection; you can stop using the app at any time and delete your data.

### 7.6 Withdrawal of Consent (Art. 7(3) GDPR)
You can withdraw your consent to the lookups at Wikipedia and TVmaze (Section 5a) at any time with effect for the future by turning off the respective switch in **Settings → Legal → Privacy**. The withdrawal takes effect immediately; it does not affect the lawfulness of the lookups made before it.

---

## 8. Right to Lodge a Complaint

You have the right to lodge a complaint with a data protection supervisory authority if you believe that the processing of your data violates GDPR.

**Competent Authority in Germany:**

Bavarian State Office for Data Protection Supervision (BayLDA)
Promenade 18
91522 Ansbach
Germany

**Website:** https://www.lda.bayern.de
**Email:** poststelle@lda.bayern.de
**Phone:** +49 (0) 981 180093-0

---

## 9. Data Security

JellyLens employs technical and organizational measures to protect your data:

- **Encryption:** Server credentials are stored encrypted in the visionOS Keychain; the widget copy described in Section 4.1 is protected by the system's data protection
- **Local Storage:** All app data is stored locally on your device (no cloud storage by the developer); the only data the developer can receive is what you choose to send (Section 4.6)
- **HTTPS:** All connections to your Jellyfin server use encrypted HTTPS connections (if your server supports it)
- **No Tracking:** JellyLens contains no analytics, tracking, or advertising SDKs

---

## 10. Third-Party Libraries

JellyLens uses the following open-source libraries:

### 10.1 FFmpeg (LGPL v2.1+)
- **Purpose:** Audio/video decoding for container formats (MKV, WebM, TS)
- **Data Processing:** Performed locally on your device, no data transmission to third parties
- **License:** GNU Lesser General Public License v2.1+
- **Source:** https://github.com/jellylens/ffmpeg

### 10.2 JellyfinAPI SDK (Swift)
- **Purpose:** Communication with Jellyfin server API
- **Data Processing:** Transmission to your own Jellyfin server
- **License:** MPL-2.0 (Mozilla Public License 2.0) — every source file carries an MPL-2.0 header; used unmodified as a Swift Package dependency
- **Source:** https://github.com/jellyfin/jellyfin-sdk-swift

**Important:** These libraries process data exclusively locally on your device or transmit it to your own Jellyfin server. They do not send data to third parties. The only third-party network requests made by the app itself are described in Section 5a; App Store purchases are handled by Apple's StoreKit framework (Section 5b).

---

## 11. Children

JellyLens is not specifically directed at children under 16 years of age. The app does not knowingly collect data from children. Parents should supervise children's use of the app and ensure that only age-appropriate content is available on the Jellyfin server.

---

## 12. Changes to this Privacy Policy

This privacy policy may be updated as needed (e.g., for new app features or legal changes). The current version can be found at:

**URL:** https://github.com/jellylens/legal/blob/main/PRIVACY_POLICY_EN.md

**Notice:** Significant changes will be communicated through an app update.

---

## 13. Contact

For questions about data protection or to exercise your rights, contact us at:

**Email:** vision@jellylens.com
**Response Time:** Within 14 days

---

**Last Updated:** 2026-12-10
**Version:** 1.6
**Data Controller:** Thies Schneider, Beyond Digital, Germany (full postal address in the in-app Impressum, § 5 DDG)
