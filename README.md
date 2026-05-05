## Data Governance & Compliance Assessment

**Position:** Data Protection Officer 
**Assessment Type:** Data Protection & Privacy Case Study  
**Expected Time Commitment:** 48 hours  
**Submission Format:** Written response (maximum 8 pages) + supporting appendices

---

## Our Mission

At Annex Technologies, we believe data governance is not just a compliance requirement, it's a competitive advantage. We're building a culture where privacy, security, and ethical data use are embedded in every decision. We're seeking a Data Protection Officer who can navigate complex regulations, anticipate risks, and help us build trust with our customers and regulators across Africa.

---

## Case Study Scenario

### Company Profile: Company BRill Solutions,Baringo

A fast-growing digital services company operating in East Africa, providing:

- **Payroll & HR Management Tools** — employee data processing, payroll administration
- **Data Analytics Solutions for SMEs** — business intelligence, reporting tools

### Current Data Landscape

| Data Category | Data Type & Source | Storage Location | Current Purpose | Volume |
|---------------|-------------------|------------------|-----------------|--------|
| **Employment Data** | Employee payroll, tax ID, salary, bank details | Cloud database (EU data center region) | Payroll processing and compliance | ~100K active employee records |
| **Financial Data** | Billing records, invoice data, transaction details | On-premise server (company office) | Internal billing and compliance | ~10K transactions/month |

### Regulatory Environment

The company currently operates under:
- **Kenya Data Protection Act (2019)** — primary framework
- Limited GDPR compliance (serving some European partners informally)
- Evolving regulatory landscape across East Africa

### Expansion Plans (Next 12 Months)

Company plans to:

1. **Enter Healthcare Sector**
   - Partner with healthcare providers to process patient data
   - Handle sensitive health information (diagnoses, treatment records, lab results)
   - Subject to Kenya Health Act, emerging healthcare data regulations

2. **Serve EU-Based Clients**
   - Expand recruitment services to European companies
   - Process EU citizen data
   - Subject to full GDPR compliance requirements

3. **Implement AI-Powered Solutions**
   - Deploy machine learning for candidate screening and profiling
   - Automated hiring recommendations
   - Risk of algorithmic bias and discrimination

---

## Your Assessment

You have been hired as Data Protection Officer. Your task is to assess the company's current data protection posture, identify risks, and develop a practical compliance framework for the expansion plans.

Your response should be comprehensive yet actionable, something a CEO and technical leadership could understand and implement.

---

## Part 1: Data Protection Risk Assessment

**Objective:** Identify and analyze the organization's top data protection risks.

### Requirements

Identify and thoroughly document **the top 5 data protection risks** in Company's current setup and planned expansions.

For **each risk**, provide:

#### Risk Description
- **Clear, specific statement** of the vulnerability or gap
- What data is affected?
- Who or what is the threat actor or threat vector?
- What could go wrong if this risk materializes?

#### Applicable Regulations
- Which laws or frameworks apply?
  - Kenya Data Protection Act 2019
  - GDPR (if EU data involved)
  - Kenya Health Act (if healthcare data)
  - Other relevant regulations
- Specific articles/sections violated

#### Potential Impact
- **Legal Risk:** What penalties could apply? (fines, enforcement actions)
- **Financial Risk:** Estimated cost to the company (breach investigation, remediation, fines, liability)
- **Reputational Risk:** How would this harm the company's brand and customer trust?
- **Operational Risk:** Business disruption, loss of clients, regulatory suspension

#### Current Mitigation & Gap
- What (if anything) is the company doing now?
- What is missing?

### Example Structure

> **Risk #1: Unencrypted Recruitment Data in Google Drive**
> 
> **Description:** Job applicant data including CVs and government ID documents are stored in shared Google Drive folders with weak access controls. Data is not encrypted at rest. Multiple employees have broad access without purpose limitation.
> 
> **Regulations:** Kenya Data Protection Act, Sec. 54 (security of personal data); GDPR Article 32 (data security) for EU applicants
> 
> **Impact:**
> - **Legal:** Breach of statutory security obligation; potential DPA enforcement action and penalties up to 5M KES
> - **Financial:** Cost of breach response + notification + potential credit monitoring; loss of client contracts
> - **Reputational:** News of data breach undermines trust with candidates and client companies
> - **Operational:** Candidate data could be accessed by competitors; loss of competitive advantage in recruitment
> 
> **Current Gaps:** No encryption; no access logging; no data retention policy

