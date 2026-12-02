# Commission Implementing Decision C(2025) 618 final — CRA standardisation request (M/606)

> **Primary source. Official copy, complete (decision body + Annexes I and II).**
>
> - **Document:** Commission Implementing Decision of 3.2.2025 on a standardisation request to CEN, Cenelec and ETSI as regards products with digital elements in support of Regulation (EU) 2024/2847. Commonly cited as **M/606**. Only the English, French and German texts are authentic.
> - **Official record:** <https://ec.europa.eu/transparency/documents-register/detail?ref=C(2025)618&lang=en>
> - **Provenance:** the two official PDFs (`C(2025)618_0.pdf` — decision body, 9 pp., certified copy signed for the Secretary-General by Martine Deprez; `C(2025)618_1.pdf` — ANNEXES 1 to 2, 11 pp.) were retrieved from the transparency register by Denys on 2026-07-22 and supplied for transcription, after the register's file API returned HTTP 503 to automated requests.
> - **Conversion:** transcribed from the PDF text layer; running headers/footers dropped, Annex I rendered as tables. Wording unmodified; two typos in the original are marked *[sic]*.
> - **No checksum recorded** — the PDFs were supplied inline rather than as files on disk. If a hash is wanted, re-download from the register and record it then.
> - Legal text: © European Union, reuse under Commission Decision 2011/833/EU. Annotations in this file: CC BY 4.0, Hardware Compliance Knowledge Base.
>
> **This replaces an earlier partial copy** taken from a third-party mirror that held the decision body only. Annex I — the operative list of 41 standards and their deadlines — is now present.

## Why this document matters

The deadlines everyone cites for CRA harmonised standards are **not in the decision body**. Article 1(1) only requests standards "by the deadlines set out in that Annex." The dates live in the Annex I table below, and they are assigned per standard, not per tranche:

| Deadline | Entries | What |
|---|---|---|
| **30/08/2026** | 1 and 15 | The two core horizontal standards: the risk-based design/development framework, and vulnerability handling |
| **30/10/2026** | 16–41 | All vertical (product-specific) standards |
| **30/10/2027** | 2–14 | The remaining horizontal standards — one per CRA Annex I Part I requirement |

Counts: **41 standards total — 15 horizontal (entries 1–15) and 26 vertical (entries 16–41).** The frequently repeated "15 horizontal, 25 vertical" split is wrong.

Note the sequencing trap: the horizontal standard for a given requirement (entries 2–14) arrives a **year after** the verticals meant to implement it. Annex II §2.3 handles this by requiring verticals to align with entries 1 and 15 only, with convergence on entries 2–14 "through the regular process of review over time."

---

# COMMISSION IMPLEMENTING DECISION of 3.2.2025

on a standardisation request to the European Committee for Standardisation (CEN), the European Committee for Electrotechnical Standardisation (Cenelec) and the European Telecommunications Standards Institute (ETSI) as regards products with digital elements in support of Regulation (EU) 2024/2847 of the European Parliament and of the Council of 23 October 2024 on horizontal cybersecurity requirements for products with digital elements and amending Regulations (EU) No 168/2013 and (EU) 2019/1020 and Directive (EU) 2020/1828 (Cyber Resilience Act)

*(only the English, French and German texts are authentic)*

THE EUROPEAN COMMISSION,

Having regard to the Treaty on the Functioning of the European Union,

Having regard to Regulation (EU) No 1025/2012 of the European Parliament and of the Council of 25 October 2012 on European standardisation, amending Council Directives 89/686/EEC and 93/15/EEC and Directives 94/9/EC, 94/25/EC, 95/16/EC, 97/23/EC, 98/34/EC, 2004/22/EC, 2007/23/EC, 2009/23/EC and 2009/105/EC of the European Parliament and of the Council and repealing Council Decision 87/95/EEC and Decision No 1673/2006/EC of the European Parliament and of the Council, and in particular Article 10(1) thereof,

Whereas:

(1) Regulation (EU) 2024/2847 of the European Parliament and of the Council of 23 October 2024 on horizontal cybersecurity requirements for products with digital elements and amending Regulations (EU) No 168/2013 and (EU) 2019/1020 and Directive (EU) 2020/1828 (Cyber Resilience Act) lays down rules for the placing on the market of products with digital elements and essential requirements for their design, development and production to ensure security of those products throughout their life cycle. It also lays down essential requirements for the vulnerability handling processes put in place by manufacturers.

