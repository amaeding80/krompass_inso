# Projekt-Gedächtnis – Krompaß Insolvenzverwaltung
*Zuletzt aktualisiert: Mai 2026*

---

## 🚀 GO-LIVE CHECKLISTE – SOFORT AUSFÜHREN wenn Alexander sagt "die geht live" / "Krompaß geht online" / "live schalten"

**Schritt 1 – Domain erfragen** (falls noch nicht bekannt):
> "Wie lautet die finale Domain? (z.B. www.krompass-inso.com)"

**Schritt 2 – Diese Dinge einbauen (alle in index.html + kanzlei.html):**

1. **Canonical-Tag** – `<link rel="canonical" href="https://DOMAIN/index.html">`
2. **Open Graph Tags** – damit WhatsApp/LinkedIn/Facebook eine schöne Vorschau zeigen:
   ```html
   <meta property="og:type" content="website">
   <meta property="og:title" content="Krompaß Insolvenzverwaltung – Unabhängig. Zügig. Transparent.">
   <meta property="og:description" content="Erfahrene Insolvenzverwalter in München...">
   <meta property="og:url" content="https://DOMAIN/">
   <meta property="og:locale" content="de_DE">
   ```
3. **JSON-LD Structured Data** – damit Google die Kanzlei als lokales Unternehmen erkennt:
   ```json
   { "@context": "https://schema.org", "@type": "LegalService",
     "name": "Krompaß Insolvenzverwaltung",
     "address": { "streetAddress": "Kreittmayrstraße 13 a", "postalCode": "80335", "addressLocality": "München" },
     "telephone": "+49891892794400", "email": "kanzlei@krompass-inso.com",
     "url": "https://DOMAIN/" }
   ```
4. **robots.txt** – neue Datei anlegen:
   ```
   User-agent: *
   Allow: /
   Sitemap: https://DOMAIN/sitemap.xml
   ```
5. **sitemap.xml** – neue Datei anlegen mit index.html + kanzlei.html (impressum + datenschutz weglassen wegen noindex)
6. **Google Search Console** – Alexander erklären wie er die Domain dort einträgt und verifiziert

---

## Aktive Projekte

### Krompaß Insolvenzverwaltung – Website
- **Status**: Nahezu fertig – Responsive komplett, finale Abnahme steht aus
- **Zuletzt gemacht**: Favicon (K + Kompassrose), alle Links ohne href (status bar clean), "Formulare"-Button aus Impressum/Datenschutz-Nav entfernt, onclick-Navigation auf allen 4 Seiten
- **Offene Aufgaben**: Go-Live → SEO-Paket einbauen (siehe Checkliste oben)
- **Wichtige Dateien**:
  - `/Volumes/Ext_aM_1TB/_Akquise/Interessenten/Webseite_Krompass/index.html` – Startseite
  - `/Volumes/Ext_aM_1TB/_Akquise/Interessenten/Webseite_Krompass/kanzlei.html` – Kanzlei-Seite
  - `/Volumes/Ext_aM_1TB/_Akquise/Interessenten/Webseite_Krompass/impressum.html` – Impressum
  - `/Volumes/Ext_aM_1TB/_Akquise/Interessenten/Webseite_Krompass/datenschutz.html` – Datenschutz
  - `*.backup.html` – Backup-Kopien aller 4 Dateien (immer anlegen!)

---

## Design-System (aktuell – Warm Earth Tones)

| Variable | Wert | Verwendung |
|----------|------|------------|
| `--bg` | `#F5F0E6` | Seitenhintergrund (Warm Ivory) |
| `--bg-warm` | `#EDE7D9` | Abschnittshintergrund |
| `--navy` | `#3D2D1C` | Espresso-Braun (Headings, Footer) |
| `--navy-mid` | `#5A4638` | Mittleres Braun |
| `--gold` | `#C9A84C` | Goldakzent |
| `--gold-dark` | `#A8872E` | Dunkleres Gold (Hover) |
| Nav-Hintergrund | `#DCBE94` | Helles Camel |
| Schriften | Playfair Display (Headings) + Inter (Body) |
| Breakpoints | 1024px / 800px / 640px / 600px / 480px / 360px |

**Hero index.html**: Heller Hintergrund (`--bg`), Kompass in Braun (stroke-only, `fill="none"`), Wasserzeichen "Insolvenz ist kein Scheitern." (opacity 0.18, unten)

**kanzlei.html page-hero**: Dunkler Hintergrund (`linear-gradient(148deg, #281C0E 0%, #3D2D1C 44%, #352518 100%)`)

---

## Kontaktdaten

| Was | Wert |
|-----|------|
| Kanzlei | Krompaß Insolvenzverwaltung, RA Andreas Krompaß |
| Adresse | Kreittmayrstraße 13 a, 80335 München |
| Telefon | +49 89 189 279 440 |
| E-Mail | kanzlei@krompass-inso.com |

---

## Letzte Aktionen
*(Neueste zuerst)*

- Mai 2026 – Responsive-Pass abgeschlossen: impressum.html + datenschutz.html (overflow-x hidden, 800/600/480/360px Breakpoints)
- Mai 2026 – Responsive-Pass index.html + kanzlei.html (1024/800/640/600/480/360px)
- Mai 2026 – GIS-Portal Button: Gold outlined (nicht gefüllt), alle Buttons via `border: 2px solid transparent` Basis vereinheitlicht
- Mai 2026 – Hero-Wasserzeichen "Insolvenz ist kein Scheitern." als subtiler Hintergrundtext
- Mai 2026 – Komplettes Farbpivot: Forest Green `#1E3028` → Espresso `#3D2D1C`, Hintergrund → Warm Ivory `#F5F0E6`
- Mai 2026 – Hero: Light beige Hintergrund, Kompass SVG braun (stroke-only), Nav camel `#DCBE94`
- Mai 2026 – Backup-Dateien angelegt: `*.backup.html` für alle 4 Seiten
- Mai 2026 – impressum.html + datenschutz.html erstellt (§5 TMG, DSGVO, BayLDA)

---

## Wichtige Regeln & Entscheidungen

- **IMMER Backup anlegen** wenn ein Projekt startet: `cp file.html file.backup.html`
- Hero-Headline: "Eine Insolvenz hat zwei Seiten. / Wir kennen beide."
- Kompassrose = Markenzeichen (Krompaß ≈ Kompass), Stroke-only auf hellem Hintergrund
- Farbwahl: Warm Earth Tones – beruhigend für emotionell belastendes Thema (Insolvenz)
- Direktkontakt-Link im Nav: plain link (kein Button)
- Keine Tracking-Cookies, nur localStorage für Cookie-Banner

---

## Notizen

- Bash-Pfad für Krompass-Ordner: `/sessions/gifted-dazzling-lovelace/mnt/Interessenten/Webseite_Krompass/`
- Cookie-System: nur localStorage `cookie-consent`, kein Analytics
- kanzlei.html `.btn--outline` ist weiß (da dunkler page-hero – intentional)
- Datenschutz enthält Opt-Out Button zum Zurücksetzen der Cookie-Einwilligung
