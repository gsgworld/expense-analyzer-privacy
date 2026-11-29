---
title: Expense Analyzer — Privacy Policy
---

# Expense Analyzer — Privacy Policy

**Effective date:** 26 November 2026
**App:** Expense Analyzer for Android (`com.expenseanalyzer.app`)
**Developer and data controller:** Gurpreet Singh
**Contact:** gsgappstudio@gmail.com

*Deutsche Fassung weiter unten.*

---

## In short

Expense Analyzer reads your receipts on your phone and keeps your expenses on
your phone. The app has no account, no server and no advertising. **The app
never sends your receipts, photos or expenses to the developer or to anyone
else.**

The app uses Google ML Kit to recognise text. ML Kit sends Google technical
diagnostics, described in section 3. The developer does not receive that data.

## 1. What the app processes, and where

| Data | Where it is processed | Where it is stored |
|---|---|---|
| Receipt photos you take or pick from your gallery | On your phone | Not kept after the receipt is read |
| Receipt PDFs and images you import | On your phone | Not kept after the receipt is read |
| Expense spreadsheets you import (.xlsx, .csv) | On your phone | As expenses, on your phone |
| Recognised text and the expenses you save (shop, items, amounts, date, category, payment method) | On your phone | On your phone, in the app's private storage |
| Settings (currency, language, theme) | On your phone | On your phone |

Shop names, product names and amounts are stored **encrypted** (AES-256-GCM).
The key is kept in your phone's secure hardware storage (Android Keystore).
Dates, categories and internal record numbers are stored unencrypted so the
app can sort and filter them.

The developer has **no access** to any of this data and cannot see, restore or
delete it.

## 2. Permissions

| Permission | Why |
|---|---|
| Camera | To photograph a receipt, only when you tap the scan button |
| Biometrics / fingerprint | To unlock the app with your fingerprint, face or device PIN |
| Internet, network state | Added by Google ML Kit for its diagnostics (section 3). The app's own code makes no network request |

Photos from your gallery and imported files are opened through Android's own
picker, which gives the app access only to the file you choose.

## 3. Google ML Kit

The app uses **Google ML Kit text recognition** to read receipts. The text
recognition model is bundled in the app and runs on your phone.