(2) Harmonised standards play an important role in facilitating the assessment of conformity with those requirements. Products with digital elements which are in conformity with harmonised standards, which translate those essential requirements into detailed technical specifications, should therefore be presumed in conformity with the Cyber Resilience Act.

(3) Annex I of the Cyber Resilience Act sets out the essential requirements the manufacturers have to demonstrate conformity with, in order to ensure that the products they place on the market are secure from a cybersecurity standpoint and that vulnerabilities are handled appropriately.

(4) The presumption of conformity provided by harmonised standards or parts thereof whose reference have been cited in the Official Journal of the European Union is particularly relevant for the products with digital elements listed in Annex III of the Cyber Resilience Act. In order to prepare the technical environment for the implementation of the Cyber Resilience Act it is necessary to develop harmonised European standards in the technical areas covered by that Regulation.

(5) The European standards requested in this Decision are based on discussions with relevant stakeholders, including the European Standardisation Organisations, the Annex III organisations, as well as business associations and manufacturers of products with digital elements.

(6) Taking into account the broad scope of the Cyber Resilience Act, a two-fold approach for developing the standards in response to this request is appropriate. On the one hand, a set of horizontal standards should provide a coherent generic framework, methodology and taxonomy that can be used to develop further product-specific standards responding to market needs. On the other hand, certain vertical standards are needed, notably as regards the products listed in Annex III of the Cyber Resilience Act, covering a specific set of risks appropriate to a particular intended purpose and reasonably foreseeable use.

(7) When considering the scope of products covered by the Cyber Resilience Act for the purposes of the development of horizontal harmonised standards, CEN, Cenelec and ETSI should, where appropriate, take into consideration that the essential requirements laid down in Annex I of the Cyber Resilience Act will apply to products with digital elements that are also in the scope of other legal acts. These include electronic health record systems, high-risk AI systems under the Regulation (EU) 2024/1689, machinery products under Directive 2006/42/EC of the European Parliament and of the Council and Regulation (EU) 2023/1230, or trusted chips under Regulation (EU) 2023/1781.

(8) CEN, Cenelec and ETSI should ensure good coordination among different technical committees working on the vertical harmonised standards. Consultations and other measures to ensure fair and diverse participation in the development of standards should especially target manufacturers of products with digital elements that are small and medium enterprises (SMEs). Where relevant, particular account should be given to the needs of the free and open source software community.

(9) In order to achieve a relevant coverage of intended uses and respective risks, the deliverables prepared in support of this request should be subject to public consultation to support the standards development work. Attention should be given to ensure the inclusion of European stakeholders in the standardisation process, in particular encouraging the participation of SMEs.

(10) Standards developed at international level by the International Organization for Standardisation (ISO) and the International Electrotechnical Commission (IEC) in relevant areas may be adopted as European standards by CEN and Cenelec on the basis of the Vienna and the Frankfurt agreements, as long as those international standards are fit for the legal provisions of the Cyber Resilience Act, match the objectives of the cybersecurity policy of the Union and are adequate for accessing the Union's single market. Standards developed by other international consortia may also be considered in the development of the European standards under this request, provided that (i) the legal requirements set out in Regulation (EU) No 1025/2012 are fully met in their development, and (ii) those technical specifications are freely accessible, performance-based and technology neutral.

(11) There is a large body of existing international standards that may be relevant to the scope of this request. Appropriate modes of cooperation between the European Standardisation Organisations, internal cooperation between technical committees, and cooperation with international standardisation organisations should therefore be established to benefit from possible synergies with existing or related European and international standards.

(12) The standards and standardisation deliverables to be developed in response to this request are of strategic importance for the Union. CEN, Cenelec and ETSI should ensure that European standards or European standardisation deliverables produced as a result of this request are in conformity with the legal framework of the Union and its objectives and values.

(13) There is a public interest to ensure the proper functioning of the European standardisation system. In order to ensure that the standardisation work subject to this request builds consensus amongst all interested parties, the utmost transparency should be ensured by CEN, Cenelec and ETSI. In particular, technical committee members should disclose in writing all interests, direct or indirect, that they represent or are associated with, including but not limited to professional interests and relationships.

(14) Furthermore, attention should be paid to ensure that the positions or tasks of coordinating and leading the relevant work are assigned to representatives of organisations established in the Union as well as other individuals that can effectively meet the Union's interests. CEN, Cenelec and ETSI should thus ensure appropriate safeguards for the execution of this standardisation request.

