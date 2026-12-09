> [!NOTE]
> **Legacy source repository.** The maintained report now lives in the consolidated [LetsDefend portfolio — Detecting Advanced Web Attacks](https://github.com/sudoroot-ux/LetsDefend/tree/main/labs/detection-engineering/detecting-advanced-web-attacks). Original files and Git history are retained here for provenance.

# Detecting Advanced Web Attacks

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/detection-engineering/advanced-web-attacks). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Web attack detection. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./LetsDefend_Detecting_Advanced_Web_Attacks_Writeup.pdf)

## Executive summary

The repository contains the original course write-up. Individual observations and conclusions have not been independently reviewed here.

## Scope and evidence

- Evidence source: Original PDF in repository; text extraction unavailable in this review.
- Original report: linked above; preserved unchanged.

## Investigation approach

For future validation: identify request context, decode relevant fields safely, correlate with application and server telemetry, and document the evidence for each conclusion.

## Defensive interpretation

A suspicious request does not establish successful exploitation; separate attempt, effect and confidence.

## Limitations and confidence

The PDF could not be extracted through the available GitHub file interface; this README is a navigation and review guide, not a revised case analysis.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.
