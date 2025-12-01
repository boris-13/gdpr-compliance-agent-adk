# 🛡️ Enterprise Compliance Assistant: AI-Powered GDPR Audit Agent

## Project Overview

[cite_start]This project implements an **AI-powered Enterprise Compliance Assistant** designed to perform a semi-automated "first-pass" audit of corporate policy documents for regulatory risks, focusing on **GDPR**[cite: 7]. [cite_start]Built on the **Google AI Agents Development Kit (ADK)** and **Gemini** [cite: 18, 19][cite_start], the solution automates the initial, time-consuming review process, allowing human experts to focus their efforts where the risk is highest[cite: 83].

### Problem Statement
[cite_start]Manual compliance review of regulatory documents (policies, agreements) is unscalable and prone to error. [cite_start]This project creates a **repeatable, automated "first pass" audit** that flags likely risks and generates a structured report[cite: 15, 16].

### Key Value
* [cite_start]**Structured Output:** Generates a **JSON-like report** [cite: 21, 84] that is easily integrable with issue trackers and dashboards.
* [cite_start]**Transparent Architecture:** The multi-agent design using ADK is highly **auditable and extensible**[cite: 50, 86].

---

## 🤖 Architecture: A Multi-Agent Pipeline

[cite_start]The system is orchestrated by a **`SequentialAgent`** [cite: 30] [cite_start]called the **`ComplianceAuditPipeline`**, which coordinates the following agents:

1.  [cite_start]**Compliance Analyzer Agent:** Calls a custom tool (`detect_gdpr_issues`) to flag initial risk patterns (e.g., missing retention)[cite: 24, 56].
2.  [cite_start]**Policy Context Agent:** Uses the **`Google Search`** tool to fetch and summarize high-level explanations of relevant GDPR concepts[cite: 26, 61].
3.  [cite_start]**Report Agent:** Generates a **structured JSON report** [cite: 28] [cite_start]and a human-readable **executive summary**[cite: 21, 68].

[cite_start]The entire process uses **Gemini-based `GoogleLLM` models** [cite: 73] [cite_start]and **`Runner`** with **`InMemorySessionService`** for session continuity[cite: 74].

---

## 🔧 Technologies Used

* [cite_start]**Core Framework:** Google AI Agents Development Kit (ADK)[cite: 18, 34].
* [cite_start]**Model:** Gemini-based `GoogleLLM`[cite: 73].
* [cite_start]**Tools:** Custom Python functions (`detect_gdpr_issues`, `build_structured_report`) and `Google Search`[cite: 41, 91].
* [cite_start]**Key ADK Components:** `LlmAgent`, `SequentialAgent`, `LoopAgent`, `Runner`, and `LoggingPlugin`[cite: 120, 124].

---

## 💡 Extending the Project

Future enhancements include:
* [cite_start]Adding support for new frameworks (e.g., ISO 27001, SOC 2)[cite: 88].
* [cite_start]Implementing the **Agent-to-Agent (A2A)** protocol for seamless deployment and service consumption[cite: 48, 77].
* [cite_start]Replacing `InMemorySessionService` with a persistent session backend for production[cite: 74].