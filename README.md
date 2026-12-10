**HealthFund — Complete Project Explanation**

Product concept
 Tamil Nadu
 English + Tamil


HealthFund is an AI-powered medical financial assistance discovery and application guidance platform that helps patients and their families find financial support for medical treatments, surgeries, hospital expenses and other healthcare needs.

The main problem HealthFund solves is simple:

When a family discovers that a medical treatment will cost ₹2 lakh, ₹5 lakh or even ₹10 lakh, they might not know that government schemes, insurance benefits, hospital concessions and charitable organizations could help them.

Even if they know about these programmes, they might not understand:
- Whether the patient qualifies.
- Which documents are needed.
- Where to apply.
- How to complete the application.
- What to do if the application is rejected or additional documents are requested.
HealthFund brings these processes together in one platform.

It doesn't promise or directly grant money. It helps families discover legitimate opportunities, understand their eligibility and navigate the application process.
1. The problem HealthFund addresses
Imagine someone needs an expensive surgery.

Their family might approach different people and organizations:
- Government offices.
- Hospitals.
- Insurance companies.
- Charitable trusts.
- NGOs.
- Public relief funds.
Every organization may have different eligibility conditions, documents and application procedures.

The family has to research everything independently.
Without HealthFund
Searching multiple websites
Not understanding eligibility
Confusion about documents
Not knowing where to apply
Repeated visits and delays
With HealthFund
One guided journey to discover assistance, prepare documents, apply and track progress.
2. Who will use HealthFund?
There are four primary user groups.
1. Patients' families

The primary users who register, enter patient details, upload documents and discover assistance.
2. Patients

People receiving treatment. They may be children, adults or elderly individuals.
3. Hospital social workers

Help patients understand assistance opportunities and complete application procedures.
4. HealthFund administrators

Maintain scheme information, verify official sources, manage support requests and monitor system accuracy.
3. Main features of HealthFund
I'd divide the features into eight major modules.
Module 1 — Phone-based registration and automatic SMS
Product entry point
This is one of the distinctive features of your idea.

A family doesn't need to search for HealthFund first.

They simply call the dedicated 1800 toll-free number.

How it works:
1. User calls HealthFund.
2. An automated recorded message says, "Thank you for calling HealthFund. You will receive a text message shortly."
3. The call automatically ends.
4. The telephony provider sends a call event to your backend.
5. Your backend triggers the SMS gateway.
6. The caller receives a bilingual SMS with the registration link.
HealthFund SMS
Thank you for contacting HealthFund!

Discover government medical schemes, insurance benefits and charitable financial assistance for your family's medical treatment in Tamil Nadu.

Register here:
https://healthfund.in/register

──────────

HealthFund-ஐ தொடர்புகொண்டதற்கு நன்றி!

உங்கள் குடும்பத்தின் மருத்துவச் சிகிச்சைக்கான அரசு மருத்துவத் திட்டங்கள், காப்பீட்டு நன்மைகள் மற்றும் தொண்டு நிறுவனங்களின் நிதி உதவிகளைக் கண்டறியுங்கள்.

பதிவு செய்ய:
https://healthfund.in/register
Illustrative SMS. Actual delivery will use an approved sender header and template.
Components required:
- 1800 toll-free number.
- Cloud telephony provider.
- Recorded audio greeting.
- Call-event webhook.
- Backend SMS trigger.
- DLT-registered SMS gateway.
- HealthFund registration URL.
Suggested providers: Exotel, MyOperator and Tata Tele Business Services.
Module 2 — User authentication and family management
The family registers using their mobile number.

Features:
- OTP login.
- Secure account creation.
- English/Tamil language preference.
- Multiple patient profiles.
- Family relationship management.
- Account and consent management.
An important design decision: the person registering doesn't necessarily have to be the patient.

For example:
Account detail	Information
Account holder	Daughter
Patient	Father
Relationship	Daughter
Patient age	62
District	Madurai
This allows one person to manage assistance applications for multiple family members.
Module 3 — Patient information and medical profile
The family enters information about the person requiring medical assistance.