(15) In case of a ballot that would lead to a parallel development process under the Vienna or Frankfurt Agreements, CEN and Cenelec should inform the Commission. CEN and Cenelec should explain the possible impact of parallel standard development on the development of those standards. They should also explain what safeguards may be put in place to ensure those deliverables are in conformity with Union law, to safeguard European values and security interests and to respond to the specific needs stemming from Union legislation.

(16) In the case of standards that could be subject to a development process under the Vienna or Frankfurt Agreements, a CEN or Cenelec lead should be ensured. To ensure that, and in order to comply with this request, CEN and Cenelec should take all measures available to them to ensure that standards developed on the basis of this request are developed either as European standards or as international ISO or IEC standards with CEN or Cenelec lead.

(17) Given the sensitive nature of certain critical products, notably as identified in Annex IV of the Cyber Resilience Act, harmonised standards for those products under this request should be developed in a restricted setting with the participation of representatives of organisations established in the Union as well as other individuals that can effectively meet the Union interests. Furthermore, the European Commission reserves the right to request that any other deliverables also be developed in a restricted setting whenever the sensitive nature of the products could pose a risk to the security interests of the Union and its Member States.

(18) The Commission's Joint Research Centre together with the European Cybersecurity Agency (ENISA) have carried out a mapping of existing international and European standards relevant for the scope of the Cyber Resilience Act. That has been shared with the European Standardisation Organisations to initiate a discussion and carry out a detailed gap analysis. In this context, CEN, Cenelec and ETSI are encouraged to establish good working relationships with ENISA and the Joint Research Centre as part of the process of development of standards in response to this request.

(19) The essential cybersecurity requirements laid down in the Cyber Resilience Act are also meant to contribute to enhancing the protection of personal data and privacy of individuals. Synergies between data protection legislation and cybersecurity standardisation should be considered through cooperation with the European Data Protection Board (EDPB) established by Regulation (EU) 2016/679. CEN, Cenelec and ETSI are encouraged to establish good working relationships with the EDPB, as part of the process of standards development in response to this request.

(20) During the execution of a standardisation request, it may be necessary to adjust the scope of the request or the deadlines set therein. CEN, Cenelec and ETSI should therefore promptly report to the Commission if they consider that more time is required to draft the standards or the standardisation deliverables than what was initially foreseen, or that it is necessary to adapt the scope of the request, in order to allow the Commission to take appropriate action.

(21) CEN, Cenelec and ETSI have agreed to follow the Guidelines for the execution of standardisation requests (SWD(2015) 205 final of 27 October 2015).

(22) In order to ensure transparency and facilitate the execution of the requested standardisation activities CEN, Cenelec and ETSI should prepare a work programme and submit it to the Commission.

(23) In order to enable the Commission to better monitor the requested standardisation work, CEN, Cenelec and ETSI should provide the Commission with access to an overall project plan containing detailed information on the execution of the standardisation request and should report regularly on the execution of that request.

(24) The standards should include detailed technical specifications of the relevant cybersecurity requirements, with respect to the design, development and production of products with digital elements as well as to the processes for vulnerability handling. They should also indicate clearly the correspondence between technical specifications and the cybersecurity requirements they aim to cover. CEN, Cenelec and ETSI should ensure that the developed harmonised European standards are consistent with the EU legal framework.

(25) Without prejudice to needed improvements, CEN, Cenelec and ETSI should take into account, as appropriate, the standardisation work carried out in the context of Commission Implementing Decision (EU) 2023/2444, Regulation (EU) 2024/1689, and also forthcoming standardisation requests such as for Directive 2006/42/EC of the European Parliament and of the Council, and Regulation (EU) 2023/1230, in the preparation and development of the requested harmonised European standards. CEN, Cenelec and ETSI should also consider any other relevant on-going European standardisation activities related to other Union legislation, such as Regulation (EU) 2023/1781.

(26) The harmonised standards adopted in response to the standardisation request set out in this Decision may be subject to access to documents requests in accordance with Regulation (EC) 1049/2001 of the European Parliament and of the Council. In its judgement of 5 March 2024 (C-588/21 P), the Court recognised that there is an overriding public interest, within the meaning of Article 4(2) of Regulation (EU) 1049/2001, justifying the disclosure of harmonised standards.

