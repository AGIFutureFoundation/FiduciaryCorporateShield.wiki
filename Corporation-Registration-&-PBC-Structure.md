# Corporation Registration & PBC Structure

## 1. Overview

The Fiduciary Corporate Shield (FCS) needs a clear view of the corporation’s legal status before it can evaluate governance, fiduciary duties, and policy constraints.[web:19][web:21]  
This page explains how the corporation is registered, how Public Benefit Corporation (PBC) status works, and why that status matters for the agent stack.[web:19][web:20]  

## 2. Corporate Registration Status

A corporation’s registration status defines the legal form under which it operates, including whether it is a traditional for-profit company, a nonprofit, or a Public Benefit Corporation.[web:19][web:24]  
For FCS, registration status is a core governance input because it determines what duties directors and officers must balance when making decisions.[web:19][web:21]  

### 2.1 What FCS should record

FCS should store the following corporate registration fields:

- Legal entity name.
- State or jurisdiction of incorporation.
- Entity type.
- Registration date.
- Current active or inactive status.
- Whether the corporation has PBC status.
- The stated public benefit, if any.[web:19][web:20]

### 2.2 Why it matters

If the company is a standard corporation, FCS should treat shareholder value as the primary financial objective while still tracking legal and ethical constraints.[web:19]  
If the company is a PBC, FCS must also evaluate whether decisions support the stated public benefit and the interests of stakeholders materially affected by the company’s conduct.[web:19][web:21]  

## 3. What a PBC Is

A Public Benefit Corporation is a for-profit corporation that is legally required to balance profit with one or more public benefits named in its charter.[web:19][web:21]  
It is not a nonprofit, and it does not become tax-exempt simply because it has PBC status.[web:20][web:21]  

### 3.1 Core legal idea

PBC directors are required to consider three things together:

- The pecuniary interests of shareholders.
- The best interests of those materially affected by the corporation’s conduct.
- The specific public benefit or benefits listed in the certificate of incorporation.[web:19][web:21]

That legal structure gives the board room to support mission-driven decisions even when they do not maximize short-term shareholder value.[web:17][web:19]  

### 3.2 Legal status vs certification

PBC status is a legal corporate form, not a branding label or voluntary certification.[web:22]  
This is different from B Corp Certification, which evaluates performance rather than legal incorporation status.[web:22]  

## 4. How PBC Registration Works

PBC status is typically adopted either at formation or later through conversion of an existing corporation by amending the certificate of incorporation.[web:19]  
In many states, this conversion requires shareholder approval and specific charter language identifying the company’s public benefit purpose.[web:19][web:21]  

### 4.1 Formation stage

At formation, the company should declare:

- Its general business purpose.
- Its public benefit purpose.
- The jurisdiction where it is registered.[web:19][web:21]

### 4.2 Conversion stage

If an existing corporation converts into a PBC, the company usually amends its incorporation documents to reflect the new structure and purpose.[web:19]  
FCS should track both the original form and the converted form so that historical governance records remain auditable.[web:19]  

## 5. Board Duties Under PBC Status

A PBC board is not required to maximize shareholder value alone; it must balance shareholder interests, stakeholder impacts, and the stated public benefit.[web:19][web:21]  
That balance is the key difference FCS must recognize when it evaluates board decisions and recommends actions.[web:19]  

### 5.1 Decision evaluation

When FCS analyzes a proposal for a PBC, it should ask:

- Does this increase or protect shareholder value?
- Does it harm or help employees, customers, communities, or other affected groups?
- Does it advance the stated public benefit?
- Is the decision consistent with the charter and annual reporting obligations?[web:19][web:20][web:21]

### 5.2 Fiduciary shield logic

For a PBC, FCS should not flag every decision that sacrifices short-term profit if the decision supports the public benefit and is legally defensible.[web:17][web:19]  
Instead, it should assess whether the board has reasonably balanced the relevant interests and documented the rationale.[web:19][web:21]  

## 6. Annual Reporting Obligations

Most PBC regimes require periodic public benefit reports or benefit statements that explain how the corporation is performing against its mission.[web:19][web:20][web:21]  
These reports help ensure transparency and let stakeholders evaluate whether the corporation is actually living up to its chartered purpose.[web:19][web:20]  

### 6.1 Report content

FCS should track whether the company’s reports include:

- The objectives set by the board.
- The standards used to measure progress.
- Objective factual information about performance.
- An overall assessment of the company’s effectiveness in advancing its public benefit.[web:21]

### 6.2 Operational significance

If a report is overdue or missing, FCS should elevate that as a governance issue because it may indicate a compliance gap or loss of PBC standing in some jurisdictions.[web:20]  
The annual report is not just a formality; it is part of the legal accountability structure for the corporation.[web:20][web:21]  

## 7. How FCS Should Use PBC Data

FCS should treat PBC registration status as a policy gate for its agent workflows.[web:19]  
That means different decision paths may apply depending on whether the corporation is standard, a PBC, or another specialized entity form.[web:19][web:20]  

### 7.1 Suggested data model

Recommended FCS fields:

- `entity_type`
- `jurisdiction`
- `is_pbc`
- `public_benefit_statement`
- `charter_amendment_date`
- `annual_benefit_report_due_date`
- `annual_benefit_report_filed`
- `pbc_compliance_status`[web:19][web:20][web:21]

### 7.2 Suggested policy behavior

- If `is_pbc = false`, use ordinary governance rules.
- If `is_pbc = true`, apply stakeholder-balancing logic.
- If the annual report is missing, flag compliance risk.
- If the stated public benefit is unclear, require human review.[web:19][web:20][web:21]

## 8. Example Scenario

A PBC board decides to delay a highly profitable project because it would create material environmental harm and conflict with the company’s stated public benefit.[web:19][web:21]  
FCS should not automatically label that choice as value-destructive; instead, it should evaluate whether the board balanced the relevant interests and documented the mission-aligned rationale.[web:19][web:21]  

If the same decision were made by a standard corporation, FCS would apply a different governance lens and likely focus more heavily on financial justification and general legal risk.[web:19]  

## 9. Governance Implications

PBC status changes the operating logic of the fiduciary shield.[web:19][web:21]  
It tells FCS that corporate success is measured not only by profit but also by legally defined public purpose and stakeholder impact.[web:19]  

This matters for:

- Board recommendation scoring.
- Compliance checks.
- Risk analysis.
- Annual reporting workflows.
- Human review thresholds.[web:19][web:20][web:21]

## 10. Future Enhancements

Future versions of FCS should support jurisdiction-specific corporate logic, since PBC rules vary across states and legal systems.[web:19][web:20]  
The system should also generate board-ready summaries that explain how each decision aligns with the company’s registration status and public benefit obligations.[web:19][web:21]  

Potential additions:

- Jurisdiction templates.
- Charter parsing.
- Annual report reminders.
- PBC compliance dashboards.
- Stakeholder impact scoring.[web:19][web:20][web:21]