Suggested fields:
Category	Information
Personal	Name, age, gender
Location	District, locality, residence
Family	Relationship, family members
Financial	Annual household income
Medical	Disease, treatment, surgery
Hospital	Hospital name, location
Expenses	Estimated treatment cost
Insurance	Existing insurance or scheme coverage
The intake form should ask only the information needed for relevant scheme discovery.
Module 4 — Intelligent document management
AI-powered component
Users upload documents required for assistance discovery and applications.

Suggested documents:
Document	Purpose
Aadhaar or permitted alternative ID	Identity verification
Ration / family card	Family details
Income certificate	Income eligibility
Residence proof	Tamil Nadu residency
Age proof	Age-related criteria
Doctor's prescription	Treatment information
Medical reports	Diagnosis
Hospital estimate	Expected expense
Insurance details	Existing coverage
Bank proof	Where disbursement requires it
Not every document is mandatory for every scheme.

AI document processing:
1. User uploads a document.
2. OCR extracts its text.
3. Document classification identifies its type.
4. Information extraction identifies relevant fields.
5. Validation checks readability and consistency.
6. The user reviews and confirms the extracted information.
7. The verified information is used for scheme assessment.
For example, if an income certificate contains an annual income figure, OCR can extract it instead of asking the user to type it again.
Module 5 — AI-powered assistance discovery
Core intelligence
This is the heart of HealthFund.

The system searches its verified database of assistance programmes and identifies potentially relevant opportunities.

Sources can include:
- Tamil Nadu government medical schemes.
- Central government healthcare programmes available in Tamil Nadu.
- State and national public relief funds.
- Charitable medical trusts.
- Hospital concessions.
- Private insurance benefits, where relevant.
For each programme, HealthFund should retrieve:
- Eligibility conditions.
- Covered treatments.
- Income requirements.
- Age requirements.
- Residency requirements.
- Required documents.
- Application procedure.
- Official application website.
- Contact information.
- Last-verified date.
The system must distinguish between a preliminary match and actual approval.
Module 6 — Eligibility assessment
The system compares patient information with each scheme's published criteria.

Example:
Patient eligibility assessment

Fictional patient · CMCHIS example
Tamil Nadu residency
Matched
Income threshold
Matched
Hospital empanelment
Unknown
Specific procedure coverage
Needs verification
Assessment result
Potential match
The patient satisfies the example's two assessed criteria. Other conditions must still be verified with the scheme authority.
The eligibility engine should use deterministic rules rather than allowing an LLM to make unsupported decisions.
Module 7 — Application Assistant
This is what happens after HealthFund discovers assistance.

The platform doesn't just provide website links and leave the family alone.

It provides a step-by-step application guide.

Features:
- Direct official application links.
- Step-by-step application instructions.
- Personalized document checklist.
- Missing-document notifications.
- Explanation of application requirements.
- Tamil and English guidance.
- Human assistance request.
For example, if a family needs an income certificate, HealthFund should explain why it is required and where to obtain it, using verified official instructions.
Module 8 — Application tracking and funding gap analysis
Once the family submits applications, they can record their progress.

Features:
- Application reference number.
- Submission date.
- Application acknowledgement upload.
- Status updates.
- Additional-document requests.
- Approval/rejection records.
- Follow-up reminders.
A second useful feature is funding gap analysis.

For example:
Treatment expense analysis

Fictional patient
₹5,00,000
Estimated surgery expense
Confirmed insurance coverage
₹1,50,000
Approved financial assistance
₹1,00,000
Remaining funding gap
₹2,50,000
Only confirmed coverage and approved assistance are deducted. Potential matches are not counted as secured funding.
4. AI agents and their responsibilities
HealthFund can use LangGraph to coordinate specialized AI agents.

I recommend six components, but not six independent LLMs. Some should be ordinary Python services to keep the system affordable, predictable and easier to debug.
HealthFund AI architecture
Patient data + uploaded documents
1. Document Intelligence Agent
OCR, document classification, information extraction, missing-document detection.
OCR + LLM
2. Scheme Discovery Agent
Searches the verified scheme knowledge base and retrieves relevant official clauses.
RAG + pgvector
3. Eligibility Assessment Engine
Checks age, income, residency, treatment and other published criteria.
Python rules engine
4. Recommendation Agent
Ranks relevant assistance options and explains why each was selected.
Ranking + LLM
5. Application Guidance Agent
Generates personalized instructions, document checklists and application guidance.
RAG + LLM
6. Language Assistant
Communicates all explanations, instructions and notifications in Tamil or English.
Multilingual LLM
Patient dashboard and application tracker
Why this architecture is useful
Imagine the OCR extracts an income of ₹60,000 from a certificate.
- Document Agent extracts the figure.
- Patient reviews and confirms it.
- Scheme Discovery Agent finds programmes with relevant income conditions.
- Eligibility Engine compares the income against each programme's actual rule.
- Recommendation Agent ranks potential matches.
- Application Guidance Agent tells the family what to do next.
Each component has a defined responsibility, making it easier to identify and fix errors.
5. Complete technology stack
This is the stack I recommend for building HealthFund as a real product rather than just a demonstration.
Recommended technology stack
React + TypeScript

