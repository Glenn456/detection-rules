# Tuning before you alert

The single biggest cause of failed detection programmes is not bad rules. It is good rules enabled without baselining, generating noise until somebody switches them off.

---

## The sequence

**1. Deploy in monitoring mode.** No alerting, no tickets. Just log what the rule would have fired on.

**2. Run for two weeks.** One week misses weekly jobs. A month delays everything. Two weeks catches most cycles.

**3. Read every hit.** Not a sample. Every one. For each, answer: what caused this, and is it legitimate?

**4. Exclude by the most specific attribute available.** Full image path beats process name. A named service account beats a group. Attackers rename binaries; they cannot as easily forge a full path under `Program Files`.

**5. Then enable alerting.**

---

## What a good exclusion looks like

Bad:

```yaml
filter:
  SourceImage|contains: 'agent'
```

Anything with "agent" in the name now bypasses the rule.

Good:

```yaml
filter:
  SourceImage: 'C:\Program Files\VendorEDR\bin\edragent.exe'
  User: 'NT AUTHORITY\SYSTEM'
```

Specific enough that an attacker cannot trivially match it.

---

## Baseline questions worth answering

Before enabling anything behavioural, know:

- Which accounts legitimately create scheduled tasks
- Which processes legitimately touch LSASS
- What your backup software does, and when
- Which source IPs run authenticated scans
- What normal volume looks like per user role

You cannot detect abnormal without a definition of normal, and that definition is specific to your environment. Nobody can hand it to you.

---

## Reviewing

Set a quarterly reminder to re-check every enabled rule:

- Is it still firing at a sane rate?
- Have any exclusions become too broad?
- Has anything changed in the estate that invalidates the baseline?

A rule nobody has looked at in a year is a rule nobody trusts.
