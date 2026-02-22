---
name: transactional-db-writer
description: Fuehrt atomare Datenbank-Schreibvorgaenge basierend auf einem validierten WritePlan durch. Garantiert Transaktionssicherheit (alles oder nichts), erstellt Audit-Log und unterstuetzt Rollback bei Fehlern. Wird intern von post-consultation-auto-persist aufgerufen. Triggert nicht direkt.
metadata:
  internal: true
  pipeline-role: db-writer
---

# Transactional DB Writer — Atomarer Schreibvorgang

## Overview

Dieser Skill fuehrt den vom `db-diff-planner` erstellten und vom `consistency-validator` geprueften WritePlan als atomaren Datenbank-Schreibvorgang aus. Er ist der vierte Schritt der Persistierungs-Pipeline und garantiert Transaktionssicherheit.

**Nicht direkt vom Nutzer aufrufbar** (metadata.internal: true).

**Kernaufgaben:**
- Atomarer Schreibvorgang (alle Operationen oder keine)
- Pre-Write Snapshot fuer Rollback-Faehigkeit
- Audit-Log mit vollstaendiger Nachvollziehbarkeit
- WriteResult-JSON erstellen

Sicherheitsregeln siehe `references/db-security-reference.md`.

## Workflow

### Step 1 — Pre-Write Vorbereitung

**Ziel:** Schreibvorgang vorbereiten und Rollback-Faehigkeit sicherstellen.

**Vorgehen:**
1. Validiere den WritePlan nochmals auf strukturelle Korrektheit (Schema-Check).
2. Pruefe, ob der ValidationReport `status: "passed"` oder `status: "warnings"` hat. Bei `status: "blocked"` → Schreibvorgang ablehnen.
3. Erstelle einen Pre-Write Snapshot des aktuellen DB-Zustands.

**Pre-Write Snapshot:**
```json
{
  "snapshot_id": "snap-<uuid>",
  "created_at": "<ISO-8601>",
  "plan_id": "<wp-uuid>",
  "db_state_before": { "...vollstaendiger FinancialState..." },
  "db_version": "<version-counter>"
}
```

4. Pruefe Optimistic Locking: `db_version` muss mit dem Version-Counter uebereinstimmen, der beim Diff-Planner geladen wurde. Bei Mismatch (jemand anderes hat zwischenzeitlich geschrieben) → Schreibvorgang ablehnen, Pipeline neu starten.

---

### Step 2 — Atomarer Schreibvorgang

**Ziel:** Alle Operationen aus dem WritePlan als eine Transaktion ausfuehren.

**Vorgehen:**
1. Beginne Transaktion.
2. Fuehre jede Operation sequenziell aus:

| Operation | DB-Aktion |
|-----------|-----------|
| INSERT | Neues Feld/Element in entsprechende Dimension schreiben |
| UPDATE | Bestehendes Feld mit neuem Wert und neuer Confidence ueberschreiben |

3. Aktualisiere `last_modified`-Zeitstempel auf dem FinancialState.
4. Inkrementiere `db_version`-Counter.
5. Commit Transaktion.

**Fehlerbehandlung waehrend Schreibvorgang:**
- Bei Fehler in einer Operation: Alle bisherigen Operationen zurueckrollen.
- Snapshot wiederherstellen.
- Fehler an Orchestrator melden.

**Operation-Log (pro Operation):**
```json
{
  "op_id": "op-001",
  "type": "INSERT|UPDATE",
  "path": "<json-path>",
  "status": "success|failed",
  "timestamp": "<ISO-8601>"
}
```

---

### Step 3 — Deferred-Eintraege verarbeiten

**Ziel:** Nicht-persistierbare Daten (deferred) fuer spaetere Verarbeitung markieren.

**Vorgehen:**
1. Schreibe alle `deferred`-Eintraege aus dem WritePlan in eine separate "Deferred-Queue".
2. Format:

```json
{
  "deferred_id": "def-<uuid>",
  "created_at": "<ISO-8601>",
  "source_pipeline": "<pp-uuid>",
  "items": [
    {
      "dimension": "<dimension-name>",
      "path": "<json-path>",
      "value": { "value": "...", "confidence": 0.0 },
      "reason": "<Grund fuer Deferral>"
    }
  ]
}
```

3. Diese Eintraege koennen bei der naechsten Beratung automatisch erneut geprueft werden.

---

### Step 4 — WriteResult und Audit-Log erstellen

**Ziel:** Ergebnis des Schreibvorgangs dokumentieren.

**WriteResult-Schema:**

```json
{
  "result_id": "wr-<uuid>",
  "plan_id": "<wp-uuid>",
  "snapshot_id": "snap-<uuid>",
  "timestamp": "<ISO-8601>",
  "status": "success|failed|partial",
  "operations_executed": [
    {
      "op_id": "op-001",
      "type": "INSERT|UPDATE",
      "dimension": "<dimension-name>",
      "path": "<json-path>",
      "status": "success|failed"
    }
  ],
  "summary": {
    "total_operations": 0,
    "successful": 0,
    "failed": 0,
    "deferred": 0,
    "db_version_before": 0,
    "db_version_after": 0
  },
  "audit": {
    "pipeline_id": "<pp-uuid>",
    "user_id": "<user-id>",
    "source_skill": "<skill-name>",
    "snapshot_retained": true,
    "snapshot_expiry": "<ISO-8601>"
  }
}
```

**Audit-Regeln:**
1. Jeder Schreibvorgang wird vollstaendig protokolliert.
2. Snapshots werden 30 Tage aufbewahrt fuer manuelles Rollback.
3. Bei `status: "failed"` wird der Snapshot sofort fuer Rollback verfuegbar gemacht.
4. Das Audit-Log ist append-only (keine Eintraege loeschbar).

**Output:** `WriteResult JSON` zur Weitergabe an `user-persistence-confirmation`.