Frontend website, forms, dashboards and patient interface.
Tailwind CSS

Responsive and accessible user interface.
Python + FastAPI

Backend APIs, authentication integration, business logic and document processing.
LangGraph

AI agent orchestration and controlled workflows.
PostgreSQL

Users, family profiles, medical cases, schemes and application records.
pgvector

Vector search and retrieval for scheme documents.
PaddleOCR

Extracting text from uploaded documents, including supported Indian-language documents.
Redis

OTP rate limiting, temporary state, background task coordination and caching.
Docker

Containerization and deployment.
External services
Service	Suggested option	Purpose
Telephony	Exotel / MyOperator	1800 number and call events
SMS	DLT-compliant provider	Automatic bilingual SMS
Authentication	FastAPI OTP integration	Secure login
File storage	S3-compatible private storage	Medical documents
LLM	Hosted or locally deployed model	AI explanations and extraction
Hosting	AWS / Azure / suitable Indian cloud provider	Application deployment
Monitoring	Sentry / OpenTelemetry	Error and performance monitoring
Useful documentation:
- React
- FastAPI
- LangGraph
- pgvector
- PaddleOCR
My recommendation: Use one PostgreSQL database with pgvector initially. You don't need a separate vector database, a separate relational database and multiple microservices for the first version.
6. How the complete project flow works
Let's put everything together using a realistic situation.
Example: A family needs ₹5 lakh for heart surgery
Meet the Kumar family

Fictional example · Madurai, Tamil Nadu

A father needs heart surgery, and his daughter is responsible for arranging the medical expenses.
Patient information	Details
Patient	Father
Age	62
Gender	Male
District	Madurai
Annual family income	₹60,000
Treatment	Cardiac surgery
Hospital estimate	₹5,00,000
Existing insurance	₹0
Step 1 — The daughter discovers HealthFund
She hears about HealthFund from a hospital notice.

She calls the 1800 toll-free number.

The recorded greeting plays:

"Thank you for calling HealthFund. You will receive a text message shortly."

The call ends.

HealthFund automatically sends the registration SMS in Tamil and English.
Step 2 — She registers
She opens the link and registers using OTP.

She chooses Tamil as her preferred language.

She creates her father's patient profile.
Step 3 — She enters medical information
She enters:
- Age.
- Gender.
- District.
- Family income.
- Medical condition.
- Treatment type.
- Hospital name.
- Estimated surgery expense.
Step 4 — She uploads documents
She uploads the relevant documents:
- Identity proof.
- Family card.
- Income certificate.
- Medical reports.
- Doctor's prescription.
- Hospital cost estimate.
The Document Intelligence Agent extracts the relevant information.

The daughter reviews the extracted information and confirms it.
Step 5 — AI searches for assistance
HealthFund is processing the case
1. Patient information validated.
2. Uploaded documents classified.
3. Relevant scheme database searched.
4. Eligibility criteria evaluated.
5. Potential assistance opportunities ranked.
Assessment completed
Suppose the system finds:
Opportunity	Assessment
CMCHIS	Potential match
Tamil Nadu Public Relief Fund	Further verification
PM National Relief Fund	Further verification
Hospital charitable assistance	Contact hospital
These are illustrative discovery results, not verified eligibility outcomes.
Step 6 — HealthFund explains the results
Instead of displaying only scheme names, it explains why each programme was found.

For example:

"Your father's Tamil Nadu residency and stated income appear to match some of the published criteria for this programme. However, the hospital's empanelment and cardiac procedure coverage must still be verified."

The family can read the explanation in Tamil.
Step 7 — Application Assistant takes over
HealthFund creates a personalized document checklist.