(27) In accordance with Article 10(3) of Regulation (EU) No 1025/2012 each standardisation request is subject to acceptance by the relevant European standardisation organisation. It is therefore necessary to provide for the rules on validity of this request if it is not accepted by CEN, Cenelec and ETSI.

(28) In order to ensure legal certainty as to the validity of the request after its execution, it is appropriate to provide for a date of expiry of this Decision.

(29) The European standardisation organisations, the European stakeholders' organisations receiving Union financing and the Member States experts in the Multi-stakeholder Platform on ICT standardisation have been consulted.

(30) The measures provided for in this Decision are in accordance with the opinion of the Committee established by Article 22 of Regulation (EU) No 1025/2012.

HAS ADOPTED THIS DECISION:

### Article 1 — Requested standardisation activities

1. The European Committee for Standardisation (CEN), the European Committee for Electrotechnical Standardisation (Cenelec) and the European Telecommunications Standards Institute (ETSI) are requested to draft new or revise existing European standards, as listed in Annex I to this Decision, in support of the Cyber Resilience Act by the deadlines set out in that Annex.

2. European standards listed as entries 1 to 15 and 39 to 41 in Annex I shall be developed jointly or separately by CEN and Cenelec. European standards listed as entries 16 to 38 in Annex I shall be developed jointly by CEN, Cenelec and ETSI.

3. The European standards referred to in the first paragraph shall meet the requirements set out in Annex II.

4. CEN, Cenelec and ETSI shall provide the Commission with the titles of the requested European standards in all the official languages of the Union.

### Article 2 — Security Interests of the Union

1. CEN, Cenelec and ETSI shall take any measures deemed necessary to safeguard the security interests of the Union, and shall at all times ensure that a European Standardisation Organisation leads on the development process of the European standards carried out in support of the request referred to in Article 1. Specific positions and tasks involved in the coordination and lead drafting of relevant European standards to be developed under this Decision shall be assigned to representatives of organisations established in the Union as well as other individuals that can effectively meet the Union's interests.

2. In order to ensure transparency in the standards development activities under this Decision, technical committee members shall promptly and accurately disclose in writing all interests, direct or indirect, that they represent or are associated with, including but not limited to professional interests and relationships.

3. European standards listed as entries 39, 40 and 41 identified in Annex I shall be developed in a restricted setting with participation of representatives of organisations established in the Union as well as other individuals that can effectively meet the Union interests.

### Article 3 — Work programme

1. CEN, Cenelec and ETSI shall prepare a joint work programme indicating all the European standards listed in Annex I, the responsible technical bodies and a timetable for the execution of the requested standardisation activities in line with the deadlines set out in that Annex.

2. The draft work programme shall also indicate the actions to be undertaken to ensure effective participation of relevant stakeholders, including small and medium enterprises and civil society organisations and the open source community where relevant, in accordance with Article 5 of Regulation (EU) No 1025/2012.

3. The work programme shall include a description of all actions to be undertaken by CEN, Cenelec and ETSI to ensure that standards developed on the basis of this request are developed either as European standards or as international ISO or IEC standards with CEN or Cenelec lead.

4. CEN, Cenelec and ETSI shall submit the draft work programme to the Commission by [two months after the notification of this Decision by the Commission] and provide it with access to an overall project plan.

### Article 4 — Reporting

1. CEN, Cenelec and ETSI shall report to the Commission on the execution of the request referred to in Article 1 every six months until all draft standards are submitted to Enquiry stage and thereafter annually, indicating the progress made in the implementation of the work programme referred to in Article 3.

2. CEN, Cenelec and ETSI shall submit the first joint report to the Commission by 10 months after the notification of this Decision by the Commission.

3. CEN, Cenelec and ETSI shall provide the Commission with the final joint report by 30 October 2027.

4. CEN, Cenelec and ETSI shall promptly report to the Commission any major concerns relating to the scope of the request referred to in Article 1 and the deadlines set out in Annex I. In particular, they shall report to the Commission any ballot that would lead to a parallel development of standards under the Vienna or Frankfurt Agreements.

5. The reports referred to in paragraphs 1 to 3 shall include evidence of how CEN, Cenelec and ETSI have:

(a) facilitated representation and participation of the relevant stakeholders, including SMEs, societal stakeholders and the open source community where relevant, in accordance with Article 5 of Regulation (EU) No 1025/2012;

(b) Ensured that European standards and European standardisation deliverables are in conformity with Union law on fundamental rights and Union data protection law, in accordance with Annex II.