---

## Part 2: Data Protection Compliance Roadmap

**Objective:** Design a practical, phased compliance plan for the next 90 days.

### Requirements

Develop a **90-day Data Protection Compliance Roadmap** that addresses immediate gaps and prepares the company for expansion.

Your roadmap must include:

#### 2A. Key Policies & Documentation (4+ Required)

Identify and outline **at least 4 core policies** that must be created or updated:

For each policy, provide:
- **Policy Name**
- **Regulatory Driver** (what triggers this policy?)
- **Key Elements** (what must it cover?)
- **Owner** (who is responsible?)
- **Timeline** (when must it be complete?)

**Examples of policies to consider:**
- Data Protection Policy (overall framework)
- Data Retention & Deletion Policy
- Data Subject Access Request (DSAR) Procedure
- Incident Response & Breach Notification Plan
- Third-Party Processor Agreement Template
- Consent & Opt-Out Policy
- Employee Data Handling & Confidentiality Policy
- Vendor/Processor Data Protection Assessment
- International Data Transfer Policy (for GDPR compliance)

#### 2B. Technical & Organizational Controls

List **specific technical controls** required to protect data:

For each control, provide:
- **Control Name** (e.g., "End-to-End Encryption for Cloud Storage")
- **Purpose** (what risk does it mitigate?)
- **Implementation Details**
  - How will it work?
  - Which systems/data does it apply to?
  - Any limitations?
- **Timeline & Resource Requirements**
- **Verification** (how will you test/audit this control?)

**Examples of controls to consider:**
- Encryption at rest (database, cloud storage, backups)
- Encryption in transit (TLS/HTTPS)
- Access control & role-based permissions (RBAC)
- Multi-factor authentication (MFA)
- Audit logging & monitoring
- Data classification & tagging
- Automated data retention/deletion
- Anonymization/pseudonymization for analytics

#### 2C. Staff Training & Awareness Plan

Design a **data protection training program** for all staff:

- **Training Content**
  - What topics must be covered? (e.g., KDPA basics, GDPR principles, handling health data, AI ethics)
  - How will content differ by role? (e.g., HR team vs. IT vs. executives vs. developers)

- **Delivery Method**
  - Online modules? In-person workshops? Blended?
  - Frequency (initial + refresher schedule)

- **Measurement & Accountability**
  - How will you verify staff understanding?
  - Consequences for non-compliance?

- **Timeline**
  - When should training be completed?

#### 2D. Data Subject Access Request (DSAR) Process

Create a **simple, clear process flow** for handling DSAR requests:

Outline the steps from receipt to response:
1. **Receipt** — How are DSARs logged and tracked?
2. **Assessment** — How do you identify what data to return?
3. **Verification** — How do you verify the requestor's identity?
4. **Preparation** — How is data compiled and formatted?
5. **Review** — Legal/compliance review before response
6. **Response** — Delivery to data subject (typically within 30 days)
7. **Documentation** — Record-keeping for regulatory audit

Include:
- Timeline targets (e.g., 30-day statutory requirement)
- Responsible parties
- Response templates/formats
- Tracking mechanism
- Escalation path if issues arise

---

## Part 3: AI and Automated Decision-Making

**Objective:** Address data protection risks specific to the company's planned AI initiatives.

### Requirements

Company plans to deploy AI-powered candidate screening. Address the following:

#### 3A. Key Data Protection Risks

Identify and explain **3–5 specific data protection risks** associated with automated candidate profiling:

Examples to consider:
- **Algorithmic Bias & Discrimination**
  - Risk of discriminatory outcomes based on protected characteristics (gender, ethnicity, age, disability)
  - Legal exposure under employment law and data protection law

- **Lack of Human Oversight**
  - Automated decisions affecting candidates without human review
  - Inability to explain or appeal decisions

- **Insufficient Consent**
  - Candidates may not understand they're being profiled or scored
  - Inadequate consent for sensitive data processing

- **Data Minimization Violation**
  - AI systems may process more data than necessary
  - Training data may include sensitive information inappropriately

- **Lack of Transparency**
  - "Black box" models that cannot be explained to data subjects
  - Violation of "right to explanation" under GDPR Article 22