It provides:
- Official application website.
- Contact details.
- Application instructions.
- Missing documents.
- Hospital verification requirements.
The daughter follows the instructions and submits the application through the authorized channel.
Step 8 — Application tracking
She records the application reference number in HealthFund.

Later, she receives an update from the relevant organization.

She can update the status or use an authorized integration if one is available.

If additional documents are requested, HealthFund helps her prepare them.
Step 9 — Funding gap analysis
Suppose the family eventually confirms:
Expense	Amount
Surgery estimate	₹5,00,000
Approved insurance	₹1,50,000
Approved assistance	₹1,00,000
Remaining expense	₹2,50,000
HealthFund helps the family understand the remaining expense and discover additional assistance opportunities.
Problem addressed
The family has gone from not knowing where to seek help to having a documented assistance plan and a way to follow its applications.
7. Complete system architecture
Here is how all the technologies and components communicate.
#chatgpt-mermaid-_r_11u_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(237, 237, 237);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-_r_11u_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_11u_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-_r_11u_ .error-icon{fill:rgb(48, 48, 48);}#chatgpt-mermaid-_r_11u_ .error-text{fill:rgb(237, 237, 237);stroke:rgb(237, 237, 237);}#chatgpt-mermaid-_r_11u_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-_r_11u_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-_r_11u_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-_r_11u_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-_r_11u_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-_r_11u_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-_r_11u_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_11u_ .marker.cross{stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_11u_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-_r_11u_ p{margin:0;}#chatgpt-mermaid-_r_11u_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_11u_ .cluster-label text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_11u_ .cluster-label span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_11u_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-_r_11u_ .label text,#chatgpt-mermaid-_r_11u_ span{fill:rgb(237, 237, 237);color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_11u_ .node rect,#chatgpt-mermaid-_r_11u_ .node circle,#chatgpt-mermaid-_r_11u_ .node ellipse,#chatgpt-mermaid-_r_11u_ .node polygon,#chatgpt-mermaid-_r_11u_ .node path{fill:rgb(9, 23, 44);stroke:rgb(31, 78, 148);stroke-width:1px;}#chatgpt-mermaid-_r_11u_ .rough-node .label text,#chatgpt-mermaid-_r_11u_ .node .label text,#chatgpt-mermaid-_r_11u_ .image-shape .label,#chatgpt-mermaid-_r_11u_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-_r_11u_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-_r_11u_ .rough-node .label,#chatgpt-mermaid-_r_11u_ .node .label,#chatgpt-mermaid-_r_11u_ .image-shape .label,#chatgpt-mermaid-_r_11u_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-_r_11u_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-_r_11u_ .root .anchor path{fill:rgb(175, 175, 175)!important;stroke-width:0;stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_11u_ .arrowheadPath{fill:rgb(175, 175, 175);}#chatgpt-mermaid-_r_11u_ .edgePath .path{stroke:rgb(175, 175, 175);stroke-width:1px;}#chatgpt-mermaid-_r_11u_ .flowchart-link{stroke:rgb(175, 175, 175);fill:none;}#chatgpt-mermaid-_r_11u_ .edgeLabel{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_11u_ .edgeLabel p{background-color:rgb(0, 0, 0);}#chatgpt-mermaid-_r_11u_ .edgeLabel rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_11u_ .labelBkg{background-color:rgba(0, 0, 0, 0.5);}#chatgpt-mermaid-_r_11u_ .cluster rect{fill:rgb(48, 48, 48);stroke:rgba(255, 255, 255, 0.15);stroke-width:1px;}#chatgpt-mermaid-_r_11u_ .cluster text{fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_11u_ .cluster span{color:rgb(237, 237, 237);}#chatgpt-mermaid-_r_11u_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(48, 48, 48);border:1px solid rgba(255, 255, 255, 0.15);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-_r_11u_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(237, 237, 237);}#chatgpt-mermaid-_r_11u_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-_r_11u_ .icon-shape,#chatgpt-mermaid-_r_11u_ .image-shape{background-color:rgb(0, 0, 0);text-align:center;}#chatgpt-mermaid-_r_11u_ .icon-shape p,#chatgpt-mermaid-_r_11u_ .image-shape p{background-color:rgb(0, 0, 0);padding:2px;}#chatgpt-mermaid-_r_11u_ .icon-shape .label rect,#chatgpt-mermaid-_r_11u_ .image-shape .label rect{opacity:0.5;background-color:rgb(0, 0, 0);fill:rgb(0, 0, 0);}#chatgpt-mermaid-_r_11u_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-_r_11u_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-_r_11u_ .node .neo-node{stroke:rgb(31, 78, 148);}#chatgpt-mermaid-_r_11u_ [data-look="neo"].node rect,#chatgpt-mermaid-_r_11u_ [data-look="neo"].cluster rect,#chatgpt-mermaid-_r_11u_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-_r_11u_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_11u_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-_r_11u_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-_r_11u_-gradient);stroke-width:1px;}#chatgpt-mermaid-_r_11u_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_11u_ [data-look="neo"].node .neo-line path{stroke:rgb(31, 78, 148);filter:none;}#chatgpt-mermaid-_r_11u_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-_r_11u_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_11u_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-_r_11u_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-_r_11u_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_11u_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-_r_11u_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-_r_11u_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_11u_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(153, 206, 255);}#chatgpt-mermaid-_r_11u_ .node tspan[font-weight="normal"],#chatgpt-mermaid-_r_11u_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-_r_11u_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-width:1px;}#chatgpt-mermaid-_r_11u_ .node rect,#chatgpt-mermaid-_r_11u_ .node circle,#chatgpt-mermaid-_r_11u_ .node ellipse,#chatgpt-mermaid-_r_11u_ .node polygon,#chatgpt-mermaid-_r_11u_ .node path{fill:rgb(0, 40, 77);stroke:rgba(255, 255, 255, 0.1);stroke-width:1px;}#chatgpt-mermaid-_r_11u_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-_r_11u_ .mermaid-decision .label-container{fill:rgb(0, 14, 26);stroke:rgb(26, 62, 95);stroke-dasharray:2,2;}#chatgpt-mermaid-_r_11u_ .edgePaths .flowchart-link{stroke:rgb(175, 175, 175);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-_r_11u_ .marker{fill:rgb(175, 175, 175);stroke:rgb(175, 175, 175);}#chatgpt-mermaid-_r_11u_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}Patient / Family1800 Toll-Free NumberRecorded GreetingTelephony WebhookSMS GatewayReact WebsiteFastAPI BackendAuthentication & ConsentPostgreSQLPrivate File StorageOCR ProcessingLangGraph OrchestratorRAG + pgvectorPython Eligibility EngineApplication GuidancePatient DashboardAdmin DashboardVerified Scheme Database
The architecture separates five important responsibilities:
1. Communication.
2. Patient management.
3. Document intelligence.
4. Assistance discovery and eligibility.
5. Application guidance and tracking.
This makes it possible to upgrade one part without rebuilding the entire application.
8. What you need before development
There are some resources you must prepare. The AI model alone cannot provide accurate scheme information.
A. Verified scheme knowledge base
This is probably the most important preparation task.