### Article 5 — Validity of the standardisation request

If CEN, Cenelec or ETSI do not accept the request referred to in Article 1 within a month of receiving it, the request may not constitute a basis for the standardisation activities referred to in that Article.

This Decision shall expire on 30 November 2027.

### Article 6 — Addressees

This Decision is addressed to the European Committee for Standardisation, the European Committee for Electrotechnical Standardisation and the European Telecommunications Standards Institute.

Done at Brussels, 3.2.2025

For the Commission — Henna VIRKKUNEN, Executive Vice-President

---

## ANNEX I — List of new European Standards to be drafted

### Horizontal standards for security requirements relating to the properties of products with digital elements

| # | Reference information | Deadline for adoption by the ESOs |
|---|---|---|
| 1 | European standard(s) on designing, developing and producing products with digital elements in such a way that they ensure an appropriate level of cybersecurity based on the risks | **30/08/2026** |
| 2 | European standard(s) on making products with digital elements available on the market without known exploitable vulnerabilities | 30/10/2027 |
| 3 | European standard(s) on making products with digital elements available on the market with a secure by default configuration | 30/10/2027 |
| 4 | European standard(s) on ensuring that vulnerabilities in products with digital elements can be addressed through security updates | 30/10/2027 |
| 5 | European standard(s) on ensuring protection of products with digital elements from unauthorised access and reporting on possible unauthorised access | 30/10/2027 |
| 6 | European standard(s) on protecting the confidentiality of data stored, transmitted or otherwise processed by a product with digital elements | 30/10/2027 |
| 7 | European standard(s) on protecting the integrity of data, commands, programs by a product with digital elements, and its configuration against any manipulation or modification not authorised by the user, as well as reporting on corruptions | 30/10/2027 |
| 8 | European standard(s) on processing only personal or other data that are adequate, relevant and limited to what is necessary in relation to the intended purpose of the product with digital elements ('minimisation of data') | 30/10/2027 |
| 9 | European standard(s) on protecting the availability of essential and basic functions of the product with digital elements | 30/10/2027 |
| 10 | European standard(s) on minimising the negative impact of a product with digital elements or its connected devices on the availability of services provided by other devices or networks | 30/10/2027 |
| 11 | European standard(s) on designing, developing and producing products with digital elements with limitted *[sic]* attack surfaces | 30/10/2027 |
| 12 | European standard(s) on designing, developing and producing products with digital elements that reduce the impact of an incident using appropriate exploitation mitigation mechanisms and techniques | 30/10/2027 |
| 13 | European standard(s) on providing security related information by recording and/or monitoring relevant internal activity of products with digital elements with an opt-out mechanism for the user | 30/10/2027 |
| 14 | European standard(s) on securely and easily removing or transferring all data and settings of a product with digital elements. | 30/10/2027 |

### Horizontal standards for vulnerability handling requirements

| # | Reference information | Deadline |
|---|---|---|
| 15 | European standard(s) on vulnerability handling for products with digital elements | **30/08/2026** |

### Vertical standards for security requirements relating to the properties of products with digital elements

