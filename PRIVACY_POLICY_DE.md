# Datenschutzerklärung (Privacy Policy)

**JellyLens - visionOS Media Player**

**Gültig ab:** 2026-12-10
**Version:** 1.6

---

## 1. Verantwortlicher

Verantwortlich für die Datenverarbeitung im Sinne der DSGVO ist:

**Thies Schneider, Beyond Digital**
Deutschland

**E-Mail:** vision@jellylens.com

Die vollständige ladungsfähige Anschrift (Impressum, § 5 DDG) finden Sie in der App unter Einstellungen → Rechtliches; in der EU steht sie außerdem in den Händlerangaben auf der App-Store-Produktseite.

---

## 2. Allgemeine Hinweise

JellyLens ist ein Client für selbst gehostete Jellyfin-Medienserver. Die App verarbeitet Daten ausschließlich zur Bereitstellung der vertraglich zugesagten Funktionen (Verbindung zu Ihrem Server, Wiedergabe von Medien, Speicherung von Wiedergabepositionen).

**Wichtig:** JellyLens sendet von sich aus keine Daten an den Entwickler und enthält keine Analyse-, Tracking- oder Werbefunktionen. Ihre Konto- und Wiedergabedaten werden ausschließlich zwischen der App und Ihrem eigenen Jellyfin-Server ausgetauscht. Ausnahmen sind die in Abschnitt 5a beschriebenen öffentlichen Metadaten-Abfragen (Wikipedia und TVmaze), die Ihr Gerät nur nach Ihrer ausdrücklichen Einwilligung direkt an diese Dienste sendet, die in Abschnitt 5b beschriebenen Käufe im App Store sowie Diagnosedaten, die den Entwickler nur erreichen, wenn Sie sie selbst teilen (Abschnitt 4.6).

---

## 3. Rechtsgrundlage der Verarbeitung

Die Verarbeitung erfolgt überwiegend auf Grundlage von **Art. 6 Abs. 1 lit. b DSGVO** (Vertragserfüllung): Sie ist erforderlich, um die App-Funktionen bereitzustellen, die Sie durch die Nutzung der App in Anspruch nehmen.

Die Bearbeitung einer Diagnosedatei oder E-Mail, die Sie selbst an den Entwickler senden (Abschnitt 4.6), beruht auf **Art. 6 Abs. 1 lit. f DSGVO** (berechtigte Interessen: Beantwortung Ihrer Anfrage und Fehlerbehebung). Dieser Verarbeitung können Sie jederzeit widersprechen (Abschnitt 7.5).

Die Abfragen bei Wikipedia und TVmaze (Abschnitt 5a) erfolgen ausschließlich auf Grundlage Ihrer **Einwilligung nach Art. 6 Abs. 1 lit. a DSGVO**. Ohne Ihre Einwilligung sendet die App nichts an diese Dienste. Sie können Ihre Einwilligung jederzeit mit Wirkung für die Zukunft widerrufen (Abschnitt 7.6).

---

## 4. Welche Daten werden verarbeitet?

### 4.1 Server-Verbindungsdaten
- **Was:** Server-URL, Benutzername, Authentifizierungs-Token
- **Zweck:** Verbindung zu Ihrem Jellyfin-Server herstellen
- **Speicherort:** Lokal auf Ihrem Gerät (Keychain, verschlüsselt). Damit die Widgets Ihre Inhalte laden können, liegt eine Kopie von Server-URL, Benutzer-ID und Zugriffstoken zusätzlich in einer Datei im gemeinsamen Container der App auf Ihrem Gerät, geschützt durch den Datenschutz des Systems (verschlüsselt gespeichert)
- **Übermittlung:** Nur an Ihren eigenen Jellyfin-Server

### 4.2 Wiedergabedaten
- **Was:** Wiedergabepositionen, Fortschritt, "Als gesehen"-Status
- **Zweck:** Synchronisation zwischen Geräten, Fortsetzen der Wiedergabe
- **Speicherort:** Lokal auf Ihrem Gerät (Datenbank auf dem Gerät) + auf Ihrem Jellyfin-Server
- **Übermittlung:** Nur an Ihren eigenen Jellyfin-Server

### 4.3 Benutzereinstellungen
- **Was:** Sprache, Untertiteleinstellungen, Audio-Track-Präferenzen
- **Zweck:** Personalisierung der App-Funktionen
- **Speicherort:** Lokal auf Ihrem Gerät (UserDefaults)
- **Übermittlung:** Keine

