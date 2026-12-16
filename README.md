# ZenithPay Privacy Compliance Set

A full data protection and AI governance programme for a fictional fintech group operating in Ireland, the UK and Nigeria. Ten documents build the programme, the way an in-house privacy lead or outsourced DPO would build them. Two more test it: a reply to the regulator after a breach, and an internal audit of the AI management system. Seven accountability records then show the programme running: the evidence a regulator asks for when it says "show me". All nineteen describe the same company, systems and data flows.

ZenithPay is the same company as in my [AI System Inventory and Classification Engine](https://github.com/adaezeua-privacyaicompliancelawyer/ai_system_inventory_classification). There I inventoried its AI systems; here I build its privacy programme around them.

## The documents

| | Document | What it shows |
|---|---|---|
| 01 | [Group Company Profile](./01-ZenithPay-Group-Company-Profile.pdf) | The facts every other document relies on: group structure, products, where data is held, vendors, regulators |
| 02 | [Record of Processing Activities](./02-Record-of-Processing-Activities.xlsx) | 19 controller and 3 processor activities, with lawful bases under the GDPR, UK GDPR and NDPA side by side |
| 03 | [DPIA: ZenithCredit Pilot in Ireland](./03-DPIA-ZenithCredit-Ireland-Pilot.pdf) | AI credit scoring of Irish sole traders: Art 22, the AI Act high-risk rules after the Digital Omnibus, a fundamental rights assessment and an 11-item risk register |
| 04 | [Data Processing Agreement: VerifyStack](./04-Data-Processing-Agreement-VerifyStack.pdf) | An Art 28 agreement with a US biometric KYC vendor, with a note on the seven points negotiated away from the vendor's standard terms |
| 05 | [International Transfer Map](./05-International-Transfer-Map.pdf) | 13 transfer routes across Ireland, the UK, Nigeria, Ghana, Kenya and the US, and the mechanism each relies on |
| 06 | [Data Subject Rights Procedure](./06-Data-Subject-Rights-Procedure.pdf) | Deadlines under three regimes and the hard cases: erasure against AML retention, tipping off, access requests in disputes |
| 07 | [Personal Data Breach Response Plan](./07-Personal-Data-Breach-Response-Plan.pdf) | Notification to the DPC, ICO and NDPC alongside DORA and other financial regulators, with a worked vendor breach |
| 08 | [Privacy Notice](./08-Privacy-Notice.pdf) | Written for customers to actually read |
| 09 | [Data Protection Policy and Retention Schedule](./09-Data-Protection-Policy-and-Retention-Schedule.pdf) | Internal rules for staff, and retention periods traced back to the record of processing |
| 10 | [Acceptable Use of AI Policy](./10-Acceptable-Use-of-AI-Policy.pdf) | Rules for staff using AI tools, and the approval route for AI systems the business relies on |

## After the set: the regulator and the auditor

| | Document | What it shows |
|---|---|---|
| 11 | [Response to the DPC: VerifyStack Incident](./11-Response-to-the-DPC-VerifyStack-Incident.pdf) | The breach rehearsed in document 07 happens. ZenithPay answers a section 132 information notice, with a privileged internal note on what to concede, what to defend and how the Art 83(2) factors fall |
| 12 | [ISO 42001 Internal Audit Report](./12-ISO-42001-Internal-Audit-Report.pdf) | An internal audit of the AI management system against ISO/IEC 42001:2023 before certification. It finds two major nonconformities, including in the work above |

## Accountability records: showing the programme works

Art 5(2) GDPR requires a controller to demonstrate compliance, not just claim it. These seven records are that evidence, kept as at 30 June 2027, the date of the audit. They are written as working records kept by different owners, and they show problems being found and fixed as well as things going right.

| | Record | What it shows |
|---|---|---|
| 13 | [Processor and Third-Party Register](./13-Processor-and-Third-Party-Register.xlsx) | Every processor with its contract, transfer route, assurance and review date, plus the parties that are controllers in their own right and why. Tracks the supplier reassessments promised to the DPC |
| 14 | [Legitimate Interests Assessments](./14-Legitimate-Interests-Assessments.pdf) | The three-part test for every activity relying on Art 6(1)(f). Three pass only with conditions or a change to the data; the attrition model fails |
| 15 | [Personal Data Breach Register](./15-Personal-Data-Breach-Register.xlsx) | Seven breaches over 18 months, most of them small and unreported, each with the reasons for the notification decision under the GDPR, UK GDPR and NDPA, and the DORA and other clocks run alongside |
| 16 | [Training Plan and Record](./16-Training-Plan-and-Record.xlsx) | Role-based training tied to specific risks in the other documents, and completion with the gaps the audit found |
| 17 | [DPO Advice and Decision Log](./17-DPO-Advice-and-Decision-Log.xlsx) | Twelve matters, including advice not followed with a named risk owner, and a case where the DPO was consulted too late |
| 18 | [DPO Terms of Reference](./18-DPO-Terms-of-Reference.pdf) | Tasks, independence, reporting and conflicts of interest for the three DPOs, under Arts 37 to 39 and the NDPA |
| 19 | [Policy Attestation and Compliance Monitoring](./19-Policy-Attestation-and-Compliance-Monitoring.xlsx) | Whether staff have read the policies, and ten tests of whether key controls work in practice, two of which failed |

## Judgment calls worth discussing

- **The AI Act may not apply to the credit model at launch.** The Digital Omnibus (Regulation (EU) 2026/1744) moved the Annex III high-risk rules to 2 December 2027, and amended Art 111(2) so that systems already in use are caught only after a significant design change. The DPIA recommends building to the rules anyway, because retraining on Irish data will likely be that change.
- **The model was trained on Nigerian merchants.** Using it on Irish applicants without testing is the biggest risk in the DPIA. The answer is three months in shadow mode before it decides anything.
- **"The model only produces a score" is not a way out of Art 22.** SCHUFA (C-634/21) closed that door.
- **Remittance transfers rely on SCCs and the IDTA, not the Art 49 contract derogation,** because the transfers are regular, not occasional.
- **Nigerian outbound transfers are marked as pending NDPC approval.** This follows the reasoning in my [EU-Nigeria Data Corridor note](https://github.com/adaezeua-privacyaicompliancelawyer/eu-nigeria-data-corridor).
- **The vendor may not train its models on our customers' biometric data.** For that use it would be a controller, and no Art 9 condition covers it.
- **Concede what the regulator will find anyway.** The DPC response admits two failings, with fixes already in place, to protect credibility on the points it defends.
- **Training a model on personal data is a use.** The audit's biggest finding is that the attrition model was trained on employee data before any impact assessment, because the trigger was set at deployment.
- **Most breaches are small, and most are not reported.** The breach register's value is in the reasons recorded for not notifying, which is what a regulator tests.
- **The DPO advises; the business decides and owns the risk.** Where the DPO's advice was not followed, the log names who accepted the risk and why. The DPO never signs a risk acceptance.
- **Legitimate interests is weak in employment.** The attrition model fails its assessment because staff cannot freely object to their employer.

## Basis

The company, people, vendors and figures are invented. The law is real and current at December 2026: the GDPR and Irish Data Protection Act 2018, the UK GDPR as amended by the Data (Use and Access) Act 2025, the Nigeria Data Protection Act 2023 and GAID 2025, the EU AI Act as amended by the Digital Omnibus, DORA, and the AML laws of all three countries. Editable versions of every document are kept in Google Docs.

## Let's talk

If you would have made any of these calls differently, or graded any of the audit findings another way, I'd like to hear it. Reach me on [LinkedIn](https://www.linkedin.com/in/adaeze-udebuana-cipp-e-aigp-b4099316a).

Adaeze Ann Udebuana, Barrister-at-Law (Nigeria), CIPP/E, AIGP
