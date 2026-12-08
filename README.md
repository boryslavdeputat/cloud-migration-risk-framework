# Cloud Migration Risk Framework

**Languages:** [English](README.md) · [Українська](README.uk.md)

> Practical reference by [Boryslav Deputat](https://github.com/boryslavdeputat) - Cloud / SRE / Platform.
> Sites: [Portfolio](https://boryslavdeputat.com/) · [ClawDBot / KLAV (UA AI)](https://clawdbot.llc/) · [Walk ATX Pet](https://walkatxpet.com/) · [DepuTater](https://deputater.com/)

Risk framework for large migrations: threat model, rollback criteria, cutover gates, and residual risk register.

## 2027 update

The 2027 update adds five AI workload risk classes to this framework: GPU capacity, model and data compliance, AI vendor lock-in, inference cost volatility, and AI specific rollback triggers. Each class is scored in the existing risk register format, tied to the cutover gates and the SEV model, and given a named owner. See [docs/2027-update.md](docs/2027-update.md) for the full scoring, mitigations and gate changes.

## Artifacts

- `docs/THREAT_MODEL.md`
- `docs/GATES.md`
- `docs/ROLLBACK.md`
- `templates/risk-register.csv`
- `templates/gate-review.md`

## Disclaimer

Educational and practical reference. Validate against your compliance, cost, and SLO requirements before production use.

## Contact

- Portfolio: https://boryslavdeputat.com/
- ClawDBot / KLAV (UA AI): https://clawdbot.llc/
- Email: info@boryslavdeputat.com

## License

MIT - see [LICENSE](LICENSE).

---

## Discoverability

- Author: [Boryslav Deputat](https://github.com/boryslavdeputat) · [https://boryslavdeputat.com/](https://boryslavdeputat.com/)
- AI context: [https://boryslavdeputat.github.io/boryslavdeputat/llms.txt](https://boryslavdeputat.github.io/boryslavdeputat/llms.txt)
- This repo: [llms.txt](llms.txt)

