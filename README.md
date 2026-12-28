# Network Hardening Case Study

**Interactive cybersecurity learning project** · Risk assessment · Network controls · Validation

> **[Launch the interactive case study](https://oromero41.github.io/network-hardening-lab/)**

A social media organization reports a breach that exposed customer names and addresses. A post-incident review identifies four security weaknesses. This guided, browser-based lab walks through the analyst’s work from the incident brief to control validation.

## What this project demonstrates

- Separating confirmed incident facts from unanswered questions.
- Mapping security findings to practical hardening controls.
- Explaining why a control helps and when to review it.
- Comparing a baseline configuration with a remediated configuration.
- Validating blocked attempts while preserving legitimate access.

## Guided workflow

The live lab advances one screen at a time. It is designed to fit the viewport so learners can focus on the current instruction and action.

1. **Case briefing** — review the reported exposure and the limits of the available information.
2. **Findings** — examine shared passwords, a default database password, missing firewall rules and missing MFA.
3. **Response plan** — connect the findings to credential management, multifactor authentication and inbound/outbound firewall filtering.
4. **Seven simulations** — predict each outcome, run the starting setup, apply the indicated control and run it again.
5. **Closeout** — review expected results and a concise risk assessment.

## Scenario matrix

| # | Simulated request | Control change | Expected result after change |
|---|---|---|---|
| 1 | Internet to database with the default password | Turn on firewall filtering | Block at the network layer |
| 2 | Management network to database with the default password | Retire the default credential | Block at the credential check |
| 3 | Portal sign-in with a retired shared password | Retire shared credentials | Block at the credential check |
| 4 | Portal sign-in with a stolen personal password and no second factor | Require MFA | Block at the MFA check |
| 5 | Database process connects to an unapproved external destination | Apply outbound filtering | Block at the network layer |
| 6 | Application service uses its approved database route | Keep all controls enabled | Allow legitimate service access |
| 7 | Administrator signs in with a valid account and security key | Keep all controls enabled | Allow legitimate MFA-protected access |

The simulator is a simplified teaching model. It sends no network traffic and uses no real accounts. An allowed result means only that the checks represented in the model passed. The course scenario does not identify the original breach path, so the project does not claim that any one finding caused the incident.

## Project materials

- [Blank risk assessment worksheet](worksheet.md)
- [Sample risk assessment](assessment.md)
- [Interactive lab source](index.html)

## References

- [NIST SP 800-41 Rev. 1 — Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
- [CISA — Shifting the Balance of Cybersecurity Risk](https://www.cisa.gov/sites/default/files/2023-10/SecureByDesign_508c.pdf)

An independent learning project based on the “Analysis of network hardening” activity in Google’s *Connect and Protect: Networks and Network Security* course.