### 4.4 Netzwerkdaten
- **Was:** Lokale Netzwerkverbindungen (für Server-Discovery)
- **Zweck:** Automatische Erkennung von Jellyfin-Servern im lokalen Netzwerk
- **Speicherort:** Keine dauerhafte Speicherung
- **Übermittlung:** Nur Broadcast im lokalen Netzwerk

### 4.5 Test- und Kaufstatus
- **Was:** Ob und wann die kostenlose Testphase gestartet wurde, ob die einmalige Freischaltung gekauft wurde, sowie eine zwischengespeicherte Kopie dieses Status
- **Zweck:** Entscheiden, ob die Wiedergabe freigeschaltet ist
- **Speicherort:** Lokal auf Ihrem Gerät (UserDefaults); den Kauf selbst speichert Apple in Ihrem Apple Account
- **Übermittlung:** Keine durch JellyLens (siehe Abschnitt 5b)

### 4.6 Diagnosedaten
- **Was:** Technische Protokolle, Wiedergabeberichte und Sitzungszusammenfassungen der App sowie die Leistungs- und Absturzdiagnosen, die visionOS der App auf dem Gerät bereitstellt (MetricKit)
- **Zweck:** Wiedergabe- und Stabilitätsprobleme finden und beheben
- **Speicherort:** Lokal auf Ihrem Gerät; Protokolldateien sind in der Größe begrenzt und werden laufend überschrieben
- **Übermittlung:** Keine automatische. Unter Einstellungen → Über → Diagnose teilen können Sie eine Diagnosedatei erstellen und über das Teilen-Menü des Systems an einen Empfänger Ihrer Wahl senden (zum Beispiel per E-Mail an den Entwickler). Server-Hostnamen werden durch Platzhalter ersetzt; Medientitel sowie Server- und lokale Netzwerkadressen sind nur enthalten, wenn Sie sie einschalten. Der Bildschirm listet vor dem Teilen alles auf, was die Datei enthält. Die Datei wird beim nächsten App-Start von Ihrem Gerät gelöscht.
- **Wenn Sie sie an den Entwickler senden:** Der Entwickler verwendet sie nur zur Bearbeitung Ihrer Meldung. Rechtsgrundlage: Art. 6 Abs. 1 lit. b DSGVO (Support für die von Ihnen genutzte App) und Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse an der Fehlerbehebung). Sie wird gelöscht, sobald Ihre Anfrage erledigt ist.
- **Wenn Sie den Entwickler per E-Mail kontaktieren:** Der Entwickler verarbeitet Ihre E-Mail-Adresse, den Inhalt Ihrer Nachricht und etwaige Anhänge, um Ihnen zu antworten (Art. 6 Abs. 1 lit. b DSGVO, bei allgemeinen Anfragen Art. 6 Abs. 1 lit. f DSGVO), und löscht sie, sobald Ihre Anfrage erledigt ist, soweit keine gesetzlichen Aufbewahrungspflichten bestehen.
- **Absturzberichte über Apple:** Wenn Sie in visionOS erlaubt haben, Analysedaten mit App-Entwicklern zu teilen (Einstellungen → Datenschutz & Sicherheit → Analyse & Verbesserungen), stellt Apple dem Entwickler Absturzberichte und Nutzungsstatistiken bereit, die Sie nicht identifizieren, nach Apples Datenschutzrichtlinie. Sie können dies jederzeit in den Systemeinstellungen ausschalten.

---

## 5. An wen werden Daten übermittelt?

**JellyLens übermittelt Ihre Konto- und Wiedergabedaten ausschließlich an Ihren eigenen Jellyfin-Server.**

Es erfolgt **keine Übermittlung** an:
- Den Entwickler (Thies Schneider, Beyond Digital), außer einer Diagnosedatei oder E-Mail, die Sie selbst senden (Abschnitt 4.6)
- Apple (außer standardmäßigen visionOS-Systemfunktionen und Käufen im App Store, siehe Abschnitt 5b)
- Dritte Parteien, mit alleiniger Ausnahme der in Abschnitt 5a genannten öffentlichen Metadaten-Dienste (nur mit Ihrer Einwilligung)
- Tracking-Dienste
- Analyse-Dienste
- Werbenetzwerke

**Sie haben die volle Kontrolle:** Alle Daten, die von JellyLens an Ihren Server übermittelt werden, unterliegen Ihrer eigenen Server-Konfiguration und Datenschutzrichtlinie.

