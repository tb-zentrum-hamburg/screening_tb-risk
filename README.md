# TB-Screening nach § 36 IfSG – Entscheidungshilfen (allgemeine Fassung)

Interaktive Entscheidungshilfen für das risikoadaptierte TB-Screening neu zugewanderter Menschen nach S3-Leitlinie TB-Risk 2025 (AWMF 020-029), neutral gestaltet und ohne Standortbezug, anwendbar für alle Gesundheitsämter und ärztlichen Praxen. Statische Seiten ohne Server; anonyme, cookiefreie Seitenaufrufstatistik mit GoatCounter (`pilotpirx.goatcounter.com`, nur bei https-Aufruf), keine Erfassung von Eingaben.

**Privates Projekt, ohne Gewähr.** Bei Fragen, Fehlermeldungen und Änderungswünschen: christian.schwarzbach@hamburg-mitte.hamburg.de.

Eigenständiges Projekt, parallel zur Hamburger Fassung (Repository `tb-zentrum-hamburg/screening-hamburg`). Fachliche Änderungen betreffen häufig beide Fassungen und werden in beiden mit eigener Version nachgeführt.

| Datei | Inhalt | Version | Stand |
|---|---|---|---|
| `index.html` | Auswahlseite | 1.32 | 21.12.2026 |
| `ifsg36.html` | Untersuchung nach § 36 IfSG mit Wahl der Personengruppe (allgemein, Aufnahme-/Ankunftseinrichtung, UMA) | 1.46 | 20.12.2026 |
| `praxis.html` | Freiwilliges Screening ohne Indikation nach § 36 IfSG (Haus-, Betriebs- und weitere Ärzt(inn)en) | 1.36 | 20.12.2026 |

Fachliche Arbeitsversionen, keine automatisierte Diagnose, keine rechtsverbindliche Freigabe. Änderungsverlauf jeweils in der Seite.

## Länderdaten (Inzidenz, MDR/RR)

Die Seiten enthalten eine eingebettete Tabelle und den Knopf „Daten aktualisieren“. Er lädt `daten.json` von derselben Adresse und zeigt vor der Übernahme eine Änderungsliste (Hinweis, wenn sich die Einstufung Inzidenz > 100/100.000 oder MDR > 10 % ändert); die Übernahme gilt nur für die laufende Sitzung. `daten.json` pflegt die GitHub-Aktion `.github/workflows/daten.yml` (monatlich oder manuell) mit `tools/update_daten.py` aus den WHO-TB-Schätzungen (`e_inc_100k`, `e_rr_pct_new`). Fixwerte in `tools/pins.json` (derzeit keine) werden nie überschrieben; `tools/laender.json` ordnet Ländernamen ISO-Codes zu. `tools/patch_knopf.py` fügt den Knopf ein. Die eingebettete Tabelle wird nicht automatisch aktualisiert.

## Inzidenz in Deutschland

Zusätzlich zu den WHO-Werten ist die TB-Inzidenz nach Staatsangehörigkeit 2020–2024 (Domaszewska et al., J Infect 2026, doi:10.1016/j.jinf.2026.106914) eingebettet (Konstante `DE` in den Seiten, unabhängig von `daten.json`). Sie wirkt nur hochstufend und nur auf das Herkunftsland. Stand 16.12.2026: vorläufig, Artikel (Journal Pre-proof) und Dashboard sind noch nicht endgültig veröffentlicht.

## Ergebnis als PDF