Start with 5–10 assistance programmes.

For each one, collect:
- Official scheme guidelines.
- Eligibility requirements.
- Treatment coverage.
- Income conditions.
- Age restrictions.
- Residency conditions.
- Required documents.
- Application instructions.
- Official application URL.
- Contact details.
- Last-verified date.
Useful starting points:
- CMCHIS
- Tamil Nadu Chief Minister's Public Relief Fund
- Prime Minister's National Relief Fund
- National Health Authority beneficiary portal
You must independently verify current rules and whether each assistance route accepts the relevant type of application.
B. Technical resources
Resource	Requirement
Domain	HealthFund website domain
Cloud hosting	Backend and frontend hosting
Database	PostgreSQL
AI model	LLM API or self-hosted model
OCR	PaddleOCR
Storage	Private document storage
Telephony	1800 number
Messaging	SMS gateway
Scheme data	Official PDFs and web sources
Development	GitHub repository and team workflow
C. Organizational requirements for real deployment
For a public service handling sensitive patient records, you will eventually need:
- A suitable registered organization or business.
- Telecom provider KYC and number provisioning.
- DLT registration for SMS.
- Appropriate privacy notices and consent.
- Applicable data-protection compliance.
- Security and penetration testing.
- Hospital and charity partnerships.
- Human support and escalation arrangements.
9. Five-day MVP development plan
Don't attempt to build every feature immediately.

