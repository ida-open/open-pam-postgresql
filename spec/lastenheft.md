# Lastenheft — Open PAM PostgreSQL Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-19

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md`.
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung.
-->

## 1. Zweck und Geltungsbereich

Open PAM PostgreSQL Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Erteilung, zum
Abgleich und zum Entzug zeitlich begrenzter privilegierter Rechte in PostgreSQL. Open PAM
genehmigt privilegierten Zugang (AccessGrant) und bestimmt Sollzustand, Freigaben, Übernahme und
Verifikation; der Adapter setzt ausschließlich die freigegebene Zielvorgabe um und implementiert
den produktunabhängigen Zielvertrag des Open-PAM-Frameworks für Rechte-Ziele. Keine eigene
Runtime, keine eigene Datenbank, keine Änderungen am Kern.

Der Adapter adressiert PostgreSQL **als Rechte-Ziel**: Er erteilt Rollenmitgliedschaften und
Objektprivilegien gemäß genehmigter Vorgabe, gleicht sie ab und entzieht sie beim Widerruf. Die
Ausstellung von Zugangsberechtigungen (Credentials) und die Terminierung laufender Sitzungen sind
andere Zielverträge und nicht Gegenstand.

Bezugsgrundlage: <https://github.com/ida-open/open-pam> (Requirements Specification des
Open-PAM-Frameworks: Approve/Derive/Apply/Verify; Just-in-time und Just-enough; Widerruf behandelt
Rechte, Credentials und Sitzungen getrennt; verbleibende Exposition; „ohne Nachweis der Durchsetzung
einer geforderten Begrenzung wird verweigert statt abgeschwächt"). Die Port-Verträge des Frameworks
stehen noch aus; dieses Lastenheft formuliert die Zielvorgaben produktneutral, die Port-Signaturen
pinnt die Specification.

**Geltungsbereich im Ziel:**

- Ein PostgreSQL-Cluster (Primärinstanz) je Zielbindung; der Verwaltungsbereich (Datenbanken,
  Schemas, Objekte, Rollen der Positivliste) ist Bestandteil der Bindung.
- Ein Cluster ist kein Open-PAM-Mandant; die Mandanten der Open-PAM-Installation gehören zu deren
  Datenhaltung, welchen ein Auftrag meint, trägt der Aufruf.
- Rechte der eingebauten Rolle PUBLIC sowie Rechte der Datenbankverwaltung sind Fremdbestand und
  unberührt.

## 2. Stakeholder

| Stakeholder            | Erwartung                                               |
| ---------------------- | ------------------------------------------------------- |
| Maintainer             | Unabhängige Releases                                    |
| PAM-Betreiber          | Sichere, überprüfbare Rechteerteilung und -entzug       |
| Datenbankbetrieb       | Delegierte Rechte und geschützte Objekte                |
| Informationssicherheit | Least Privilege, Funktionstrennung, kein Secret in Logs |
| Auditoren              | Nachvollziehbare Rechteentscheidungen                   |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `LH-FA-<NN>`. Jede Anforderung trägt drei
Pfade — Happy · Boundary · Negative — plus Out-of-Scope. Eine Anforderung,
deren Bedarf ersatzlos entfällt, wird nicht gelöscht, sondern trägt den
Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben.
-->

### LH-FA-01 — Einbindung als Rechte-Ziel

**Beschreibung:** Der Adapter implementiert den Rechte-Zielvertrag des Open-PAM-Frameworks ohne
Änderungen am Kern; das Framework stellt das Testkit und simulierte Ziele als Nachweisgegenstand,
der Adapter das produktkonforme Gegenstück.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine kompatible Komposition. Wenn: ein Ziel registriert wird. Dann: ist
  der Zieltyp `postgresql` verfügbar.
- **Boundary:** Gegeben: Mehrere Zielbindungen auf verschiedene Cluster. Wenn: Aufträge ausgeführt
  werden. Dann: bleiben Sitzungen und Bestände getrennt.
- **Negative:** Gegeben: Eine nicht erreichbare oder inkompatible PostgreSQL-Version. Wenn: die
  Bindung geprüft wird. Dann: wird der Adapter nicht freigegeben.

**Out-of-Scope:** Kernänderungen; clusterübergreifende Aufträge; Replikationsverwaltung.

### LH-FA-02 — Betreiberbindung, Cluster und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte
technische Rechte. Die Zielbindung nennt die Cluster-Adresse, den Verwaltungsbereich und die
technische Identität; die technische Identität ist eine eigene Rolle ohne Superuser-Eigenschaft,
mit Zertifikats- oder Passwortauthentisierung über TLS. Zugangsdaten kommen ausschließlich über den
Secret-Port des Frameworks, nie aus Quelltext oder Repository.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine gültige Bindung. Wenn: ein Auftrag ausgeführt wird. Dann: wird nur
  der gebundene Cluster im gebundenen Verwaltungsbereich angesprochen.
- **Boundary:** Gegeben: Ein Verbindungsabbruch mitten im Auftrag. Wenn: er aufgenommen wird. Dann:
  wird vor Weiterführung abgeglichen, ohne doppelte Wirkung.
- **Negative:** Gegeben: Ungültige oder abgelaufene Zugangsdaten. Wenn: ein Schreiben verlangt wird
  (Erteilung, Entzug). Dann: findet keine dieser Wirkungen statt.

**Out-of-Scope:** Verwaltung der Datenbankadministratoren; Anlage und Verwaltung von Rollen der
Technik oder des Betriebs.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Privilegienarten, Objektarten und Begrenzungen werden vor
Ausführung abgelehnt; eine Vorgabe wird nie abgeschwächt, um ausführbar zu werden.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine unterstützte Erteilungsvorgabe. Wenn: die Abbildungsprüfung des
  Zielvertrags aufgerufen wird. Dann: wird sie ohne Netzwerk geprüft.
- **Boundary:** Gegeben: Eine Vorgabe mit engerer Begrenzung als die Rollen- oder
  Objektvorgabe im Ziel. Wenn: sie geprüft wird. Dann: wird die engere Begrenzung übernommen, nie
  die weitere.
- **Negative:** Gegeben: Ein nicht unterstütztes Privileg oder eine nicht unterstützte Objektart.
  Wenn: die Vorgabe geprüft wird. Dann: wird sie mit Feldpfad abgewiesen.

**Out-of-Scope:** beliebige SQL-Anweisungen; Row-Level-Security-Policies; DDL und
Datenbankverwaltung.

### LH-FA-04 — Istzustand und Zuordnungsidentifikation

**Beschreibung:** Verwaltete Rollen und Zuordnungen werden eindeutig identifiziert; Namens- oder
Objektwiederverwendung darf keine fremden Rechte übernehmen. Stabile Kennung einer Rolle ist die
Rollen-Kennung des Katalogs; eine Zuordnung wird über Empfänger, Privileg und Objekt identifiziert,
nicht über Namen allein.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine verwaltete Zuordnung. Wenn: der Istzustand gelesen wird. Dann: werden
  Kennungen, Zustand und Differenzen geliefert.
- **Boundary:** Gegeben: Eine umbenannte Rolle. Wenn: der Vorab-Abgleich läuft. Dann: wird sie über
  die stabile Kennung erkannt.
- **Negative:** Gegeben: Mehrdeutige Treffer im Vorab-Abgleich. Wenn: geschrieben werden soll. Dann:
  findet kein Schreiben statt.

**Out-of-Scope:** automatische Übernahmeentscheidung.

### LH-FA-05 — Erteilung von Rechten

**Beschreibung:** Der Adapter erteilt Rollenmitgliedschaften und Objektprivilegien gemäß
genehmigter Vorgabe im gebundenen Verwaltungsbereich und nur dort.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein genehmigter Erteilungsauftrag. Wenn: er ausgeführt wird. Dann: ist
  genau die verlangte Zuordnung eingerichtet und lesbar.
- **Boundary:** Gegeben: Eine Wiederholung desselben Auftrags (etwa nach unbekanntem Ausgang). Wenn:
  er erneut ausgeführt wird. Dann: wird vor erneuter Erteilung abgeglichen und keine zweite
  Zuordnung ohne Abgleich eingerichtet.
- **Negative:** Gegeben: Eine abgelehnte oder widerrufene Genehmigung oder ein Objekt außerhalb der
  Positivliste. Wenn: die Erteilung ansteht. Dann: wird keine Zuordnung eingerichtet.

**Out-of-Scope:** Vererbungseffekte verschachtelter Rollen jenseits der Positivliste; Erteilung an
die Rolle PUBLIC.

### LH-FA-06 — Entzug und verbleibende Exposition

**Beschreibung:** Der Adapter entzieht verwaltete Zuordnungen gemäß Auftrag und meldet, was nicht
verifiziert rücknehmbar ist, als verbleibende Exposition. Ein Entzug wirkt auf nachfolgende
Prüfungen; bereits laufende Sitzungen sind andere Zielverträge und werden getrennt ausgewiesen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine verwaltete Zuordnung. Wenn: ihr Entzug verlangt wird. Dann: wird sie
  entzogen und der Zielzustand gelesen.
- **Boundary:** Gegeben: Eine bereits entzogene Zuordnung. Wenn: derselbe Auftrag wiederholt wird.
  Dann: erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Gegeben: Ein Entzug bleibt ohne verifizierbaren Endzustand. Wenn: er gemeldet wird.
  Dann: wird verbleibende Exposition statt vollständigen Entzugs gemeldet.

**Out-of-Scope:** Terminierung laufender Sitzungen; Widerruf von Zugangsberechtigungen (andere
Zielverträge des Frameworks).

### LH-FA-07 — Zeitliche Begrenzung und Durchsetzungsnachweis

**Beschreibung:** Der Adapter weist je Ziel nach, wie geforderte zeitliche Begrenzungen durchgesetzt
werden. PostgreSQL-Privilegien haben keinen eigenen Ablauf; eine harte Laufzeitbegrenzung wird nur
zugesagt, wenn sie nachweislich durchgesetzt wird, etwa über einen zum Fensterende verifiziert
ausgeführten Entzug oder über Zugangsberechtigungen mit eigenem Ablauf (anderer Zielvertrag). Ohne
diesen Nachweis wird die Erteilung verweigert, nicht abgeschwächt.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein Verwaltungsbereich mit nachgewiesener Durchsetzung der Begrenzung.
  Wenn: eine Erteilung angefragt wird. Dann: ist die Erteilung für den genehmigten Umfang
  freigegeben.
- **Boundary:** Gegeben: Eine Begrenzung kann nur über den verifizierten Entzug zum Fensterende
  durchgesetzt werden. Wenn: sie zugesagt wird. Dann: wird der Entzug als bedingter Bestandteil der
  Zusage geführt und sein Ausbleiben als verbleibende Exposition gemeldet.
- **Negative:** Gegeben: Eine geforderte harte Begrenzung ist nicht nachweislich durchsetzbar. Wenn:
  die Erteilung angefragt wird. Dann: wird die Anfrage verweigert.

**Out-of-Scope:** aktive Erreichbarkeitstests; Nachweis der Wirkung bereits begonnener Sitzungen im
Ziel.

### LH-FA-08 — Anwendungsorte und PUBLIC-Schutz

**Beschreibung:** Verwaltete Zuordnungen beziehen sich auf freigegebene Anwendungsorte (Rollen,
Datenbanken, Schemas, Objekte der Positivliste) und werden dort abgeglichen. Rechte der eingebauten
Rolle PUBLIC und Rechte außerhalb der Positivliste bleiben unberührt; eine Ausweitung über sie wird
abgewiesen.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Anwendungsort. Wenn: eine Zuordnung abgeglichen wird.
  Dann: ist sie eingerichtet und lesbar.
- **Boundary:** Gegeben: Ein nicht verwalteter Anwendungsort. Wenn: der Abgleich läuft. Dann: bleibt
  er unverändert.
- **Negative:** Gegeben: Ein nicht freigegebener Anwendungsort oder die Rolle PUBLIC. Wenn: eine
  Zuordnung verlangt wird. Dann: wird der Auftrag abgewiesen.

**Out-of-Scope:** Anlage und Konfiguration von Datenbanken, Schemas und Objekten selbst; Vererbung
verschachtelter Rollen außerhalb der Positivliste.

### LH-FA-09 — Bestandsaufnahme und Drift

**Beschreibung:** Der lesbare Rechtebestand im zugesagten Umfang wird vollständig und ohne
Schreibzugriff erfasst; Abweichungen und verwaiste Zuordnungen werden erkannt, fremde Zuordnungen
gemeldet, nicht verändert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Mehrere verwaltete Zuordnungen. Wenn: der Bestand aufgezogen wird. Dann:
  werden alle Zuordnungen im Umfang geliefert.
- **Boundary:** Gegeben: Ein unvollständiger Inventarlauf. Wenn: er ausgewertet wird. Dann: werden
  fehlende Zuordnungen nicht als entzogen gewertet.
- **Negative:** Gegeben: Eine abgeschnittene Antwort. Wenn: sie erkannt wird. Dann: wird sie nicht als
  vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung nicht lesbarer Zielbereiche; Erfassung von Rechten außerhalb des
Verwaltungsbereichs.

### LH-FA-10 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt respektiert die Freigabe und Sperren der Auftragsführung. Der
Adapter nutzt die Transaktionssemantik von PostgreSQL als Klammer: alle Anweisungen eines Schritts
wirken vollständig oder gar nicht; Erfolg gilt erst mit gelesenem Zielzustand.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Auftrag. Wenn: ein Schreibschritt ansteht. Dann: wird
  die Freigabe und Zielbindung vor dem Schreiben geprüft.
- **Boundary:** Gegeben: STOP nach Teilerfolg. Wenn: die Verarbeitung unterbrochen wird. Dann: wird
  keine weitere Transaktion begonnen; die bereits abgeschickte bleibt unangetastet.
- **Negative:** Gegeben: Ein unbekannter Ausgang (Timeout nach dem Commit). Wenn: er eintritt. Dann:
  führt er nicht zu blindem Wiederholen.

**Out-of-Scope:** eigene Auftragswarteschlange; clusterübergreifende Atomarität.

### LH-FA-11 — Fehler und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte und fremde Zuordnungen
bleiben unberührt. SQL-Fehler werden über ihren Fehlercode auf die Fehlercodes des Vertrags
abgebildet, ohne Secrets oder interne Angaben weiterzugeben; Teilwirkungen werden nicht als
vollständiger Erfolg gemeldet.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein SQL-Fehler. Wenn: eine Antwort ausgewertet wird. Dann: wird ein
  bereinigter Vertragsfehler geliefert.
- **Boundary:** Gegeben: Eine fehlschlagende Transaktion nach Teilschritten. Wenn: sie gemeldet wird.
  Dann: wird keine Wirkung des nicht übernommenen Zustands als Erfolg gemeldet.
- **Negative:** Gegeben: Ein Timeout nach dem Commit. Wenn: es eintritt. Dann: wird es als unbekannter
  Ausgang behandelt.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik.

### LH-FA-12 — Eigentumsnachweis

**Beschreibung:** Der Adapter kennzeichnet verwaltete Rollen über die Kommentar-Möglichkeit des
Katalogs (Kandidat: der Rollenkommentar; Zuordnungen tragen keine eigenen Kommentare und werden über
die Referenz aus dem Auftrag geführt; die Festlegung ist in der Specification zu pinnen), damit
Eigentumsnachweis und freigegebener Änderungsumfang getrennt geprüft werden können.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine verwaltete Rolle. Wenn: sie übernommen wird. Dann: trägt sie die
  Eigentums-Merkmale.
- **Boundary:** Gegeben: Eine Rolle ohne Merkmale mit gleichem Namen. Wenn: der Vorab-Abgleich läuft.
  Dann: wird sie als fremd behandelt.
- **Negative:** Gegeben: Widersprüchliche oder fremde Merkmale. Wenn: sie gelesen werden. Dann: führt
  das Schreiben nicht zur Übernahme.

**Out-of-Scope:** beliebige, vom Kunden frei konfigurierbare Kommentarfelder im Ziel.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Sicherheit

**Anforderung:** TLS mit Hostprüfung; eigene technische Rolle ohne Superuser-Eigenschaft; keine
Datenbank-Administrator-Zugangsdaten.

**Nachweis:** Negativtests für Zertifikat, fremde Gegenstelle und geschützte Objekte; Prüfung, dass
die technische Rolle keine Superuser-Eigenschaft trägt.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Bestände; Verbindungs- und Rollengrenzen
des Ziels werden respektiert und gemeldet.

**Nachweis:** Grenztests; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Rechte-Ziel-Contract-Testkit von Open PAM verwenden.

**Nachweis:** Alle anwendbaren Vertrags- und Isolationsfälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbare PostgreSQL-Testinstanz mit synthetischen Rollen und Objekten;
Erteilung, Abgleich, Entzug, fristgerechter verifizierter Entzug (Begrenzungsdurchsetzung), Drift
und Wiederholung gegen die echte Instanz prüfen.

**Nachweis:** E2E-Lauf gegen gepinntes PostgreSQL-Container-Image.

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Rechte, unterstützte PostgreSQL-Versionen, Grenzen, Begrenzungs- und
Durchsetzungsnachweis und Wiederanlauf dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-QA-07 — Redaction und Bedrohungsregister

**Anforderung:** Kein Secret, Token oder interne Fehlermeldung des Ziels in Logs, Audit oder
Berichten; Eintrag im Bedrohungsregister der Rechte-Ziele mit den Risiken von Superuser-Zugängen,
PUBLIC-Grants, verwaisten Zuordnungen und verdeckter Rechtevererbung.

**Nachweis:** Log- und Auditprüfung; Register-Sicht.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung.

**Nachweis:** Abhängigkeitsprüfung.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen; PostgreSQL-Testimage separat betreiben.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten und Testimages.

### LH-RB-03 — Schnittstelle

**Anforderung:** PostgreSQL-SQL-Schnittstelle über eine SQL-Client-Bibliothek als Kandidat;
Erteilung und Entzug nur über GRANT/REVOKE im Positivlistenbereich; Zugangsdaten ausschließlich
über den Secret-Port, nie aus Quelltext oder Repository.

**Nachweis:** API-Vertrag und unterstützte PostgreSQL-Version vor Freigabe bestätigen.

### LH-RB-04 — Rechte im Ziel

**Anforderung:** Die technische Identität erhält nur die minimalen Rechte für Erteilung und Entzug
im Positivlistenbereich (Erteilungsoption nur für freigegebene Rollen und Objekte), keine
Superuser- oder Datenbankverwaltungsrechte; die Positivliste für Rollen, Objekte und Privilegien ist
Bestandteil der Zielbindung; überlappende unkoordinierte Schreibbereiche werden nicht freigegeben.

**Nachweis:** Prüfung der erteilten Rechte gegen die Positivliste; Negativtest mit überhöhten
Rechten und überlappenden Bindungen.

### LH-RB-05 — Abgrenzung zu anderen Zielverträgen

**Anforderung:** Rechteerteilung ist ein eigener Wirkungsbereich; Credential- und Session-Ziele
desselben Produkts unterliegen anderen Zielverträgen und Bindungen (etwa Zugangsberechtigungen mit
eigenem Ablauf über die Rollenlaufzeit, Sitzungsterminierung über die Verwaltungs-Schnittstelle).
Derselbe Cluster darf mehrere Zielverträge bedienen, solange die Bindungen nicht denselben
Schreibbereich führen; die Trennung erklärt die Specification.

**Nachweis:** Mehrfachbindung mit getrennten Schreibbereichen im Test bestätigt, überlappende
abgewiesen.

## 5. Globale Out-of-Scope-Punkte

Datenbankverwaltung (DDL, Superuser-Tätigkeiten, Konfiguration), Row-Level-Security-Policies,
Erteilung an die Rolle PUBLIC, Objektverwaltung (Anlage von Datenbanken, Schemas, Tabellen),
Anlage von Rollen,
Replikations- und Standby-Verwaltung, Credential-Ausstellung und Sitzungsterminierung (andere
Zielverträge), aktive Erreichbarkeitstests, Benutzeroberflächen, Quelladapter.

## 6. Glossar

- **PostgreSQL:** relationales Datenbankmanagementsystem mit Rollen- und Privilegienmodell.
- **Rolle:** Identität oder Gruppe im Katalog; Trägerin von Rechten.
- **Rollenmitgliedschaft:** Zuordnung einer Rolle an eine andere; Grundlage der Rechtevererbung.
- **Privileg:** Recht an einem Objekt (etwa Lesen, Schreiben, Ausführen).
- **PUBLIC-Rolle:** eingebauter, impliziter Empfänger; bewusst geschützter Fremdbestand.
- **VALID UNTIL:** Ablaufangabe einer Rolle für die Anmeldung; wirksam nur für die Anmeldung.
- **Verbleibende Exposition:** Wirkung, die nicht verifiziert rücknehmbar ist (etwa nicht fristgerecht
  entzogene Zuordnungen).
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Rollen, Objekte und Privilegien.

## 7. Historie

<!--
Ab Status `Accepted` ist jede Änderung an diesem Dokument eine Vertragsänderung;
sie entsteht nur aus einem Change Request. Fußabdruck pro angenommenem CR:
Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis".
-->
