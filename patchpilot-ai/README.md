# PatchPilot AI

## Autonomous Vulnerability Risk Assessment & Remediation Platform

PatchPilot AI is an Agentic AI-powered cybersecurity platform designed to automate the vulnerability remediation lifecycle. The solution combines Generative AI, intelligent agents, and AMD GPU acceleration to analyze vulnerabilities, prioritize risks, orchestrate remediation workflows, validate outcomes, perform rollback operations, and maintain a complete audit trail.

The platform demonstrates how enterprise security operations can be transformed from manual, reactive processes into intelligent, automated, and scalable workflows.

---

# Problem Statement

Enterprise environments receive thousands of vulnerability alerts every month.

Current remediation processes typically require multiple teams to:

* Analyze vulnerabilities
* Assess business impact
* Prioritize remediation
* Schedule maintenance windows
* Deploy patches
* Validate deployments
* Execute rollback procedures
* Maintain compliance records

These activities are often manual, time-consuming, and error-prone.

As a result:

* Critical vulnerabilities remain exposed
* Operational costs increase
* Security risks grow
* Compliance challenges emerge

---

# Solution Overview

PatchPilot AI introduces a multi-agent architecture capable of automating key stages of vulnerability management.

The platform performs:

1. Vulnerability Analysis
2. Risk Assessment
3. AI-Powered Recommendations
4. Patch Deployment
5. Deployment Validation
6. Rollback Operations
7. Audit Logging
8. Executive Reporting

---

# Key Features

## AI Risk Analysis

Uses Large Language Models to generate:

* Risk level assessment
* Business impact analysis
* Patch recommendations
* Maintenance window suggestions
* Rollback strategies

---

## Autonomous Deployment

Deployment Agent automates remediation workflows by:

* Updating remediation status
* Tracking deployment activities
* Recording deployment history

---

## Validation Engine

Validation Agent verifies:

* Deployment success
* Remediation status
* Workflow completion

---

## Rollback Management

Rollback Agent provides:

* Controlled recovery actions
* Failure mitigation
* Audit-compliant rollback tracking

---

## Executive Reporting

Generates management-level visibility into:

* Vulnerability exposure
* Remediation progress
* Security posture
* Operational metrics

---

## Audit Trail

Every action is logged for:

* Governance
* Compliance
* Operational transparency
* Security reviews

---

# Architecture

```text
Vulnerability Inventory
          │
          ▼
   Risk Analysis Agent
          │
          ▼
  Prioritization Engine
          │
          ▼
   Deployment Agent
          │
          ▼
   Validation Agent
          │
    ┌─────┴─────┐
    ▼           ▼
Success     Rollback Agent
    │           │
    └─────┬─────┘
          ▼
      Audit Logs
          │
          ▼
 Executive Dashboard
```

---

# AI Architecture

PatchPilot AI uses an Agentic AI approach.

## Risk Agent

Responsible for:

* CVSS interpretation
* Business impact assessment
* Risk prioritization

---

## Deployment Agent

Responsible for:

* Patch deployment workflows
* Status updates
* Deployment records

---

## Validation Agent

Responsible for:

* Verification checks
* Remediation confirmation
* Validation logging

---

## Rollback Agent

Responsible for:

* Recovery actions
* Failure handling
* Rollback tracking

---

# Technology Stack

## AI Layer

* Qwen 3-8B
* Hugging Face Transformers
* Accelerate
* PyTorch

## GPU Acceleration

* AMD Instinct MI300X
* ROCm 7.2

## Application Layer

* Python 3.12
* Streamlit
* SQLAlchemy
* Pandas

## Database

* SQLite

---

# Why AMD MI300X

PatchPilot AI requires local execution of enterprise-scale Large Language Models.

AMD Instinct MI300X provides:

* 206 GB HBM3 Memory
* ROCm Acceleration
* High Throughput Inference
* Enterprise AI Readiness

Benefits:

* No external API dependency
* Improved data privacy
* Lower operational cost
* Faster inference
* Future scalability

---

# Model Information

## Primary Model

Qwen 3-8B

Used for:

* Risk analysis
* Business reasoning
* Recommendation generation
* Executive reporting

Approximate Model Size:

16.4 GB

---

# Database Schema

## Assets

Stores:

* Asset Name
* Operating System
* Business Criticality
* CVSS Score
* Severity
* Vulnerability
* Status

---

## Deployments

Stores:

* Deployment Activity
* Deployment Status
* Timestamp

---

## Validations

Stores:

* Validation Results
* Validation Status
* Timestamp

---

## Rollbacks

Stores:

* Rollback Events
* Rollback Reason
* Timestamp

---

# Project Structure

```text
patchpilot-ai/

├── agents/
│   ├── risk_agent.py
│   ├── deployment_agent.py
│   ├── validation_agent.py
│   └── rollback_agent.py
│
├── models/
│   └── qwen_loader.py
│
├── services/
│   ├── audit_service.py
│   ├── database_service.py
│   └── cve_service.py
│
├── pages/
│
├── dashboard.py
├── setup_database.py
├── requirements.txt
├── patchpilot.db
└── README.md
```

---

# Installation

## Create Environment

```bash
python -m venv venv
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Initialize Database

```bash
python setup_database.py
```

---

## Verify GPU

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

Expected Output:

```text
True
```

---

# Run Application

```bash
streamlit run dashboard.py
```

Default URL:

```text
http://localhost:8501
```

---

# Demo Flow

1. Open Dashboard
2. View Vulnerability Inventory
3. Select Critical Asset
4. Run AI Risk Analysis
5. Review AI Recommendations
6. Execute Deployment
7. Validate Deployment
8. Demonstrate Rollback
9. Review Audit Logs
10. Generate Executive Summary

---

# Business Impact

PatchPilot AI helps organizations:

* Reduce remediation effort
* Accelerate patch management
* Improve security posture
* Reduce operational risk
* Improve compliance readiness
* Enable autonomous security operations

---

# Future Roadmap

## Phase 1

Integrate with:

* Tenable
* Qualys
* Rapid7
* Microsoft Defender

---

## Phase 2

Real Infrastructure Deployment

* SSH
* Ansible
* WinRM
* SCCM

---

## Phase 3

Predictive Risk Intelligence

* Patch success prediction
* Failure forecasting
* Automated scheduling

---

## Phase 4

Autonomous Security Operations

* Self-healing infrastructure
* Continuous remediation
* Closed-loop security automation

---

# Contributors

Mohammad Shaban (AI Engineer)​

* Solution Architecture
* AI Integration
* Agent Development
* Backend Development
* Database Design
* Dashboard Development
* AMD ROCm Integration
* Testing & Deployment

Swati Baranwal (Research & Ideation)

* Research
* Ideation
* Testing Support
* Presentation Support

---

# Conclusion

PatchPilot AI demonstrates how Agentic AI, Large Language Models, and AMD accelerated computing can automate enterprise vulnerability remediation and provide a foundation for next-generation autonomous security operations.
