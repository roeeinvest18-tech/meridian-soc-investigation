# Meridian SOC Investigation | Roee Nir

Simulated team SOC capstone. We correlated VPN, Windows, file, cloud, backup, and web activity, assessed a proxy telemetry gap, and recommended escalation to incident response for suspected ransomware activity.

[Start with the analyst handover](report/HANDOVER.md) · [Read the full investigation](report/REPORT.md)

## My contribution

As Case Lead, I owned the executive summary, incident classification and severity assessment, UTC timeline, and response recommendations. I also contributed to contextual analysis, MITRE ATT&CK mapping, and detection-gap review.

## Investigation highlights

- The first known event was a successful VPN login without MFA by an account marked terminated.
- The team revised an early IP hypothesis after correlating cloud audit records with scheduled portal checks. The address was identified as corporate egress.
- The report documents cloud archive uploads, a rename burst, a ransom-note write, and later HTTP 503 responses. Archive contents, file-content encryption, outage causation, and containment status remained unresolved.

## Review the evidence

- [Analyst handover](report/HANDOVER.md) — disposition, key events, open questions, and requested actions.
- [Investigation report](report/REPORT.md) — UTC chronology, observed activity, assessment, recorded SPL, and seven selected log excerpts.
- [Interactive timeline in Hebrew](https://roeeinvest18-tech.github.io/meridian-soc-investigation/timeline/) · [Static timeline in Hebrew](assets/meridian-timeline-vertical.svg)

The published excerpts support selected events. Aggregate counts come from the original lab investigation and were carried forward without rerunning the dataset. Response actions are recommendations for the exercise.

[Related SOC Tier 1 case studies](https://github.com/roeeinvest18-tech/soc-tier1-portfolio)