---

## 5a. Drittanbieter-Metadatendienste (Wikipedia und TVmaze) – nur mit Ihrer Einwilligung

Die App kann zwei öffentliche Drittanbieter-Dienste **direkt von Ihrem Gerät aus** kontaktieren, um Biografien sowie ergänzende Serien- und Episodeninformationen anzuzeigen. Beide sind **standardmäßig aus (Opt-in)**: Die App fragt Sie vorher und sendet nichts, bevor Sie zugestimmt haben. Der Entwickler erhält diese Daten nicht und hat keinen Zugriff darauf.

### Wikipedia (Wikimedia Foundation)
- **Dienst:** `<Sprache>.wikipedia.org` (REST-API), betrieben von der Wikimedia Foundation, Inc., USA
- **Einwilligung:** Wenn Sie zum ersten Mal eine Personenseite öffnen, für die Ihr Jellyfin-Server keine Biografie liefert, zeigt die App einen Dialog („Biografie von Wikipedia laden?“), der erklärt, welche Daten an wen gesendet werden, und auf das Risiko der Übermittlung in die USA hinweist. Erst mit „Erlauben“ wird eine Anfrage gesendet; mit „Nicht laden“ bleibt die Seite ohne Biografie und es wird nichts gesendet. Ihre Wahl wird auf Ihrem Gerät gespeichert.
- **Wann:** Nur nach Ihrer Einwilligung und nur, wenn Sie eine Personenseite öffnen, für die Ihr Jellyfin-Server keine Biografie liefert
- **Gesendete Daten:** Ihre **IP-Adresse**, der **Name der Person** (als Artikeltitel), der Sprachcode Ihres Geräts (bestimmt die Wikipedia-Sprachausgabe) sowie ein User-Agent-Header mit **App-Name und Version** (`JellyLens/<Version>`) und einem Link auf die öffentliche Rechtsseite dieses Projekts, den die Nutzungsrichtlinie der Wikimedia-API verlangt
- **Zweck:** Anzeige einer kurzen Biografie der Person
- **Übermittlung in die USA:** Die Wikimedia Foundation hat ihren Sitz in den USA, also außerhalb der EU. In der Liste des EU-US Data Privacy Framework (dataprivacyframework.gov) haben wir für die Wikimedia Foundation keinen Eintrag gefunden, und ihre Datenschutzerklärung nennt keine solche Grundlage. Die Übermittlung beruht deshalb auf Ihrer **ausdrücklichen Einwilligung nach Art. 49 Abs. 1 lit. a DSGVO**, nachdem der Dialog Sie darauf hingewiesen hat, dass der Datenschutz in den USA schwächer sein kann als in der EU (z. B. Zugriffsmöglichkeiten von US-Behörden und eingeschränkte Rechtsbehelfe).
- **Datenschutzerklärung:** https://foundation.wikimedia.org/wiki/Special:MyLanguage/Policy:Privacy_policy

### TVmaze
- **Dienst:** `api.tvmaze.com`, betrieben von TVmaze (Niederlande)
- **Einwilligung:** Nach der ersten Anmeldung an einem Server fragt die App einmalig, ob sie TVmaze verwenden darf; der Schalter steht dabei auf **aus**. Wer die App bereits vor dieser Version eingerichtet hat, erhält dieselbe Frage einmalig beim nächsten Start; bis zur Antwort bleibt TVmaze aus.
- **Wann:** Nur nach Ihrer Einwilligung und nur, wenn Sie eine Serien-, Staffel- oder Episodenseite öffnen. Es gibt **keine automatischen Abfragen im Hintergrund**, z. B. nicht für die Reihen der Startseite oder der Bibliothek („Weiterschauen“ eingeschlossen).
- **Gesendete Daten:** Ihre **IP-Adresse**, eine **externe ID (IMDb oder TVDB)** oder der **Serienname** des Titels sowie der System-Standard-HTTP-User-Agent (die App setzt keinen eigenen User-Agent; der vom System-Netzwerk-Stack hinzugefügte Standard-Header enthält den Bundle-Namen und die Build-Nummer der App sowie die Versionen der System-Netzwerkbibliothek und des Betriebssystems)
- **Zweck:** Ergänzung von Episoden- und Serien-Metadaten (kommende Folgen, Ausstrahlungsdaten, Episodentitel, Episodenbilder), die Ihr Jellyfin-Server nicht liefert. Episodenbilder von TVmaze werden auf dieser Seite direkt von den Bildservern von TVmaze geladen (dabei wird Ihre IP-Adresse übermittelt).
- **Datenschutzerklärung:** https://www.tvmaze.com/privacy

