# Healthcare AI Operations Playbook

![AI Operations](https://img.shields.io/badge/AI-Operations-blue)
![Python](https://img.shields.io/badge/Python-Automation-green)
![Infrastructure](https://img.shields.io/badge/Infrastructure-Engineering-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

An independent educational playbook connecting deterministic Python reporting with optional, separately performed AI analysis of synthetic IT operations data. Built by JD McClain.

This repository provides reporting examples and prompt materials for:

• Helpdesk operations  
• Network incident analysis  
• Cloud infrastructure monitoring  

All datasets included in this repository are fictional and used only for demonstration and educational purposes.

---

## Start here

**Audience:** Infrastructure and service-operations practitioners, leaders and learners. **Status:** Synthetic reporting examples and prompt references; no live integrations, autonomous remediation or measured service improvements.

1. Read the [helpdesk module](ai-helpdesk-automation/README.md) or [network module](ai-network-incident-analysis/README.md).
2. Run its report from the documented scripts directory with the included fictional CSV.
3. Inspect the output against the input, then optionally use the [helpdesk prompts](ai-helpdesk-automation/prompts/helpdesk-ai-analysis-prompts.md) or [network prompts](ai-network-incident-analysis/prompts/network-incident-prompts.md) with fictional content only.

| Implemented example | Separate proposed activity |
|---|---|
| CSV parsing, label counts and fixed narrative text | Model-generated interpretation and root-cause hypotheses |
| Terminal reports | Production monitoring, workflow integration and incident response |

The architecture diagrams below describe a possible workflow, not a fully implemented AI platform. The report titles containing "AI" do not establish that inference occurred. Cloud operations is an extension area, not a verified live monitoring capability.

## AI Operations Platform Overview

```mermaid
flowchart TD

A[Monitoring Systems<br>Helpdesk / Network / Cloud] --> B[Operational Data Export<br>CSV / Logs / Metrics]

B --> C[Automation Processing Layer<br>Python Scripts]

C --> D[AI Prompt Engine<br>LLM Analysis]

D --> E[Incident Classification]

E --> F[Root Cause Suggestions]

F --> G[Operational Decision Support]
```

---

# Project Modules

## 1. AI Helpdesk Automation

Location:

`ai-helpdesk-automation`

This module demonstrates how AI can assist IT helpdesk teams by:

- Categorizing support tickets
- Summarizing recurring issues
- Suggesting troubleshooting steps

Components included:

- Ticket dataset
- Python automation script
- AI prompt library

---

## 2. AI Network Incident Analysis

Location:

`ai-network-incident-analysis`

This module demonstrates how AI can assist Network Operations teams by analyzing infrastructure alerts.

Capabilities demonstrated:

- Incident classification
- Infrastructure alert analysis
- Root cause suggestions
- Troubleshooting recommendations

Components included:

- Network alert dataset
- Python incident summary script
- AI analysis prompts

---

# Example Workflow

Monitoring Systems  
↓  
Alert or Ticket Export  
↓  
Automation Script Processing  
↓  
AI Analysis  
↓  
Operational Summary Report

---
## AI Operations Workflow Architecture

The diagram below illustrates how operational data flows through automation scripts and AI analysis to support IT operations teams.

```mermaid
flowchart TD
A[Monitoring Systems - Helpdesk / Network / Cloud] --> B[Operational Data Export - CSV Logs Metrics]
B --> C[Automation Processing Layer - Python Analysis Scripts]
C --> D[AI Prompt Engine - LLM Analysis]
D --> E[Incident Classification]
E --> F[Root Cause Suggestions]
F --> G[Operational Summary Report - Engineer Decision Support]

```

## How the Workflow Works

1. **Monitoring Systems**  
Infrastructure monitoring tools generate alerts from helpdesk systems, network devices, and cloud platforms.

2. **Operational Data Export**  
Alerts and events are exported into structured formats such as CSV files, logs, or monitoring metrics.

3. **Automation Processing Layer**  
Python scripts analyze operational data to identify patterns, summarize incidents, and categorize events.

4. **AI Prompt Engine**  
A learner may separately evaluate a fictional report with an approved AI tool and the supplied prompts. The inspected report generators do not call an AI model.

5. **Incident Classification**  
The example scripts count existing category labels in the CSV data; they do not infer new incident classes.

6. **Root Cause Suggestions**  
Root-cause suggestions are a proposed, separately reviewed AI exercise; the reporting scripts do not generate or verify them.

7. **Operational Summary Report**  
Engineers receive a summarized report that supports decision-making and incident response.

---

## Running the Example Scripts

The modules in this repository include simple Python scripts that demonstrate how operational data can be analyzed and summarized.

### Network Incident Analysis Example

Navigate to the network analysis module:

```
cd ai-network-incident-analysis/scripts
```

Run the incident report generator:

```
python generate_incident_report.py
```

Example output:

```
AI-Style Incident Report
========================

Total alerts analyzed: 5
Most common alert type: latency
Most frequent severity level: high
```

---

### Helpdesk Automation Example

Navigate to the helpdesk module:

```
cd ai-helpdesk-automation/scripts
```

Run the helpdesk report generator:

```
python generate_helpdesk_report.py
```

Example output:

```
AI Helpdesk Operational Report
==============================

Total tickets analyzed: 8
Most common issue category: network access
Most frequent priority level: medium
```

---

## Operational Value

Potential outcomes to evaluate in a separately authorized pilot include:

- Reduce mean time to resolution (MTTR)
- Improve incident classification accuracy
- Identify recurring infrastructure problems
- Provide engineers with faster troubleshooting insights

---
---

## Running the Example Scripts

### Run the Full AI Operations Demo

The root entry point `run_ai_operations_demo.py` invokes the two report scripts. Those scripts use relative data paths, so the combined runner requires a separate working-directory fix before it can be recommended from the repository root. Use the individual module commands above. No runner behavior is changed by this documentation update.

### Network Incident Analysis Example

Use the first network example above; run from `ai-network-incident-analysis/scripts`. All five alert types occur once in the supplied fixture. The script selects the first tied value, `latency`; it does not establish a dominant alert pattern.

### Helpdesk Automation Example

Use the first helpdesk example above; run from `ai-helpdesk-automation/scripts`. Count existing labels and compare them with the fictional input.

## License

This project is licensed under the MIT License.


## Learning evidence and boundaries

Use fictional information only. Never substitute employer, client, patient, student or production records, credentials, internal configurations or nonpublic metrics. Public AI tools are not approved destinations for confidential information. Any optional external AI processing requires separate review of provider settings and terms.

**Exercise:** Explain one count in the report, identify one limitation, propose two hypotheses and state what evidence would be needed to distinguish them. If you use AI, record its errors and your verification steps. Produce an original one-page operational brief with actual observations, assumptions, proposed measures and limitations. No MTTR reduction or classification improvement has been measured by these examples.

- [Technology Fluency](https://jdmc-services.github.io/technology-fluency-30-days/)
- [Portfolio evidence guide](https://jdmc-services.github.io/technology-fluency-30-days/guides/portfolio.html)

This is independent educational work; it does not represent a Mission-Critical Healthcare Environment or a Regional Technical College.
