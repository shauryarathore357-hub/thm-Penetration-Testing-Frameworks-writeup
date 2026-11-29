# Penetration Testing Frameworks — TryHackMe Walkthrough

**Room:** [Penetration Testing Frameworks](https://tryhackme.com/room/penetrationtestingframeworks) · Jr Penetration Tester → Penetration Testing Foundations
**Type:** Conceptual room with an interactive "framework scenarios" site for the flag
**Objective:** Understand why pentesters use frameworks, survey the major ones (OSSTMM, WSTG, NIST SP 800-115, PTES, ISSAF, MITRE ATT&CK, and others), and learn which to pick for a given engagement

![Room banner](images/01-room-banner.png)

A framework gives an engagement structure, repeatability and defensibility. This room covers what each major framework is for and, just as importantly, how to choose between them. Answers and reasoning are below.

---

## 1. Why Use a Framework?

![Why use frameworks](images/02-why-use-frameworks.png)

| Scenario | Answer | Why |
|---|---|---|
| A tester runs several tools, skips network mapping and doesn't document scope. Which framework benefit would have prevented it? | **Thoroughness** | Frameworks define every step to cover (including mapping and scoping) so nothing is skipped |
| A healthcare client must demonstrate HIPAA compliance. Which benefit matters most beyond finding vulnerabilities? | **Compliance** | A recognised framework gives auditable, standards-aligned evidence of testing |

---

## 2. OSSTMM

The Open Source Security Testing Methodology Manual is measurement-driven.

![OSSTMM](images/03-osstmm.png)

| Question | Answer | Why |
|---|---|---|
| OSSTMM metric quantifying the balance between attack surface and controls | **Risk Assessment Values (RAVs)** | RAVs express how exposed a target is relative to the controls protecting it |
| After completing **Induction** and **Interaction**, which phase comes next? | **Inquiry** | OSSTMM phases run Induction → Interaction → Inquiry → Intervention; Inquiry investigates the information and findings gathered so far |

---

## 3. OWASP WSTG

The Web Security Testing Guide is the reference for web application testing.

![WSTG](images/04-wstg.png)

| Question | Answer | Why |
|---|---|---|
| Identifier for input-validation test cases | **WSTG-INPV** | WSTG groups tests by category prefix, e.g. `WSTG-INPV` for input validation |
| Feature just coded, being checked against WSTG before deployment: which SDLC-aligned phase? | **3** | The pre-deployment testing phase of the WSTG's SDLC mapping |

---

## 4. NIST SP 800-115

NIST's technical guide to security testing and assessment.

![NIST SP 800-115](images/05-nist-sp-800-115.png)

| Question | Answer | Why |
|---|---|---|
| In the Execution phase, a scanner flags 15 potential issues. Before exploiting, which technique category applies? | **Target vulnerability validation** | Scanner output must be confirmed (validated) before exploitation to weed out false positives |

---

## 5. PTES

The Penetration Testing Execution Standard defines seven phases.

![PTES](images/06-ptes.png)

| Question | Answer | Why |
|---|---|---|
| PTES phase covering scope, rules of engagement and legal authorisation | **1** | Phase 1, Pre-engagement Interactions, comes before any testing begins |

---

## 6. ISSAF

The Information Systems Security Assessment Framework is a detailed, structured assessment model.

![ISSAF](images/07-issaf.png)

| Question | Answer | Why |
|---|---|---|
| Ninth and final step of ISSAF's assessment model | **Covering tracks** | The model starts with information gathering and ends with covering tracks |

---

## 7. MITRE ATT&CK

A knowledge base of real-world adversary behaviour.

![MITRE ATT&CK](images/08-mitre-attack.png)

| Question | Answer | Why |
|---|---|---|
| What do the matrix columns represent? | **Tactics** | The adversary's goal at each stage (e.g. Initial Access) |
| What do the rows within each column represent? | **Techniques** | The specific methods used to achieve that tactic |
| Exploiting an unpatched vulnerability in a public-facing application: which technique ID? | **T1190** | *Exploit Public-Facing Application* |

---

## 8. Choosing the Right Framework

The final tasks present scenarios where the skill is matching the engagement to the framework.

![Choosing frameworks](images/09-choosing-frameworks.png)

| Scenario | Answer |
|---|---|
| European online retailer processing card payments | **PCI DSS Penetration Testing Guidelines** |
| iOS banking app: local credential storage and backend API communication | **OWASP Mobile Application Security Testing Guide** |
| Controls assessment of a client's AWS infrastructure (not a pentest) | **CSA Cloud Control Matrix** |

![Framework selection](images/10-framework-selection.png)

| Scenario | Answer |
|---|---|
| U.S. federal agency, internal network, document review plus active testing | **NIST SP 800-115** |
| E-commerce firm: web testing, mobile testing, payment card regulation (acronyms, in order) | **WSTG, MASTG, PCI DSS** |

---

## 9. Final Task — Flag

The last task is an interactive site. You work through three scenarios (UK Retail Bank, Regional Hospital, Fintech Mobile), choosing the right framework for each. On completion the page awards a **FIELD-READY** stamp and displays the flag.

![Site flag](images/11-site-flag.png)

![Flag submitted](images/12-flag-submitted.png)

```
THM{████████████████████}
```

*(Flag redacted — complete the scenarios on the site to obtain it.)*

---

## Summary

| Framework | Best for |
|---|---|
| OSSTMM | Measurable, metrics-based security testing (RAVs) |
| OWASP WSTG | Web application testing |
| OWASP MASTG | Mobile application testing |
| NIST SP 800-115 | Federal/government-aligned assessments (document review + active testing) |
| PTES | End-to-end pentest lifecycle, from pre-engagement to reporting |
| ISSAF | Structured, step-by-step assessment model |
| MITRE ATT&CK | Classifying adversary tactics and techniques |
| PCI DSS Guidelines | Cardholder-data environments |
| CSA Cloud Control Matrix | Cloud controls assessment |

**Key takeaway:** no single framework fits every engagement. Pick by the target (web, mobile, cloud), the client's regulatory context (HIPAA, PCI DSS, federal), and whether the goal is a pentest or a controls assessment.

---
*Room: [TryHackMe — Penetration Testing Frameworks](https://tryhackme.com/room/penetrationtestingframeworks)*