**Für beide Dienste gilt:** Rechtsgrundlage ist Ihre Einwilligung (Art. 6 Abs. 1 lit. a DSGVO). Sie können sie jederzeit mit Wirkung für die Zukunft unter **Einstellungen → Rechtliches → Datenschutz** widerrufen (Schalter „Wikipedia-Biografien“ bzw. „TVmaze-Episodendaten“) oder dort erteilen; ein Widerruf beendet die Abfragen sofort und verwirft die zwischengespeicherten Antworten dieses Dienstes. Die Abfragen enthalten weder die Adresse Ihres Jellyfin-Servers noch Ihre Zugangsdaten oder eine Kennung Ihres Kontos oder Geräts. Die App verwendet für diese Dienste eigene Verbindungen **ohne Cookies**, ohne Zugangsdaten-Speicher und ohne Festplatten-Cache: Es werden keine Cookies oder Kennungen dieser Dienste gespeichert oder zurückgesendet, und ihre Antworten liegen nur im Arbeitsspeicher der App. Diese Dienste verarbeiten Ihre IP-Adresse nach ihren eigenen Datenschutzerklärungen. **Einstellungen → Rechtliches → Alle Daten löschen** entfernt außerdem alle Cookies der App und setzt beide Entscheidungen zurück; die App fragt dann erneut, bevor etwas gesendet wird.

---

## 5b. Käufe über den App Store

