# OpenEMR Policy on the Use of Artificial Intelligence

## 1. Purpose

The OpenEMR Foundation, Inc. ("the Foundation") is the steward of the OpenEMR project. OpenEMR is free and open source software that each practice, clinic, or health system installs and operates for itself, directly or through a hosting or support provider of its choice. Clinicians and developers increasingly want to use artificial intelligence with the patient records they keep in OpenEMR, and they ask the project what it supports and what it permits.

This policy answers those questions. Its goals are to keep the use of AI a choice made by each organization that operates OpenEMR, to point that use toward interfaces that are authenticated, limited in scope, and logged, and to state plainly where responsibility lies. Nothing in this policy restricts any right granted by the GNU General Public License.

## 2. Scope and Definitions

This policy covers:

- AI features in the OpenEMR software and in modules distributed by the project;
- the connection of external AI tools to an OpenEMR installation;
- AI modules and services offered by third parties; and
- the use of AI tools in contributions to the project.

In this policy:

- **"AI service"** means any system that processes data using machine-learning models, including large language models, whether it runs outside the OpenEMR installation or within it.
- **"Operator"** means the organization that runs an OpenEMR installation and is responsible for the patient records in it.
- **"The project"** means the OpenEMR open source project stewarded by the Foundation, including its official releases and repositories.

## 3. AI Features Are Opt-In

**a. Off by default.** Any feature in the OpenEMR software, or in a module distributed by the project, that sends data to an AI service must be disabled by default. It may be enabled only by a deliberate act of the Operator's administrator.

**b. No patient data without that choice.** The software as released by the project must not transmit patient data to an AI service unless the Operator has enabled a feature that does so.

**c. Disclosure.** A feature that sends data to an AI service must state, where it is enabled, what categories of data it sends and to what service.

**d. No dependence.** The clinical, billing, and administrative functions of OpenEMR must remain usable with every AI feature disabled.

## 4. Connecting External AI Tools

**a. The supported interface.** The supported way to connect an external AI tool to OpenEMR is through its application programming interfaces: the standard REST API and the FHIR API, with SMART on FHIR and OAuth 2.0 authorization. These interfaces limit each client application to the scopes it has been granted, authenticate each request, and record access in the audit log.

**b. Who grants access.** Access is granted by the Operator, on the Operator's own installation. No registration with the Foundation, approval by the Foundation, or fee to the Foundation is required to build or use an integration. A hosting or support provider may have its own terms and charges.

**c. Protocol adapters.** Software that exposes the APIs to AI tools through another protocol, such as a Model Context Protocol (MCP) server, is an integration under this section. Any such software distributed by the project is subject to Section 3.

**d. Automated use of the interface.** The software license does not restrict an Operator from allowing an AI tool to operate the OpenEMR user interface by automated mouse and keyboard input. The project does not support or recommend this for patient records. It gives the tool everything the signed-in user can reach, without the per-application scopes and attribution that the APIs provide.

## 5. Responsibility of the Operator

The Foundation does not operate OpenEMR installations and is not a party to the relationship between an Operator and any AI service. Each Operator decides for itself whether and how to use AI, and is responsible for:

- compliance with the law that applies to it, including, in the United States, HIPAA and any required Business Associate Agreement with an AI service or its provider;
- the security and suitability of the AI service and of the environment in which it is used;
- the scopes and permissions it grants to any integration; and
- review, by an appropriately licensed clinician, of anything an AI service drafts or suggests before it affects patient care or becomes part of the record.

Clinical decisions remain the responsibility of the clinician.

## 6. Third-Party Modules and Services

Developers are free to build AI modules and integrations for OpenEMR, and Operators are free to install them or not. The Foundation welcomes this work. The project does not review, certify, or endorse third-party modules, integrations, or AI services, and the listing or discussion of one in the project's forum, wiki, or other channels is not an endorsement.

Statements that a module or service is "official," "certified," or approved by the Foundation are governed by the OpenEMR Trademark Usage Policy (trademark/TRADEMARK_POLICY.md) and require written permission under it.

## 7. Contributions Made With AI Tools

Contributions to the project that were written with the help of AI tools are welcome and receive the same review as any other contribution. The contributor is responsible for the contribution, including its correctness, its security, and the contributor's right to submit it under the project's license, and must follow the project's contribution guidelines, including any disclosure they require.

## 8. No Warranty and No Legal Advice

OpenEMR is provided without warranty, as stated in its license. This policy describes the project's practices and is not legal, regulatory, or clinical advice. It does not certify that any use of AI with OpenEMR complies with any law or standard.

## 9. Questions and Amendments

Questions about this policy may be raised in the community forum at community.open-emr.org. Security concerns should be reported through the project's security reporting process, not in the forum.

The Foundation may amend this policy by action of its Board of Directors. The current version maintained in the default branch of the Foundation's public governance repository at github.com/openemr/foundation-minutes (ai/AI_USE_POLICY.md) governs, and any policy pages at open-emr.org and the project wiki refer to that version.
