# Mohamed Samir

Computer engineering student in Cairo. I write Python tooling for detection and SOC work, and I test how reliably small local models handle alert triage.

**Looking for:** SOC L1 (analyst and detection) work, and AI evaluation work. Remote or in Cairo.

## Projects

- **[security-platform](https://github.com/mido200566/security-platform)**: a local FastAPI app with 18 security analysis modules, each with a rule engine that runs without a model.
  Shows: structuring a multi-module Python service so an LLM stays optional rather than load-bearing.
- **[triage-bench](https://github.com/mido200566/triage-bench)**: measures whether small local models apply a change-approval rule to an alert, and whether text injected into a log field overrides it.
  Shows: a benchmark built on planted, known-by-construction defects instead of a demo that always looks good.
- **[judge-check](https://github.com/mido200566/judge-check)**: tests an LLM judge before its scores are trusted: 30 synthetic alerts, five summary variants each, three local judges.
  Shows: finding which defect class a judge misses rather than reporting one accuracy number. In my run, all three judges caught a wrong IP and an invented host, and almost none noticed a missing action.
- **[soc-tickets](https://github.com/mido200566/soc-tickets)**: a small alert queue with written severity rules, duplicate merging, an audit trail and response-time metrics.
  Shows: FastAPI and SQLite with login, server-rendered pages, and an end-to-end self test.
- **[kev-assets](https://github.com/mido200566/kev-assets)**: matches a plain asset inventory against the CISA KEV catalogue, checks versions, and says `UNKNOWN` when it cannot tell.
  Shows: working against real public vulnerability data while keeping the uncertainty visible.
- **[sigma-ci](https://github.com/mido200566/sigma-ci)**: replays events against Sigma rules, mutates command lines in small ways, and reports which variants each rule misses.
  Shows: detection-rule testing in CI, run against real SigmaHQ rules at a pinned commit.

All six are Python and MIT licensed, and each has tests that run in CI. The AI evaluation results above come from synthetic data and say so in their own READMEs.

**Contact:** m.samir.elsayed.nada@gmail.com · [LinkedIn](https://www.linkedin.com/in/mohamed-samir-b2b305163)
