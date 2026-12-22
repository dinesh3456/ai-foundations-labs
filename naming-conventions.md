---
title: Course naming conventions
permalink: naming-conventions.html
---

# Course naming conventions

Use these names in every lab and capstone, so that what you create in one activity is ready for the next. Replace `<team>` with your team name in lower case, for example `team3`.

| Item | Name | First created in | Used again in |
|---|---|---|---|
| Resource group | `rg-clientops-<team>` *(or the one your facilitator gives you)* | Module 1 lab | All labs and capstones |
| Foundry resource | `clientops-<team>-resource` | Module 1 lab | All labs and capstones |
| Foundry project | `clientops-<team>` | Module 1 lab | All labs and capstones |
| Model deployment | `gpt-5.4-mini` | Module 1 lab | All labs and capstones |
| Foundry IQ (Azure AI Search) resource | `clientops-<team>-search` | Module 2 Foundry IQ lab | Capstones 2, 4, 6 and the final capstone |
| Triage agent | `email-triage-agent` | Capstone 1 | Kept for later modules |
| Knowledge base | `client-x-knowledge`, with sources `client-x-policy` and `client-x-orders` | Capstone 2 | Capstones 4, 6 and the final capstone |
| Policy agent | `client-policy-agent` | Capstone 2 | Capstone 6 and the final capstone |
| Voice agent | `returns-voice-agent` | Capstone 4 | Final capstone |
| Case agent | `clientops-case-assistant` | Final capstone | |

The Microsoft labs also create practice agents and a practice knowledge base with their own names (`computing-historian`, `speech-agent`, `customer-support-agent`, `expenses-agent`, `expenses-documentation`). The capstones don't use them, so you can delete those items one by one if you want. Each lab's **Keep your resources** section says which items are safe to delete.

> **Important**: Never delete the project, the Foundry resource or the resource group during the course. Every lab and capstone ends with a list of what to keep. The steps to delete everything come at the end of the final capstone.

## Your course folder

Keep all your course work in one folder on your computer, with one subfolder for each capstone:

```text
AI Foundations Course
    Project details
        Project-Record-<team>.docx
    Capstone 1
        Capstone-1-Results-<YourName>-<team>.docx
    Capstone 2
        ...
```

Each capstone gives you a results file to download. Name it `Capstone-<number>-Results-<YourName>-<team>.docx`, for example `Capstone-1-Results-PriyaShah-team3.docx`, and fill it in yourself, even when your team shares a project.