| # | Reference information | Deadline |
|---|---|---|
| 16 | European standard(s) on essential cybersecurity requirements for identity management systems and privileged access management software and hardware, including authentication and access control readers, including biometric readers | 30/10/2026 |
| 17 | European standard(s) on essential cybersecurity requirements for standalone and embedded browsers | 30/10/2026 |
| 18 | European standard(s) on essential cybersecurity requirements for password managers | 30/10/2026 |
| 19 | European standard(s) on essential cybersecurity requirements for software that searches for, removes, or quarantines malicious software | 30/10/2026 |
| 20 | European standard(s) on essential cybersecurity requirements for products with digital elements with the function of virtual private network (VPN) | 30/10/2026 |
| 21 | European standard(s) on essential cybersecurity requirements for network management systems | 30/10/2026 |
| 22 | European standard(s) on essential cybersecurity requirements for Security information and event management (SIEM) systems | 30/10/2026 |
| 23 | European standard(s) on essential cybersecurity requirements for boot managers | 30/10/2026 |
| 24 | European standard(s) on essential cybersecurity requirements for public key infrastructure and digital certificate issuance software | 30/10/2026 |
| 25 | European standard(s) on essential cybersecurity requirements for physical and virtual network interfaces | 30/10/2026 |
| 26 | European standard(s) on essential cybersecurity requirements for operating systems | 30/10/2026 |
| 27 | European standard(s) on essential cybersecurity requirements for routers, modems intended for the connection to the internet, and switches | 30/10/2026 |
| 28 | European standard(s) on essential cybersecurity requirements for microprocessors with security-related functionalities | 30/10/2026 |
| 29 | European standard(s) on essential cybersecurity requirements for microcontrollers with security-related functionalities | 30/10/2026 |
| 30 | European standard(s) on essential cybersecurity requirements for application specific integrated circuits (ASIC) and field-programmable gate arrays (FPGA) with security-related functionalities | 30/10/2026 |
| 31 | European standard(s) on essential cybersecurity requirements for smart home general purpose virtual assistants | 30/10/2026 |
| 32 | European standard(s) on essential cybersecurity requirements for smart home products with security functionalities, including smart door locks, security cameras, baby monitoring systems and alarm systems | 30/10/2026 |
| 33 | European standard(s) on essential cybersecurity requirements for Internet connected toys covered by Directive 2009/48/EC that have social interactive features (e.g. speaking or filming) or that have location tracking features | 30/10/2026 |
| 34 | European standard(s) on essential cybersecurity requirements for personal wearable products to be worn or placed on a human body that have a health monitoring (such as tracking) purpose and to which Regulation (EU) 2017/745 or Regulation (EU) 2017/746 do not apply or personal wearable products that are intended for the use by and for children | 30/10/2026 |
| 35 | European standard(s) on essential cybersecurity requirements for hypervisors and container runtime systems that support virtualised execution of operating systems and similar environments | 30/10/2026 |
| 36 | European standard(s) on essential cybersecurity requirements for firewalls, intrusion detection and/or prevention systems, including specifically those intended for industrial use | 30/10/2026 |
| 37 | European standard(s) on essential cybersecurity requirements for tamper-resistant microprocessors | 30/10/2026 |
| 38 | European standard(s) on essential cybersecurity requirements for tamper-resistant microcontrollers | 30/10/2026 |
| 39 | European standard(s) on essential cybersecurity requirements for Hardware Devices with Security Boxes | 30/10/2026 |
| 40 | European standard(s) on essential cybersecurity requirements for smart meter gateways within smart metering systems as defined in Article 2 (23) of Directive (EU) 2019/944 and other devices for advanced security purposes, including for secure cryptoprocessing | 30/10/2026 |
| 41 | European standard(s) on essential cybersecurity requirements for smartcards or similar devices, including secure elements | 30/10/2026 |

---

## ANNEX II — Requirements for the European standards referred to in Article 1

### 1. Requirements for the requested European standards

**Objectives**

The harmonised European standards shall reflect the generally acknowledged state of the art in order to minimise the cybersecurity risks which arise in the planning, design, development, production, delivery and maintenance of products with digital elements, aiming to prevent security incidents and minimise the impacts of such incidents, including in relation to the health and safety of users.

> *Original footnote: The state of the art does not necessarily imply the latest scientific research still in an experimental stage or with insufficient technological maturity. The state-of-the-art is not to be intended as minimum requirements to access the market.*

The harmonised European standards shall provide, to the extent necessary and reflecting the state of the art, technology-, process- or methodology-based technical specifications in relation to the design and development of products with digital elements, including evaluation procedures such as testing and review, with objectively verifiable criteria and implementable methods to assess compliance with such specifications.

Supporting specifications or other standardisation deliverables (e.g. on terminology) shall be identified and provided when necessary to ensure the consistency and implementation of the European standards. Such supporting specifications may also include elements useful for the horizontal and vertical standards, such as catalogues of security controls, threats, vulnerabilities, attack methods, specifications on communication and instructions to users, as well as provisions relating to accessibility.

> *Original footnote: All the European Standards elaborated on the basis of this request shall rely on a common set of terms. Moreover, supporting specifications on terminology shall build as much as possible on terminology adopted at international level and notably in international standards.*

**Coherence**

The harmonised standards developed in response to this request should build on the work currently under development to support Commission Delegated Regulation (EU) 2022/30, without prejudice to needed improvements. The specificities of Regulation (EU) 2024/2847 shall however be fully addressed during the development stage. Where possible, CEN, Cenelec and ETSI may update already existing standards and standardisation deliverables to align with the requirements of the Cyber Resilience Act.

