# Open PAM PostgreSQL Adapter

**Sprache:** [English](README.md)

## Was ist Open PAM PostgreSQL Adapter?

Der Open PAM PostgreSQL Adapter soll eine unabhängig veröffentlichbare
Bibliothek zur Erteilung, zum Abgleich und zum Entzug zeitlich begrenzter
privilegierter Rechte in PostgreSQL werden. Open PAM genehmigt privilegierten
Zugang (`AccessGrant`) und bestimmt Sollzustand, Freigaben, Übernahme und
Verifikation; der Adapter soll den produktunabhängigen Zielvertrag für
Rechte-Ziele implementieren, ohne eigene Runtime, eigene Datenbank oder
Änderungen am Kern. Er verwaltet Rollenmitgliedschaften und Objektprivilegien
im freigegebenen Cluster-Bereich; Credential-Ausstellung, Sitzungsterminierung,
DDL und Rechte der Rolle `PUBLIC` sind nicht Gegenstand.

## Was kann ich heute tun?

Regeln dieser Sektion: ehrlicher Ist-Stand — was **jetzt** läuft, nicht was
geplant ist. Keine Erfolgsmeldung ohne lauffähigen Beleg.

Aktueller Stand: Das Lastenheft ist als Draft vorhanden; Adapter-Code,
ausgefüllte Technik- und Architektursichten sowie ADRs fehlen noch. Vorhanden
sind die Harness-Kommandos:

- `make help` listet die vorhandenen Make-Targets.
- `make baseline-verify` prüft die vendored Baseline `v7.2.0` netzlos auf
  Integrität und Vollständigkeit.
- `make environment-check` prüft die deklarierten Host-Werkzeuge gegen
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` prüft Doku-Referenzen, sobald `d-check` durch
  `make dcheck-fetch` bereitgestellt wurde.

## Warum Open PAM PostgreSQL Adapter?

PostgreSQL-Privilegien haben keinen eigenen Ablauf, und Rechte können über
Rollenmitgliedschaften vererbt werden. Dieser Adapter soll genau die
genehmigten GRANT-/REVOKE-Zuordnungen im Positivlistenbereich verwalten, ohne
Superuser-Rechte oder beliebige SQL-Anweisungen einzusetzen. Eine harte
zeitliche Begrenzung wird nur bei nachweislicher Durchsetzung zugesagt;
andernfalls wird die Erteilung verweigert statt abgeschwächt.

## Kerngedanke

Open PAM bleibt führend für Genehmigung, Sollzustand und Verifikation; der
Adapter setzt ausschließlich die freigegebene Zielvorgabe um. Als
Ownership-Kennzeichnung ist ein Katalogkommentar für verwaltete Rollen
vorgesehen; Zuordnungen werden über Empfänger, Privileg und Objekt
identifiziert, sodass Namensgleichheit allein nicht zur Übernahme fremder
Rechte führt.

## Was macht es vertrauenswürdig?

- **Prozess:** [`AGENTS.md`](AGENTS.md) (Hard Rules), [`harness/README.md`](harness/README.md) (Source Precedence, Gates).
- **Verträge:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*`-IDs mit Akzeptanzkriterien); die technischen und architektonischen Sichten liegen in [`spec/specification.md`](spec/specification.md) und [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (Baseline-Integrität), `make environment-check` (Host-Werkzeuge), `make docs-check-host` (Doku-Referenzen) und `make gates` (Gesamtlauf); die Targets und ihre Voraussetzungen zeigt `make help`.
- **Auditierbarkeit:** Entscheidungen in `docs/plan/adr/`, Planung in `docs/plan/planning/`.
