# Rechtstexte versionieren

Aktuelle Fassung: `privacy/index.html`, `terms/index.html` (stabile URL, in der App verlinkt).
Archiv: `privacy/vN/index.html`, `terms/vN/index.html` (`noindex`).

## Inhaltliche Änderung (neue Version)

1. Aktuelle Seite nach `…/vN/` kopieren (N = bisherige Version), dort Banner „Archivierte Fassung“ und `noindex` setzen, `../` Links zu `../../` anpassen (siehe `privacy/v1/` als Vorlage).
2. Aktuelle Seite bearbeiten: Version und „Stand“ erhöhen, neuen Eintrag im „Versionsverlauf“ ergänzen, alte Einträge auf ihr Archiv verlinken.
3. Committen, Tag setzen (`git tag privacy-v2` / `terms-v2`) und pushen. GitHub Pages deployt automatisch.
4. **Danach** in der App `kCurrentTermsVersion` (`lib/data/legal/consent_service.dart`) erhöhen und releasen. Die neue Seite muss vorher online sein.

## Kleine Korrektur (Tippfehler, Kontaktdaten)

Nur die aktuelle Seite ändern. Version und App-Konstante nicht erhöhen.