According to Google's ML Kit data disclosure
(<https://developers.google.com/ml-kit/android-data-disclosure>), ML Kit sends
Google, over an encrypted HTTPS connection:

- device information (manufacturer, model, operating system version)
- app information (package name, app version)
- per-installation identifiers, which Google states are not intended to
  identify a user or physical device
- performance metrics, API configuration (such as image format and
  resolution), input and output sizes
- event types and error codes

Google uses this for diagnostics and usage analytics and states that it does
not transfer this data to third parties. Google's published list does not
include images or recognised text. This data is held by Google, not by the
developer, under Google's privacy policy: <https://policies.google.com/privacy>.

## 4. Backups

You can create a backup file of your expenses. The backup is **encrypted with
a passphrase you choose** and saved wherever you decide (for example your
phone's storage or a cloud drive of your choice). The passphrase is stored
nowhere; the developer cannot open or recover a backup.

Where you keep the backup file is your choice, and that service's own privacy
terms apply to it. The app itself is excluded from Android's automatic cloud
backup.

## 5. Sharing

The app shares nothing on its own. If you use your phone's share function to
send a file, it goes only to the app you choose.

## 6. What the app does not do

- No account and no sign-in
- No advertising and no advertising identifiers
- No analytics or crash reporting of its own
- No sale of data
- No location access

## 7. Deleting your data

- Delete single expenses in the app, or delete all data in
  **Backup & restore → Delete all data**.
- Uninstalling the app deletes all of its data from your phone.
- Backup files you created are not deleted automatically; delete them where
  you stored them.
- Data sent to Google by ML Kit is held by Google. The developer holds none of
  it and cannot access or delete it.

## 8. Children

The app is not directed at children under 13 and collects no data about
anyone.

## 9. Your rights

Under the GDPR (EU), the DPDP Act 2023 (India) and the CCPA (California) you
have rights of access, correction and deletion. Because the developer holds no
personal data about you, these are exercised directly in the app (section 7).
For data held by Google, contact Google.

You may lodge a complaint with a data-protection supervisory authority. In
Hamburg, Germany: Der Hamburgische Beauftragte für Datenschutz und
Informationsfreiheit, <https://datenschutz-hamburg.de>.

## 10. Changes

If this policy changes, the new version is published at this address with a
new effective date.

## 11. Contact

Gurpreet Singh — gsgappstudio@gmail.com

---
---

# Expense Analyzer — Datenschutzerklärung

**Gültig ab:** 26. November 2026
**App:** Expense Analyzer für Android (`com.expenseanalyzer.app`)
**Entwickler und Verantwortlicher:** Gurpreet Singh
**Kontakt:** gsgappstudio@gmail.com

## Kurz gesagt

Expense Analyzer liest Ihre Kassenbons auf Ihrem Telefon und speichert Ihre
Ausgaben auf Ihrem Telefon. Die App hat kein Konto, keinen Server und keine
Werbung. **Die App sendet Ihre Kassenbons, Fotos und Ausgaben niemals an den
Entwickler oder an Dritte.**

Zur Texterkennung nutzt die App Google ML Kit. ML Kit sendet Google technische
Diagnosedaten (Abschnitt 3). Der Entwickler erhält diese Daten nicht.

## 1. Was die App verarbeitet und wo

| Daten | Verarbeitung | Speicherung |
|---|---|---|
| Fotos von Kassenbons (Kamera oder Galerie) | Auf Ihrem Telefon | Nach dem Lesen nicht gespeichert |
| Importierte Kassenbons als PDF oder Bild | Auf Ihrem Telefon | Nach dem Lesen nicht gespeichert |
| Importierte Tabellen (.xlsx, .csv) | Auf Ihrem Telefon | Als Ausgaben, auf Ihrem Telefon |
| Erkannter Text und gespeicherte Ausgaben (Geschäft, Artikel, Beträge, Datum, Kategorie, Zahlungsart) | Auf Ihrem Telefon | Auf Ihrem Telefon, im privaten Speicher der App |
| Einstellungen (Währung, Sprache, Design) | Auf Ihrem Telefon | Auf Ihrem Telefon |

Geschäftsnamen, Artikelnamen und Beträge werden **verschlüsselt** gespeichert
(AES-256-GCM). Der Schlüssel liegt im sicheren Hardwarespeicher Ihres Telefons
(Android Keystore). Datum, Kategorie und interne Datensatznummern sind
unverschlüsselt, damit die App danach sortieren und filtern kann.

Der Entwickler hat **keinen Zugriff** auf diese Daten und kann sie weder
einsehen noch wiederherstellen noch löschen.

## 2. Berechtigungen

| Berechtigung | Zweck |
|---|---|
| Kamera | Kassenbon fotografieren, nur wenn Sie auf Scannen tippen |
| Biometrie / Fingerabdruck | Entsperren per Fingerabdruck, Gesicht oder Geräte-PIN |
| Internet, Netzwerkstatus | Von Google ML Kit für dessen Diagnosedaten hinzugefügt (Abschnitt 3). Der eigene Code der App stellt keine Netzwerkanfrage |

Fotos aus der Galerie und importierte Dateien werden über die Auswahl von
Android geöffnet; die App erhält nur Zugriff auf die gewählte Datei.

## 3. Google ML Kit

Die App nutzt die **Texterkennung von Google ML Kit**. Das Erkennungsmodell ist
in der App enthalten und läuft auf Ihrem Telefon.

Laut Googles Datenangabe zu ML Kit
(<https://developers.google.com/ml-kit/android-data-disclosure>) sendet ML Kit
über eine verschlüsselte HTTPS-Verbindung an Google: Geräteinformationen
(Hersteller, Modell, Betriebssystemversion), App-Informationen (Paketname,
Version), installationsbezogene Kennungen (laut Google nicht zur
Identifizierung von Personen oder Geräten bestimmt), Leistungsmesswerte,
API-Konfiguration (z. B. Bildformat und Auflösung), Ein- und Ausgabegrößen,
Ereignistypen und Fehlercodes.

Google nutzt diese Daten für Diagnose und Nutzungsanalyse und gibt sie laut
eigener Angabe nicht an Dritte weiter. Googles veröffentlichte Liste enthält
keine Bilder und keinen erkannten Text. Die Daten liegen bei Google, nicht beim
Entwickler; es gilt Googles Datenschutzerklärung:
<https://policies.google.com/privacy>.

## 4. Datensicherung

Sie können eine Sicherungsdatei Ihrer Ausgaben erstellen. Sie wird mit einer
**selbst gewählten Passphrase verschlüsselt** und dort gespeichert, wo Sie es
festlegen. Die Passphrase wird nirgends gespeichert; der Entwickler kann eine
Sicherung weder öffnen noch wiederherstellen. Für den gewählten Speicherort
gelten dessen eigene Datenschutzbedingungen. Die App selbst ist von der
automatischen Android-Cloud-Sicherung ausgenommen.

## 5. Teilen

Die App teilt nichts von sich aus. Wenn Sie über die Teilen-Funktion Ihres
Telefons eine Datei senden, geht sie nur an die von Ihnen gewählte App.

## 6. Was die App nicht tut

Kein Konto, keine Anmeldung, keine Werbung, keine Werbe-IDs, keine eigene
Analyse oder Absturzberichte, kein Verkauf von Daten, kein Standortzugriff.

## 7. Löschen Ihrer Daten

- Einzelne Ausgaben in der App löschen, oder alle Daten unter
  **Sicherung & Wiederherstellung → Alle Daten löschen**.
- Beim Deinstallieren werden alle Daten der App von Ihrem Telefon gelöscht.
- Selbst erstellte Sicherungsdateien löschen Sie dort, wo Sie sie gespeichert
  haben.
- Von ML Kit an Google gesendete Daten liegen bei Google; der Entwickler hat
  keinen Zugriff darauf und kann sie nicht löschen.

## 8. Kinder

Die App richtet sich nicht an Kinder unter 13 Jahren und erhebt über niemanden
Daten.

## 9. Ihre Rechte

Nach der DSGVO haben Sie Rechte auf Auskunft, Berichtigung und Löschung. Da
der Entwickler keine personenbezogenen Daten über Sie hat, üben Sie diese
direkt in der App aus (Abschnitt 7). Für Daten bei Google wenden Sie sich an
Google.

Sie können sich bei einer Datenschutz-Aufsichtsbehörde beschweren, in Hamburg:
Der Hamburgische Beauftragte für Datenschutz und Informationsfreiheit,
<https://datenschutz-hamburg.de>.

## 10. Änderungen

Bei Änderungen wird die neue Fassung unter dieser Adresse mit neuem
Gültigkeitsdatum veröffentlicht.

## 11. Kontakt

Gurpreet Singh — gsgappstudio@gmail.com