For a hackathon, I'd prioritize the actual core journey.
Development schedule
1. Day 1 — Frontend and backend foundation
   - Landing page.
   - English/Tamil interface.
   - OTP login simulation.
   - Patient profile.
   - PostgreSQL setup.
2. Day 2 — Document management
   - Upload documents.
   - OCR extraction.
   - Patient data validation.
   - Scheme database.
   - Admin scheme management.
3. Day 3 — AI and eligibility
   - RAG implementation.
   - Scheme Discovery Agent.
   - Eligibility rules engine.
   - Source-grounded recommendations.
4. Day 4 — Application Assistant
   - Personalized document checklist.
   - Official application links.
   - Tamil/English explanations.
   - Application tracker.
   - Funding gap calculator.
5. Day 5 — Integration and demonstration
   - Simulated telephone workflow.
   - SMS demonstration.
   - Test fictional patient cases.
   - Security checks.
   - Final presentation.
For the hackathon, you can simulate the telephone call and SMS trigger. You don't need to wait for a real 1800 number before demonstrating the main product.
10. What makes HealthFund different?
There are already government portals, health insurance portals and charitable assistance websites.

Your innovation isn't simply creating another scheme directory.

It is combining several otherwise disconnected processes.
Existing approach	HealthFund improvement
Search schemes individually	Centralized assistance discovery
Manually read eligibility rules	Criteria-by-criteria preliminary assessment
Manually identify documents	OCR-assisted document management
Multiple languages across websites	Unified Tamil and English experience
Website links without guidance	Personalized application assistant
No unified family view	Multiple patient profiles
Families track applications separately	Central application tracker
No consolidated expense view	Funding gap analysis
Difficult initial access	Phone-to-SMS entry point
Five particularly valuable innovations
1. Automatic phone-to-SMS onboarding: Families can discover HealthFund without knowing its website.
2. Cross-scheme discovery: Search across multiple assistance providers instead of relying on one programme.
3. Evidence-backed eligibility: Explain exactly which criteria match and which remain unknown.
4. Document intelligence: Extract information once and reuse confirmed information during assistance discovery.
5. End-to-end application guidance: Continue helping after the initial scheme recommendation.
11. What should you build first?
I would divide the product into three development milestones.
Priority 1
Core HealthFund
- Patient and family registration.
- Patient medical profiles.
- Document upload.
- Scheme discovery.
- Eligibility assessment.
- Official links and application guidance.
Priority 2
Intelligent HealthFund
- OCR and document extraction.
- RAG.
- AI agent orchestration.
- Tamil and English explanations.
- Application tracking.
- Funding gap analysis.
Priority 3
Connected HealthFund
- 1800 toll-free integration.
- Automated bilingual SMS.
- Hospital partnerships.
- Human assistance network.
- Authorized application status integrations.
My advice is to make sure Priority 1 and Priority 2 work before investing heavily in telecom integration.
12. Final project summary
HealthFund
Medical Assistance & Scheme Navigator

Tamil Nadu · English and Tamil
Problem

Families struggle to identify and apply for medical financial assistance because information, eligibility requirements and application processes are fragmented.
Solution

A centralized AI-powered platform that discovers assistance opportunities, assesses preliminary eligibility, manages documents and guides families through applications.
Primary technologies

React · TypeScript · FastAPI · Python · LangGraph · PostgreSQL · pgvector · PaddleOCR.
Communication

1800 toll-free number · Automated recorded greeting · Webhook · Bilingual SMS.
Primary users

Patients · Families · Hospital social workers · Administrators.
Expected outcome

A simpler, more transparent and accessible medical financial assistance journey.
Discover assistance. Understand eligibility. Apply with confidence.
My final recommendation
Build HealthFund as a genuine product, not just an AI chatbot that recommends government schemes.

Its strongest value is the complete journey:

Call → SMS → Register → Patient details → Documents → AI discovery → Eligibility assessment → Assistance recommendations → Application guidance → Application tracking.

One thing I would be especially careful about: HealthFund must never claim to guarantee funding, approve medical claims or independently verify government records unless it has an authorized integration. It should clearly distinguish AI-assisted assessment from official approval.

That distinction will make your product more trustworthy and much more realistic to deploy.
