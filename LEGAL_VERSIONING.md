# Rechtstexte versionieren

Aktuelle Fassung: `privacy/index.html`, `terms/index.html` (stabile URL, in der App verlinkt).
Archiv: `privacy/vN/index.html`, `terms/vN/index.html` (`noindex`).
Aktuelle Pflicht-Version für die App: `legal-version.json` (wird von der GitHub Action gepflegt, nicht von Hand ändern).

## Inhaltliche Änderung (neue Version, Zustimmung erforderlich)

1. Aktuelle Seite nach `…/vN/` kopieren (N = bisherige Version), dort Banner „Archivierte Fassung“ und `noindex` setzen, `../` Links zu `../../` anpassen (siehe `privacy/v1/` als Vorlage).
2. Aktuelle Seite bearbeiten: Version und „Stand“ erhöhen, neuen Eintrag im „Versionsverlauf“ ergänzen, alte Einträge auf ihr Archiv verlinken.
3. Committen und pushen. GitHub Pages deployt automatisch. Warten, bis die neue Seite online ist.
4. Tag setzen und pushen, z. B. `git tag privacy-v2` und `git push origin privacy-v2` (bzw. `terms-v2`).
   Die Action `.github/workflows/legal-version.yml` setzt `legal-version.json` auf die höchste Tag-Nummer. Die App liest die Datei und fordert beim nächsten Start alle Nutzer zur erneuten Zustimmung auf. Ein App-Release ist nicht nötig.

## Kleine Korrektur (Tippfehler, Kontaktdaten)

Nur die aktuelle Seite ändern, committen, pushen. **Keinen Tag setzen**, dann ändert sich für die App nichts.

## Hinweise

- Die App-Konstante `kCurrentTermsVersion` (`lib/data/legal/consent_service.dart`) ist nur Fallback und Untergrenze, falls `legal-version.json` nicht erreichbar ist.
- Tag-Nummern müssen gerade hochgezählt werden. Es gilt die höchste Zahl über alle `privacy-v*` und `terms-v*` Tags.
