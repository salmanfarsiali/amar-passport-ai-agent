# 🇧🇩 Amar Passport AI Agent

### A Collaborative Multi-Agent AI System for Bangladesh e-Passport Assistance

Applying for a passport involves understanding eligibility requirements, selecting the correct passport configuration, checking fees, and preparing the necessary documents.

I built **Amar Passport AI Agent** to explore how multiple specialized AI agents can collaborate to make this process easier to understand.

Instead of relying on a single AI chatbot, this project uses **CrewAI** to coordinate three agents. Each agent handles a specific responsibility, shares its findings with the next agent, and contributes to generating a personalized passport readiness report in both English and Bengali.

## 🎯 Project Objectives

- Verify applicant eligibility based on the rules defined in the project.
- Identify invalid or inconsistent passport requests.
- Retrieve passport fee information using a custom tool.
- Provide a local database fallback when website verification fails.
- Generate a personalized document checklist.
- Produce a structured passport readiness report in English and Bengali.

## 🏗️ Multi-Agent Architecture

The system consists of three specialized AI agents:

### 1. 🛡️ Policy Guardian

**Responsibility:** Passport eligibility verification.

This agent analyzes the applicant's information and checks the passport configuration against the policy rules defined in the assignment.

It considers:

- Applicant's age
- Passport validity (5 or 10 years)
- Page count (48 or 64 pages)
- NID availability
- Birth Registration Certificate availability

It identifies invalid combinations and provides an eligibility report for the next agent.

### 2. 💰 Fee Calculator

**Responsibility:** Passport fee lookup and reporting.

This agent receives the Policy Guardian's output and uses the custom `passport_fee_lookup()` tool.

The tool:

1. Checks the requested passport configuration.
2. Attempts to retrieve information from the official Bangladesh e-Passport fee webpage.
3. Checks whether the local fee amount appears on the webpage.
4. Uses the local fee database if website verification fails.
5. Reports the fee and its data source.

The local fallback database contains predefined fees for supported combinations of page count, validity, and delivery type.

**Important:** The fallback values are assignment data. A matching amount on the official webpage is not equivalent to independently parsing and verifying the complete official fee table.

### 3. 📄 Document Architect

**Responsibility:** Document checklist and final report generation.

This agent reviews the outputs of the first two agents and prepares a personalized passport readiness report.

It considers:

- Applicant information
- Eligibility status
- Passport configuration
- Delivery type and reported fee
- NID or Birth Registration Certificate
- Parent's NID for minors
- GO/NOC for government employees
- Profession-related supporting documents
- Marriage Certificate where applicable
- Previous passport, if applicable
- Application summary and payment receipt

The final report is generated in two formats:

- English Markdown table
- Bengali Markdown table

## 🔄 Workflow

![Amar Passport AI Agent Workflow](workflow/amar_passport_workflow.png)

The workflow follows a sequential process:

1. **Applicant Input:** Collect applicant details and passport preferences.
2. **Policy Guardian:** Analyze eligibility and identify policy issues.
3. **Fee Calculator:** Retrieve the applicable fee using the custom lookup tool.
4. **Document Architect:** Prepare the document checklist and final report.
5. **Final Output:** Generate a bilingual passport readiness report.

The agents are connected through CrewAI's sequential process, allowing each task to use relevant outputs from previous tasks.

## 🛠️ Custom Validation Layer

I also implemented a separate Python validation function:

`validate_passport_request()`

This validation layer checks applicant information before the CrewAI workflow starts.

It validates:

- Required input fields
- Age format and age restrictions
- Supported page counts
- Passport validity options
- Delivery types
- Age-based identification requirements

If an invalid request is detected, the system flags the errors and stops CrewAI execution.

This adds an additional validation step instead of relying entirely on the AI agents to detect invalid inputs.

## 🔁 Fallback Mechanism

One important part of this project is handling website scraping failures.

The `passport_fee_lookup()` tool attempts to access the official e-Passport fee webpage. If the request fails or the expected fee amount cannot be found, it returns the corresponding value from the local fallback database.

The tool also identifies the source of the returned fee so that the report can distinguish between a local fallback result and a matching amount found on the webpage.

## 🧪 Testing

I tested the custom validation layer with multiple applicant scenarios, including:

- Adult applicant requesting a 64-page passport
- Minor requesting an invalid 10-year validity
- Minor with a valid passport configuration
- Adult applicant without an NID
- Applicant requesting an unsupported page count

These scenarios help demonstrate how the validation layer handles both valid and invalid requests.

## 💻 Technologies Used

- **Python** — Core programming language
- **CrewAI** — Multi-agent orchestration
- **OpenRouter** — LLM API access
- **GPT-4o-mini** — Language model
- **Requests** — HTTP requests
- **BeautifulSoup4** — Webpage parsing
- **Google Colab** — Development environment

## ⚙️ Setup and Installation

### 1. Clone the repository

```bash
git clone https://github.com/salmanfarsiali/amar-passport-ai-agent.git
cd amar-passport-ai-agent
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure API credentials

This notebook uses Google Colab Secrets to access the OpenRouter API key.

Add a secret named:

```text
OPENROUTER_API_KEY
```

Make sure the notebook has permission to access that secret.

### 4. Run the notebook

Open `amar_passport_ai_agent.ipynb` in Google Colab and execute the cells.

## 📚 Key Learnings

Through this project, I gained practical experience with:

- Designing specialized AI agents with separate roles and responsibilities.
- Creating collaborative workflows using CrewAI.
- Defining tasks and passing context between agents.
- Integrating custom Python tools into AI agents.
- Connecting LLMs through OpenRouter.
- Implementing web scraping with Requests and BeautifulSoup.
- Building input validation and error-handling mechanisms.
- Designing fallback systems for external data retrieval.
- Generating structured, multilingual AI reports.

## 🚀 Future Improvements

Some areas I would like to explore further:

- Integrating a more reliable and regularly updated passport fee data source.
- Improving policy verification with official government documentation.
- Adding a user-friendly web interface.
- Supporting dynamic applicant input instead of a predefined Python dictionary.
- Adding more comprehensive automated tests.
- Improving document requirements through verified, up-to-date sources.

## ⚠️ Disclaimer

This is an educational AI project and is not an official Bangladesh government service.

The policy rules and local fee database are based on the project implementation. Passport requirements and fees may change. Applicants should verify current information through the official Bangladesh e-Passport website before making application or payment decisions.
