# Agents

## 1. Overview

The Fiduciary Corporate Shield relies on a stack of specialized agents that collaborate to provide fiduciary oversight.[web:9][web:7]  
This page describes each major agent type, its responsibilities, and how it interacts with other components.  

## 2. Core Fiduciary Agent

The Core Fiduciary Agent is the central reasoning component.[web:9][web:8]  

Responsibilities:

- Interpret proposed corporate actions (e.g., investments, policy changes, transactions).  
- Coordinate with other agents (data, compliance, simulation) to gather relevant evidence.  
- Produce recommendations, risk assessments, and explanations suitable for human decision-makers.[web:9][web:8]  

It is typically backed by an LLM running on the Model & Compute Layer.  

## 3. Data Acquisition Agents

Data Acquisition Agents gather information needed for fiduciary analysis.[web:4][web:9]  

Sources include:

- Internal data: financials, HR data, operational metrics.  
- External data: market feeds, regulatory publications, news, web-scale data via Bright Data-style infrastructures.[web:4]  

These agents are responsible for:

- Implementing connectors and parsers.  
- Ensuring data quality, freshness, and traceability.  
- Providing structured data objects to other agents.[web:4][web:9]  

## 4. Compliance & Governance Agents

Compliance & Governance Agents encode legal, regulatory, and internal policy rules.[web:8][web:9]  

Roles:

- Map textual regulations into machine-readable rules and constraints.  
- Perform checks to determine whether proposed actions comply with these rules.  
- Flag violations, required approvals, or mitigation steps.[web:8][web:9]  

They may be implemented using rule engines, policy DSLs, or hybrid LLM+rules approaches.  

## 5. Simulation & Evaluation Agents

Simulation & Evaluation Agents run “what-if” scenarios and stress tests using models hosted on the compute layer.[web:9][web:11]  

Capabilities:

- Forecast outcomes under different scenarios (e.g., macroeconomic changes, policy shifts).  
- Compare alternative decisions using evaluation metrics inspired by agent platforms.[web:7][web:9]  
- Provide qualitative narratives and quantitative risk metrics for boards and executives.  

## 6. Future Agent Types

Potential future agents include:

- Stakeholder Agents representing specific groups (employees, customers, regulators).  
- ESG Agents focused on environmental, social, and governance metrics.  
- Meta-Evaluation Agents that monitor agent performance and suggest improvements.[web:4][web:8]  