Without prejudice to needed improvements, CEN, Cenelec and ETSI shall ensure that the European standards produced are consistent, when applicable, with other European and harmonised standards developed or under development in the various relevant sectors, notably those related to products covered by EU legislation such as Directive 2006/42/EC of the European Parliament and of the Council, Regulation (EU) 2023/1230, (EU) 2024/1689, (EU) 2023/1781, or EU cybersecurity certification schemes developed or under development under Regulation (EU) 2019/881 of the European Parliament and of the Council. Furthermore, CEN, Cenelec and ETSI should ensure that harmonised standards produced in response to this Decision are consistent with Union obligations under international agreements and treaties.

**Scope of the European standards**

Each harmonised European standard shall clearly indicate its scope, the products which fall under its scope, which risks are covered, and which other relevant risks are not covered. Where a harmonised European standard does not cover all the essential requirements which are applicable to the products falling under its scope, it shall indicate the essential requirements not fully covered. Where a harmonised European Standard does not mitigate risks identified following a comprehensive analysis, which relate to one of the essential requirements it aims to cover and which apply to the products falling under its scope, that standard shall indicate the risks not mitigated and provide, to the extent possible, non-normative information on which other way such risks could be addressed.

The requested harmonised standards shall include at least provisions related to the security problem definition, security objectives, technical specification of security requirements, assessment methodology.

In terms of security problem definition, the requested harmonised standards shall be transparent as to the threats they cover, the policies and assumptions they are based on, and shall support manufacturers in carrying out identification and specification of threats, policies and assumptions. This may for instance be achieved through the development or referencing of existing catalogues of security controls, threats, attack methods, and vulnerabilities, and a discussion on reasonable assumptions.

The security objectives shall define the scope of the target product or service and the security properties it is intended to address, based on the essential requirements set out in the Cyber Resilience Act. The normative statements made in the harmonised standard shall concisely express the intended solution to the identified risks (security problem). The method used to identify the security objectives shall rely on existing standards defining risk analysis approaches. The harmonised standards are expected to include the relation between the security objectives and the identified risks (security problem).

The specification of security requirements describes the desired cybersecurity behaviour expected for the target product or service. Where feasible, the standards shall cover a variety of security levels catering to different expected market needs, such as different intended purposes, operational environments or categories of users (for example, consumer, enterprise, critical).

The assessment methodology shall consist of a set of evaluation procedures required to assess the target against the technical specification requirements identified previously. It defines "how" to evaluate the target to prove the required level of security. It shall cover at least the definition of the concept of evaluation methodology, definition of the concept of composition methodology (when relevant), and definition of the expected evaluation results.

All requested harmonised European standards developed under this Decision shall be drafted in such a way that they may facilitate publication in the *Official Journal of the European Union*.

### 2. Requirements for specific European Standards

#### 2.1 Horizontal cybersecurity standards relating to the properties of products with digital elements (entries 1-14 in Annex I)

The development of horizontal harmonised standards addressing different aspects and mechanisms of product cybersecurity shall support (i) the development of further, granular vertical harmonised standards for specific products or product types, and (ii) shall support manufacturers in defining and implementing the security requirements applicable to their respective products, including particularly for products not covered by existing or planned vertical standards. Deviations from the horizontal harmonised standards shall be duly justified.

The harmonised European standard on designing, developing and producing products with digital elements in such a way that they ensure an appropriate level of cybersecurity based on the risks (entry 1 in Annex I) shall serve as a framework covering all elements defined in section 1 of this Annex, and shall set out the main elements that shall be contained in other product security standards for the Cyber Resilience Act.

Rather than focus only on the minimum common aspects, the horizontal harmonised standards shall strive to provide a broad and useful overview of the relevant security mechanisms that can apply to products within the scope of the Cyber Resilience Act. Wherever relevant, the requested harmonised European standards shall include provisions on secure software development. The standard shall therefore ensure clarity on the scope of each normative statement.

When considering the scope of products to be covered under the Cyber Resilience Act for the purposes of the development of horizontal standards, CEN, Cenelec and ETSI shall where appropriate take into consideration that the essential requirements laid down in Annex I of the proposed Cyber Resilience Act will apply to products with digital elements that are also in the scope of other Union legislation, such as electronic health record systems, high-risk AI systems under Regulation (EU) 2024/1689, machinery products under Directive 2006/42/EC of the European Parliament and of the Council and Regulation (EU) 2023/1230, or trusted chips under Regulation (EU) 2023/1781.

