# Agent Ops — Internal Automation Platform (Case Study)

> A technical overview of an internal automation platform I designed and built to streamline recurring retail data operations. This repository documents the architecture and engineering approach; it does not contain proprietary source code.

## Overview

Agent Ops is an automation platform that handles the full lifecycle of weekly retail data operations — extraction, processing, validation, and upload — across a large number of retail clients and marketplaces. It was designed to replace fragmented manual workflows with a modular, maintainable system.

**Impact:** Reduced manual data processing time by ~60% through end-to-end automation.

## The Problem

Recurring retail data operations involved repetitive manual steps across multiple platforms: logging into retailer portals, generating and downloading reports, cleaning and reformatting inconsistent data, validating it, and preparing it for upload. This was time-consuming, error-prone, and difficult to scale as the number of clients grew.

## Architecture

The platform is organized into four pillars:

### 1. Crawlers / RPA
Browser automation built with **Playwright** to handle report generation and extraction from retailer portals. Key engineering challenges solved:
- Multi-account session handling using ephemeral browser contexts
- Human-like interaction patterns to work reliably with anti-bot measures
- Timestamp-based report matching for reliable downloads

### 2. Data Processing
**Python** processors built with **pandas** and **OpenPyXL** that transform raw retailer reports into standardized, validated outputs. Each retailer has its own processing logic to handle format inconsistencies, date offsets, and column mapping.

### 3. Infrastructure
A **Slack-based operational interface** that lets non-technical users trigger workflows, check status, and receive results — without touching the codebase. Built on structured command parsing, with an architecture ready for LLM-powered command interpretation.

### 4. Intelligence (In Progress)
Integration of **LLM APIs** for AI-assisted error detection and natural-language command parsing, plus planned upload automation.

## Engineering Practices

- **Version control:** Modular codebase managed in Git
- **Logging:** Structured logging throughout all pipeline scripts to monitor execution, surface errors, and validate processing steps in production
- **Data validation:** Built-in validation layers to catch inconsistencies before data moves downstream
- **Error handling:** Systematic diagnosis of edge cases (e.g. tracing data integrity issues to their root cause across processing steps)

## Tech Stack

`Python` · `Playwright` · `pandas` · `OpenPyXL` · `SQL` · `AWS S3` · `Apache Airflow` · `REST APIs` · `LLM APIs` · `Slack` · `Git`

---

*This case study documents personal engineering work and architectural decisions. It contains no proprietary code, credentials, or client-identifying data.*
