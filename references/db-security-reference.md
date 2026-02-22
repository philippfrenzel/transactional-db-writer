# DB Security — Referenz

---

## 1. Zugriffsregeln

### Schreib-Berechtigung
- Nur die Persistierungs-Pipeline (via `post-consultation-auto-persist`) darf in den FinancialState schreiben.
- Direkte DB-Manipulation ausserhalb der Pipeline ist nicht vorgesehen.
- Jeder Schreibvorgang muss einen gueltigen `plan_id` referenzieren.

### Lese-Berechtigung
- Alle Beratungs-Skills duerfen den FinancialState lesen (fuer Daten-Import).
- Lesezugriffe werden nicht auditiert (nur Schreibvorgaenge).

---

## 2. Transaktionssicherheit

### ACID-Eigenschaften

| Eigenschaft | Umsetzung |
|-------------|-----------|
| **Atomicity** | Alle Operationen im WritePlan als eine Einheit. Bei Fehler: vollstaendiger Rollback. |
| **Consistency** | Nur validierte WritePlans werden ausgefuehrt (consistency-validator muss "passed" oder "warnings" melden). |
| **Isolation** | Optimistic Locking via `db_version`-Counter. Kein gleichzeitiges Schreiben moeglich. |
| **Durability** | Nach erfolgreichem Commit sind Daten persistent. Snapshot fuer 30 Tage aufbewahrt. |

### Optimistic Locking

1. Beim Laden des DB-Zustands (Step 1 des db-diff-planner): `db_version` merken.
2. Beim Schreiben: `db_version` pruefen.
3. Wenn `db_version` in DB != erwartete Version: Conflict → Pipeline neu starten.
4. Bei erfolgreichem Schreiben: `db_version` inkrementieren.

---

## 3. Daten-Sanitaerung

### Eingabe-Validierung vor Schreiben

| Pruefung | Regel |
|----------|-------|
| Typ-Sicherheit | Zahlenwerte muessen numerisch sein, Strings duerfen keine SQL-/Script-Injection enthalten |
| Laengen-Limit | String-Felder maximal 1000 Zeichen |
| Wertebereich | Betraege zwischen -10'000'000 und 100'000'000 CHF |
| Confidence-Bereich | Zwischen 0.0 und 1.0 |
| Datum-Format | ISO-8601 oder null |
| Enum-Werte | Nur definierte Werte (z.B. risk_category: conservative|balanced|growth|aggressive) |

### Verbotene Inhalte
- Keine HTML-/Script-Tags in String-Feldern
- Keine persoenlichen Identifikationsnummern (AHV-Nummer, Passnummer) — nur im Audit-Log referenzierte user_id
- Keine Passwort- oder Authentifizierungsdaten

---

## 4. Snapshot-Management

### Aufbewahrung
- Snapshots werden 30 Tage aufbewahrt.
- Nach 30 Tagen: Automatische Loeschung (DSGVO-konform).
- Bei explizitem Nutzer-Wunsch: Sofortige Loeschung aller Snapshots.

### Rollback-Prozess
1. Nutzer oder Admin identifiziert fehlerhaften Schreibvorgang.
2. Snapshot via `snapshot_id` laden.
3. `db_state_before` als neuen aktuellen Zustand schreiben.
4. Audit-Log-Eintrag fuer Rollback erstellen.

---

## 5. Datenschutz (DSGVO/DSG)

### Schweizer Datenschutzgesetz (DSG) Konformitaet
- Nutzer hat Recht auf Auskunft ueber gespeicherte Finanzdaten.
- Nutzer hat Recht auf Loeschung (Recht auf Vergessen).
- Audit-Logs werden anonymisiert nach 90 Tagen (user_id entfernt).
- Keine Weitergabe von Finanzdaten an Dritte.

### Datensparsamkeit
- Nur vom Nutzer bestaentigte Daten mit ausreichender Confidence werden persistiert.
- Deferred-Eintraege werden nach 90 Tagen ohne Bestaetigung geloescht.
- Keine automatische Datenerfassung ohne Nutzer-Interaktion (Pipeline startet nur nach abgeschlossener Beratung).