#### 2.2 Vulnerability handling requirements for products with digital elements (entry 15 in Annex I)

The harmonised European standard(s) for vulnerability handling requirements shall provide specifications for vulnerability handling processes, covering all relevant product categories, to be put in place by manufacturers of the products with digital elements. Those processes shall allow the manufacturer to:

(a) identify and document vulnerabilities and components contained in the product, including by drawing up a software bill of materials in a commonly used and machine-readable format covering at the very least the top-level dependencies of the product;

(b) in relation to the risks posed to the products with digital elements, address and remediate vulnerabilities without delay, including by providing security updates; where technically feasible, new security updates shall be provided separately from functionality updates;

(c) apply effective and regular tests and reviews of the security of the product with digital elements;

(d) once a security update has been made available, share and publicly disclose information about fixed vulnerabilities, including a description of the vulnerabilities, information allowing users to identify the product with digital elements affected, the impacts of the vulnerabilities, their severity and clear and accessible information helping users to remediate the vulnerabilities; in duly justified cases, where manufacturers consider the security risks of publication to outweigh the security benefits, they may delay making public information regarding a fixed vulnerability until after users have been given the possibility to apply the relevant patch;

(e) put in place and enforce a policy on coordinated vulnerability disclosure;

(f) take measures to facilitate the sharing of information about potential vulnerabilities in their product with digital elements as well as in third party components contained in that product, including by providing a contact address for the reporting of the vulnerabilities discovered in the product with digital elements;

(g) provide for mechanisms to securely distribute updates for products with digital elements to ensure that vulnerabilities are fixed or mitigated in a timely manner, and, where applicable for security updates, in an automatic manner;

(h) ensure that, where security updates are available to address identified security issues, they are disseminated without delay and, unless otherwise agreed between manufacturer and business user in relation to a tailor-made product with digital elements, free of charge, accompanied by advisory messages providing users with the relevant information, including on potential action to be taken.

#### 2.3 Vertical cybersecurity standards relating to the properties of products with digital elements (entries 16 to 41 in Annex I)

The vertical harmonised European standards relating to the properties of products with digital elements shall provide specifications for the cybersecurity requirements of important or critical products as defined in Annex III and IV of the Cyber Resilience Act.

Vertical harmonised standards shall be used to implement and further develop the provisions of the requested horizontal standards listed in entries 1 to 15 of Annex I, while taking also into consideration relevant differences arising from intended purpose and reasonably foreseeable use. Given the timeline for the different deliverables, vertical standards shall ensure coherence with the horizontal standard on designing, developing and producing products with digital elements in such a way that they ensure an appropriate level of cybersecurity based on the risks (entry 1 listen *[sic]* in Annex I) and where appropriate with the horizontal standard on vulnerability handling for products with digital elements (entry 15 listed in Annex I). The objective of alignment of the vertical standards with the horizontal standards listed in entries 2 to 14 of Annex I shall also be considered, with the expectation that standards shall converge through the regular process of review over time.

For those products covered in Annex IV of the Cyber Resilience Act for which technical domains or protection profiles exist, the developed harmonised standards shall take into account existing European cybersecurity certification schemes developed or under development under Regulation (EU) 2019/881, in particular the European Common Criteria-based cybersecurity certification scheme (EUCC).

The vertical harmonised standards developed for this request (entries 16 to 41 in Annex I) focusing specifically on products subject to third party conformity assessment (important or critical products) shall set forth a risk-based approach to assurance such that lower risk use cases may be subject to validation procedures only, but higher risk use cases would be subject to (increasingly) higher forms of verification procedures.

Those harmonised European standards shall adequately cover the relevant risks identified for a given intended purpose or reasonably foreseeable use, and shall therefore be based on a comprehensive risk analysis carried out in the development of each harmonised standard.

In addition, the development of vertical harmonised standards covering a broad scope of products or product categories (such as operational technology), may support and facilitate the structured and coherent development of product-specific vertical harmonised standards as referred in this Request, as long as there is no ambiguity on the requirements, the scope, the covered risks and the non-covered risks. Such broad vertical harmonised standards shall provide at least partial coverage of the risks associated to a specific intended purpose and reasonably foreseeable use, and shall be complemented by further, more granular and product-specific, vertical harmonised standards aiming to provide presumption of conformity for a more reduced product scope, covering the additional or specific risks associated to that scope and its relevant intended purposes and reasonably foreseeable uses.