Unter dem Ergebnis jeder Entscheidungshilfe (`ifsg36.html`, `praxis.html`) erzeugt der Knopf „Ergebnis als PDF speichern“ im Browser ein PDF in neutraler Gestaltung (Farben der Seite, kein Logo) (Skript `pdfmodul` am Ende der Seite, ohne externe Bibliothek, ohne Übertragung): Kopf mit Version, Angaben der Abfrage, Länderdaten-Hinweise, Ergebnis (rechtlicher Rahmen bzw. Rahmen der Empfehlung, Ablauf mit Zuständigkeiten, nächster Schritt, Zusatzhinweis) und Fußzeile mit Seitenzahl. Name, Vorname und Geburtsdatum sind im PDF ausfüllbare Felder (Acrobat, Vorschau, Browser-Viewer) und als Kästchen zum handschriftlichen Eintragen gedruckt; die Abfrage selbst erfasst keine personenbezogenen Daten. Der Knopf ist erst nach Eingabe des Alters aktiv. Bei unvollständiger Abfrage trägt das PDF einen Hinweis. Das Prozessschema ist nicht enthalten. Das Drucken der gesamten Seite (Knopf „Drucken / PDF“, Druckansicht mit Prozessschema) ist entfallen; gedruckt wird das Ergebnis-PDF. Der Baustein liest Angaben und Ergebnis aus der Seite (`#f`, `#out`) und ist in beiden Seiten und in der Hamburger Fassung (`screening-hamburg`) identisch; bei Änderungen am Aufbau des Ergebnisses (`.result`, `ul.steps`) das PDF mitprüfen. Einfügen in eine Seite: Knopf-Leiste `#pdfbar` unter `#out`, Skript `pdfmodul` vor `</html>`.

## Veröffentlichung

GitHub Pages: Branch `main`, Ordner `/` (Root). Lokal genügt das Öffnen von `index.html` im Browser.

## Impressum und Datenquellen

Jede Seite hat in der Fußzeile den Knopf „Impressum und Datenquellen“ (Verantwortlicher, Grundlage S3-Leitlinie TB-Risk AWMF 020-029, Herkunft der Inzidenz- und MDR/RR-Daten aus der WHO-Datenbank, Datenschutzhinweis). Bei neuem Schätzjahr der WHO den Text im Dialog (Abschnitt „Herkunft der Inzidenzdaten“) in allen drei Seiten anpassen.

## Versionspflege

Bei jeder Änderung die Versionsnummer anheben, den Änderungsverlauf in der Seite ergänzen und die Tabelle oben sowie die Versionsangaben in `index.html` anpassen.

## Handreichungen

Die Handreichungen zur präventiven Therapie (neutrale Fassung ohne Angaben zu einem bestimmten Gesundheitsamt) liegen als PDF in `handreichungen/` (Erwachsene und Kinder, Version 1.5, Stand 18.12.2026). Bei einer neuen Fassung die Datei unter gleichem Namen ersetzen und Version/Stand in `index.html` sowie in `hrBox` in `ifsg36.html` und `praxis.html` anpassen.

## Fragebogen und Auswertung (`bogen/`)

Patientenfragebogen für neu zugewanderte Personen in neutraler Gestaltung (kein Logo, kein Standortbezug; Deutsch, einfache Sprache, Ja/Nein/Ich weiß nicht). Die Fragen sind nummeriert (1.1 bis 4.4), damit sie nach der Übersetzung für die Auswertung identifizierbar bleiben. Teil 4 ist nur beim freiwilligen Screening ohne Indikation nach § 36 IfSG auszufüllen. Grundlage: S3-Leitlinie TB-Risk (AWMF 020-029) und die Entscheidungshilfen in diesem Repository.

| Datei | Inhalt | Version | Stand |
|---|---|---|---|
| `bogen/Fragebogen_Tuberkulose-Untersuchung_Deutsch_neutral.docx` / `.pdf` | Patientenfragebogen, neutrale Fassung | 1.4 | 21.12.2026 |
| `bogen/Auswertung_neutral_IfSG36_allgemein.docx`, `_UMA.docx`, `_Freiwilliges_Screening.docx` | Ärztliche Auswertung (Ablaufschema zum Ankreuzen, Fragenverweise 1.1 bis 4.4) nach `ifsg36.html` 1.46 und `praxis.html` 1.36, ohne Standortbezug | 1.0 | 21.12.2026 |
| `bogen/Auswertung_neutral_alle.pdf` | alle drei Auswertungsseiten mit Übersichtsseite zum Drucken | 1.0 | 21.12.2026 |

Der Arzt oder die Ärztin kann den Fragebogen mit der Person durchgehen und danach die Entscheidungshilfe (`ifsg36.html` bzw. `praxis.html`) ausfüllen. Für Übersetzungen die Nummerierung unverändert lassen.
