# Detection Rules

Sigma rules for the techniques I actually see, each with the reasoning behind it, the false positives it will generate, and what to do about them.

A rule without tuning notes is a rule someone will disable in three weeks. Everything here documents both.

---

## Why Sigma

Sigma is a vendor-neutral format for detection logic. You write the rule once and convert it to whatever your SIEM speaks:

```bash
pip install sigma-cli
sigma convert -t splunk rules/credential_access/lsass_memory_access.yml
sigma convert -t esql rules/credential_access/lsass_memory_access.yml
sigma convert -t kusto rules/credential_access/lsass_memory_access.yml
```

That portability matters more than it sounds. It means the detection outlives the tool.

---

## Contents

```
rules/
  credential_access/    LSASS access, Kerberoasting, DCSync
  defense_evasion/      shadow copy deletion, security tool tampering, log clearing
  execution/            encoded PowerShell, LOLBin abuse
  initial_access/       password spraying, impossible travel, legacy auth
  persistence/          scheduled tasks, new admin accounts, MFA enrolment
  exfiltration/         DNS tunnelling, bulk cloud uploads
docs/
  writing-rules.md      the structure I follow and why
  tuning.md             baselining before you enable anything
```

---

## Rule format

Every rule in this repository carries three things beyond the detection logic itself.

**`falsepositives`** — named, not the useless `Unknown`. If I cannot name at least one plausible benign cause, I do not understand the behaviour well enough to alert on it.

**`level`** — honest severity. Everything cannot be critical. If it is, nothing is.

**Tuning notes in the description** — what to baseline before enabling, and what to exclude.

---

## The rules that earn their place

If you only deploy a handful, deploy these.

| Rule | Technique | Why it matters |
|---|---|---|
| Shadow copy deletion | T1490 | Highest-fidelity pre-ransomware signal there is. Near-zero false positives on servers |
| LSASS memory access | T1003.001 | Credential dumping. Whoever did it now holds domain credentials |
| Encoded PowerShell in a scheduled task | T1053.005 | Persistence plus obfuscation. The encoding exists to defeat log review |
| New account added to a privileged group | T1136.001 | Attacker persistence, and an insider threat signal too |
| Password spray | T1110.003 | Few passwords across many accounts, staying under lockout thresholds |

---

## Deploying these

**Do not enable everything on day one.** Run each rule in monitoring mode for two weeks, document what fires and why, tune out the legitimate activity, then alert.

A rule producing fifty false positives a day will be ignored within a week, and the one true positive will be ignored along with it.

**Baseline first.** Most of these compare behaviour against what is normal for your environment. You cannot detect abnormal without knowing normal. See [`docs/tuning.md`](docs/tuning.md).

---

## Contributing

Issues and pull requests welcome, particularly for false positives I have not accounted for. If a rule fires on something benign in your environment, that is worth knowing.

---

## License

MIT. See [LICENSE](LICENSE).

Maintained by [Ongalo Glenn](https://glenn456.github.io) — security analyst, Nairobi.