#### 3B. Fairness, Transparency & Accountability (FTA) Framework

Design a framework to ensure responsible AI deployment:

**Fairness:**
- How will Company H test for and mitigate bias?
- What fairness metrics will be tracked?
- How often will fairness audits be conducted?

**Transparency:**
- What information must be disclosed to candidates about the AI system?
  - Existence of automated decision-making?
  - How the system works?
  - What data it processes?
  - How to request human review?

- How should this be communicated? (e.g., in job postings, privacy notices, consent forms)

**Accountability:**
- Who is responsible for outcomes (Company H, the client company, the AI vendor)?
- How will decisions be documented and auditable?
- What escalation process exists for candidates who feel they were unfairly scored?

#### 3C. Consent & Opt-Out

Address consent requirements:

- **What consent is required?**
  - Explicit consent for AI profiling (GDPR requirement)?
  - Separate from general recruitment consent?
  - How will consent be obtained and documented?

- **Opt-Out Options:**
  - Can candidates opt out of AI screening?
  - What is the alternative process if they decline?
  - How is this communicated?

#### 3D. Technical Safeguards

Recommend **specific technical measures** for AI systems:

- Data minimization (only use necessary features)
- Regular bias audits
- Explainability tools (e.g., SHAP, LIME for model interpretation)
- Logging and traceability of all automated decisions
- Testing against protected characteristics

---

## Part 4: Incident Response & Data Breach Plan

**Objective:** Develop a practical response protocol for data breach scenarios.

### Requirements

Outline a **Data Breach Response Plan** covering the **first 24 hours** after discovery of a breach.

#### 4A. Immediate Containment (Hours 0–2)

What should happen immediately?

- **Detection & Confirmation**
  - Who identifies the breach?
  - How is it confirmed as a breach (vs. false alarm)?
  - Escalation path?

- **Containment Actions**
  - What systems are shut down or isolated?
  - Who has access to investigate?
  - Preservation of evidence (logs, copies)?

- **Notification of Incident Response Team**
  - Who must be notified immediately?
  - Communication method (email, phone, in-person)?
  - What information is conveyed?

#### 4B. Investigation & Assessment (Hours 2–6)

- **Scope & Impact Assessment**
  - What data was compromised?
  - How many individuals affected?
  - Severity level (low, medium, high, critical)?

- **Investigation Steps**
  - Root cause analysis (how did the breach occur?)
  - Timeline (when did it start? when was it discovered?)
  - Who had access?

#### 4C. Internal Escalation & Decision-Making (Hours 6–12)

- **Escalation Path**
  - CEO/Board notification?
  - Legal counsel engagement?
  - Insurance notification?

- **Regulatory Notification Decision**
  - Is this a reportable breach under KDPA or GDPR?
  - Notification timelines?
  - Information to include in regulatory notification?

- **Data Subject Notification**
  - Which individuals must be notified?
  - Notification method (email, phone, SMS)?
  - Content of notification (what to include)?
  - Timeline?

#### 4D. Communication & Stakeholder Management (Hours 12–24)

- **Internal Communication**
  - How do employees learn about the breach?
  - Talking points to prevent misinformation?

- **Customer & Client Communication**
  - Do affected clients need to know immediately?
  - What is the messaging?

- **Public/Media Response (if applicable)**
  - Who speaks publicly?
  - Initial messaging?

#### 4E. Documentation & Follow-Up

- **Record-Keeping**
  - What must be documented for regulators?
  - Evidence preservation?

- **Post-Incident Actions**
  - Root cause remediation?
  - Process improvements?
  - Lessons learned review?

---

## Submission Structure

Organize your submission as follows:

```
DPO_Assessment_<YourName>/
├── README.txt                          # Brief instructions/overview
├── main_response.pdf                   # Main assessment (max 8 pages)
├── appendix_a_policies.pdf            # Policy outlines/templates
├── appendix_b_dsar_process.pdf        # DSAR process flow (diagram + text)
├── appendix_c_incident_response.pdf   # Breach response timeline
└── appendix_d_optional_supporting.pdf # Any additional materials (risk register, training plan, etc.)
```

### File Submission Options

**Preferred:** Public GitHub repository or Google Drive folder with link

---

**Thank you for your interest in joining Annex Technologies. We look forward to reviewing your strategy**

*Annex Technologies Limited*  
*Talent Acquisition Team*
