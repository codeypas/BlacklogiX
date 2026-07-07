# Integrity Verification — Current Behaviour & Proposed Improvement

## Current Behaviour

BlackLogix does **not** check integrity automatically in real time.  
Verification only runs when manually triggered via the **"Verify Source Integrity"** button.

### How It Works Today

When an auditor clicks **Verify Source Integrity**, BlackLogix:

1. Fetches all events for that source in order
2. Re-computes the hash chain from scratch
3. Compares the re-computed hashes against the stored hashes
4. Flags the exact event where the chain broke (if any)

```
Event 1: chain_hash = ABC  ✓ matches stored
Event 2: chain_hash = DEF  ✓ matches stored
Event 3: chain_hash = XYZ  ✗ MISMATCH ← tampered here
Event 4: chain_hash = ???  ✗ broken from here onward
```

### What It Catches

| Scenario | Detected? |
|---|---|
| Someone edits event data | Yes — raw_hash mismatch |
| Someone deletes an event | Yes — chain breaks |
| Someone edits data + recomputes all hashes | No — unless external snapshot exists |
| Auditor never runs verification | No — it is not automatic |

---

## The Limitation

If someone edits an event **and** recomputes all subsequent hashes in the database, the chain will appear valid and the tampering will go undetected.

**Example:**
```
Attacker edits Event 3 at 2pm AND recomputes the full chain
Auditor runs verification at 3pm
→ Not caught ✗
```

---

## Proposed Improvement — External Chain Snapshots

To close this gap, BlackLogix should periodically **anchor** the latest `chain_hash` to an external system that neither the attacker nor the database admin can silently modify.

### Options

| Anchor Target | Pros | Cons |
|---|---|---|
| Email to auditor | Simple, no extra infra | Manual, not tamper-proof |
| Separate external DB | Automated, queryable | Needs extra infra |
| Public blockchain | Fully tamper-proof | Cost per transaction, complexity |
| Signed audit log file | Simple, cryptographically verifiable | Requires key management |

### How It Would Work

1. Every N minutes (or after every K events), BlackLogix exports a snapshot:
   ```json
   {
     "source_id": "...",
     "latest_chain_hash": "abc123...",
     "event_count": 1042,
     "snapshot_at": "2026-07-07T10:00:00Z"
   }
   ```
2. This snapshot is stored **outside** the BlackLogix database
3. During verification, BlackLogix compares the current chain tail against the last known external snapshot
4. Any divergence — even after a full chain recompute — is caught

### Questions for the Author

- Should automatic periodic snapshots be built into the system?
- Which anchor target fits the product's current scope and user base?
- Should this be opt-in per project, or a platform-wide setting?
- What snapshot interval makes sense (every hour, every 100 events, etc.)?

---

## Summary

The current hash chain is solid for detecting simple database edits.  
For full audit-grade tamper-evidence, external snapshot anchoring is the natural next step.  
This document is intended to open that discussion before any implementation begins.