JellyLens ist kostenlos erhältlich. Die kostenlose 7-tägige Testphase und die einmalige Freischaltung sind In-App-Käufe, die **Apple** über den App Store abwickelt. Apple wickelt dabei den Verkauf ab und verarbeitet Ihre Zahlungs- und Apple-Account-Daten nach seiner eigenen Datenschutzrichtlinie (https://www.apple.com/de/legal/privacy/).

- JellyLens prüft den Test- und Kaufstatus **auf Ihrem Gerät** mit Apples StoreKit-Framework und sendet ihn weder an den Entwickler noch an einen anderen Server.
- Der Entwickler erhält aus diesen Käufen **keine Zahlungsdaten und keine personenbezogenen Daten**, sondern nur die anonymen, zusammengefassten Verkaufsberichte, die Apple allen Entwicklern bereitstellt.
- Rechtsgrundlage ist Art. 6 Abs. 1 lit. b DSGVO (Erfüllung des Kaufvertrags).

---

## 6. Speicherdauer

- **Server-Verbindungsdaten:** Bis zur manuellen Abmeldung oder Löschen der App
- **Wiedergabedaten:** Bis zur manuellen Löschung oder Löschen der App
- **Benutzereinstellungen:** Bis zur manuellen Zurücksetzung oder Löschen der App
- **Diagnosedaten auf dem Gerät:** Protokolldateien werden laufend überschrieben; eine erstellte Diagnosedatei wird beim nächsten App-Start gelöscht
- **Zwischengespeicherte Metadaten und Bilder:** Bis das System den Cache leert, bis „Alle Daten löschen“ oder bis zum Löschen der App; Antworten von Wikipedia und TVmaze nur im Arbeitsspeicher, bis die App beendet wird oder Sie den jeweiligen Dienst ausschalten
- **Ihre Entscheidungen zu Wikipedia und TVmaze:** Bis Sie sie in den Einstellungen ändern, bis „Alle Daten löschen“ oder bis zum Löschen der App
- **Test- und Kaufstatus (auf dem Gerät):** Bis zum Löschen der App; der Kauf bleibt in Ihrem Apple Account und kann wiederhergestellt werden
- **An den Entwickler gesendete Diagnosedaten oder E-Mails:** Gelöscht, sobald Ihre Anfrage erledigt ist, soweit keine gesetzlichen Aufbewahrungspflichten bestehen

**Datenlöschung:** Wenn Sie die App deinstallieren, löscht visionOS die Dateien, Einstellungen, Datenbank und den Cache der App. Einträge in der visionOS-Keychain können nach der Deinstallation auf dem Gerät verbleiben (Systemverhalten); bei einer Neuinstallation entfernt die App verbliebene Anmeldedaten beim ersten Start. Um Ihre Anmeldedaten sofort zu entfernen, nutzen Sie vor der Deinstallation Einstellungen → Rechtliches → Alle Daten löschen. Eine zufällige Gerätekennung, die die App für Ihren Jellyfin-Server erzeugt hat, kann in der Keychain verbleiben; sie enthält keine personenbezogenen Daten außer der Kennzeichnung dieser Installation gegenüber Ihrem eigenen Server.

---

## 7. Ihre Rechte (Betroffenenrechte nach DSGVO)

Sie haben folgende Rechte bezüglich Ihrer personenbezogenen Daten:

### 7.1 Auskunftsrecht (Art. 15 DSGVO)
Sie haben das Recht, Auskunft über die von der App verarbeiteten Daten zu erhalten.

**Umsetzung:** Alle von der App verarbeiteten Daten sind in Abschnitt 4 aufgeführt. Sie liegen ausschließlich auf Ihrem Gerät und auf Ihrem eigenen Jellyfin-Server – der Entwickler hält keine Kopie, außer einer Diagnosedatei oder E-Mail, die Sie ihm selbst gesendet haben (Abschnitt 4.6); Auskunft darüber erhalten Sie unter vision@jellylens.com. Die Daten auf Ihrem Server sind über dessen eigene Oberfläche jederzeit für Sie einsehbar.

### 7.2 Recht auf Berichtigung (Art. 16 DSGVO)
Sie haben das Recht, unrichtige Daten berichtigen zu lassen.

**Umsetzung:** Bearbeiten Sie Ihre Einstellungen direkt in der App oder auf Ihrem Jellyfin-Server.

### 7.3 Recht auf Löschung (Art. 17 DSGVO)
Sie haben das Recht, die Löschung Ihrer Daten zu verlangen.

**Umsetzung:**
- Lokale Daten: Einstellungen → Rechtliches → Alle Daten löschen (meldet Sie ab und löscht alle lokalen App-Daten)
- Server-Daten: Verwalten oder löschen Sie diese direkt auf Ihrem eigenen Jellyfin-Server

### 7.4 Recht auf Datenübertragbarkeit (Art. 20 DSGVO)
Sie haben das Recht, Ihre Daten in einem strukturierten, maschinenlesbaren Format zu erhalten.

**Umsetzung:** Die App hält keine zentrale Kopie Ihrer Daten. Ihre Medien- und Wiedergabedaten liegen auf Ihrem eigenen Jellyfin-Server, aus dem Sie sie mit den Bordmitteln Ihres Servers exportieren können. Lokale App-Daten können über Einstellungen → Rechtliches → Alle Daten löschen entfernt werden.

### 7.5 Widerspruchsrecht (Art. 21 DSGVO)
**Sie haben das Recht, aus Gründen, die sich aus Ihrer besonderen Situation ergeben, jederzeit gegen die Verarbeitung auf Grundlage von Art. 6 Abs. 1 lit. f DSGVO Widerspruch einzulegen** (Abschnitt 3): die Bearbeitung von Diagnosedaten oder E-Mails, die Sie dem Entwickler gesendet haben (Abschnitt 4.6). Richten Sie Ihren Widerspruch an vision@jellylens.com. Der Entwickler verarbeitet die betroffenen Daten dann nicht mehr, es sei denn, es bestehen zwingende schutzwürdige Gründe, die Ihre Interessen überwiegen, oder die Verarbeitung dient der Geltendmachung, Ausübung oder Verteidigung von Rechtsansprüchen. Die Löschung einer gesendeten Diagnosedatei können Sie jederzeit verlangen. Die Abfragen bei Wikipedia und TVmaze beruhen auf Ihrer Einwilligung; dafür gilt das Widerrufsrecht in Abschnitt 7.6.

Gegen Verarbeitungen zur Vertragserfüllung (Art. 6 Abs. 1 lit. b DSGVO) besteht kein Widerspruchsrecht; Sie können die Nutzung der App jedoch jederzeit einstellen und Ihre Daten löschen.

### 7.6 Widerruf der Einwilligung (Art. 7 Abs. 3 DSGVO)
Ihre Einwilligung zu den Abfragen bei Wikipedia und TVmaze (Abschnitt 5a) können Sie jederzeit mit Wirkung für die Zukunft widerrufen, indem Sie den jeweiligen Schalter unter **Einstellungen → Rechtliches → Datenschutz** ausschalten. Der Widerruf wirkt sofort; die Rechtmäßigkeit der bis dahin erfolgten Abfragen bleibt unberührt.

---

## 8. Beschwerderecht

Sie haben das Recht, sich bei einer Datenschutz-Aufsichtsbehörde zu beschweren, wenn Sie der Ansicht sind, dass die Verarbeitung Ihrer Daten gegen die DSGVO verstößt.

**Zuständige Behörde in Deutschland:**

Bayerisches Landesamt für Datenschutzaufsicht (BayLDA)
Promenade 18
91522 Ansbach
Deutschland

**Website:** https://www.lda.bayern.de
**E-Mail:** poststelle@lda.bayern.de
**Telefon:** +49 (0) 981 180093-0

---

## 9. Datensicherheit

JellyLens setzt technische und organisatorische Maßnahmen ein, um Ihre Daten zu schützen:

- **Verschlüsselung:** Server-Zugangsdaten werden in der visionOS-Keychain verschlüsselt gespeichert; die in Abschnitt 4.1 beschriebene Widget-Kopie ist durch den Datenschutz des Systems geschützt
- **Lokale Speicherung:** Alle App-Daten werden lokal auf Ihrem Gerät gespeichert (keine Cloud-Speicherung durch den Entwickler); der Entwickler erhält nur, was Sie selbst senden (Abschnitt 4.6)
- **HTTPS:** Alle Verbindungen zu Ihrem Jellyfin-Server erfolgen über verschlüsselte HTTPS-Verbindungen (falls Ihr Server dies unterstützt)
- **Keine Tracking:** JellyLens enthält keine Analyse-, Tracking- oder Werbe-SDKs

---

## 10. Drittanbieter-Bibliotheken

JellyLens verwendet folgende Open-Source-Bibliotheken:

### 10.1 FFmpeg (LGPL v2.1+)
- **Zweck:** Audio-/Videodekodierung für Container-Formate (MKV, WebM, TS)
- **Datenverarbeitung:** Erfolgt lokal auf Ihrem Gerät, keine Datenübertragung an Dritte
- **Lizenz:** GNU Lesser General Public License v2.1+
- **Quelle:** https://github.com/jellylens/ffmpeg

### 10.2 JellyfinAPI SDK (Swift)
- **Zweck:** Kommunikation mit Jellyfin-Server API
- **Datenverarbeitung:** Übermittlung an Ihren eigenen Jellyfin-Server
- **Lizenz:** MPL-2.0 (Mozilla Public License 2.0) — jede Quelldatei trägt einen MPL-2.0-Header; unverändert als Swift-Package-Abhängigkeit verwendet
- **Quelle:** https://github.com/jellyfin/jellyfin-sdk-swift

**Wichtig:** Diese Bibliotheken verarbeiten Daten ausschließlich lokal auf Ihrem Gerät oder übermitteln sie an Ihren eigenen Jellyfin-Server. Sie senden keine Daten an Dritte. Die einzigen Drittanbieter-Netzwerkanfragen der App selbst sind in Abschnitt 5a beschrieben; Käufe im App Store wickelt Apples StoreKit-Framework ab (Abschnitt 5b).

---

## 11. Kinder

JellyLens richtet sich nicht speziell an Kinder unter 16 Jahren. Die App erhebt wissentlich keine Daten von Kindern. Eltern sollten die Nutzung der App durch Kinder überwachen und sicherstellen, dass nur altersgerechte Inhalte auf dem Jellyfin-Server verfügbar sind.

---

## 12. Änderungen dieser Datenschutzerklärung

Diese Datenschutzerklärung kann bei Bedarf aktualisiert werden (z. B. bei neuen App-Funktionen oder Rechtsänderungen). Die jeweils aktuelle Version finden Sie unter:

**URL:** https://github.com/jellylens/legal/blob/main/PRIVACY_POLICY_DE.md

**Hinweis:** Wesentliche Änderungen werden durch ein App-Update kommuniziert.

---

## 13. Kontakt

Bei Fragen zum Datenschutz oder zur Ausübung Ihrer Rechte kontaktieren Sie uns unter:

**E-Mail:** vision@jellylens.com
**Antwortzeit:** Innerhalb von 14 Tagen

---

**Letzte Aktualisierung:** 2026-12-10
**Version:** 1.6
**Verantwortlicher:** Thies Schneider, Beyond Digital, Deutschland (vollständige Anschrift im In-App-Impressum, § 5 DDG)
