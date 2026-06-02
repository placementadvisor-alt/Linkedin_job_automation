# Linkedin_job_automation

# 💼 AI-Powered LinkedIn Job Scraper & Job Match Analyzer

An intelligent job discovery and filtering system built with **n8n**, **Apify**, **LinkedIn**, **OpenAI GPT-4o Mini**, **PostgreSQL**, and **Telegram**.

This workflow automatically scrapes LinkedIn job postings, analyzes each opportunity against a candidate profile using AI, calculates a match score, stores relevant jobs in a database, and sends high-quality opportunities directly to Telegram.

---

# 🚀 Features

### 🔍 Automated LinkedIn Job Search

* Scrapes LinkedIn jobs using Apify
* Supports custom search parameters
* Fetches job descriptions and metadata
* Collects remote and on-site opportunities

### 🤖 AI Job Evaluation

* Analyzes each job posting
* Categorizes jobs by relevance
* Calculates candidate-job match score
* Provides application recommendations

### 📊 Smart Filtering

* Filters low-quality opportunities
* Identifies AI/Data-related roles
* Removes irrelevant positions
* Prioritizes high-match jobs

### 🗄️ Job Database

* Stores job opportunities in PostgreSQL
* Prevents duplicate entries
* Maintains job history
* Tracks application recommendations

### 📱 Telegram Notifications

* Sends instant alerts for relevant jobs
* Includes match score
* Provides job summary
* Includes direct application link

---

# 🏗️ Workflow Architecture

```text
Webhook Trigger
      │
      ▼
LinkedIn Search Request
      │
      ▼
Apify LinkedIn Job Scraper
      │
      ▼
Retrieve Dataset Results
      │
      ▼
Loop Through Jobs
      │
      ▼
Normalize Job Data
      │
      ▼
OpenAI Job Analysis
      │
      ▼
Match Score Calculation
      │
      ▼
Application Decision
      │
      ▼
      IF
   Match ≥ 60
      │
 ┌────┴─────┐
 │          │
 ▼          ▼
Telegram   PostgreSQL
Alert      Storage
```

---

# ⚙️ How It Works

## Step 1: Trigger Job Search

The workflow starts via a webhook endpoint.

Example request:

```json
{
  "keywords": "Machine Learning Engineer",
  "location": "India"
}
```

The webhook receives search parameters and passes them to the Apify scraper.

---

## Step 2: Scrape LinkedIn Jobs

The workflow uses the Apify actor:

```text
Advanced LinkedIn Job Scraper
(No Cookies Required)
```

Collected information includes:

* Job Title
* Company
* Location
* Description
* Employment Type
* Remote Status
* Posted Date
* Apply URL

---

## Step 3: Process Job Results

Each job posting is mapped into a standardized structure.

Example:

```json
{
  "title": "Machine Learning Engineer",
  "company": "ABC Tech",
  "location": "Bangalore, India",
  "employmentType": "Full-time",
  "workRemoteAllowed": true,
  "apply_url": "https://linkedin.com/jobs/..."
}
```

---

## Step 4: AI Job Matching

The workflow sends job details to GPT-4o Mini for evaluation. 

### Candidate Profile Used

```text
Skills:
- Python
- Machine Learning Basics
- APIs
- n8n

Experience:
- Beginner
```

The AI evaluates:

* Skill relevance
* Experience fit
* Job category
* Application suitability

Generated Output:

```json
{
  "job_category": "AI / Data",
  "match_score": 75,
  "should_apply": "Yes",
  "reason": "Strong alignment with Python and ML skills."
}
```

---

# 🧠 AI Decision Engine

The AI assigns:

### Job Categories

* AI
* Data Science
* Machine Learning
* Data Engineering
* Automation
* Non-Relevant

### Match Score

```text
0-40   = Poor Match
41-59  = Moderate Match
60-79  = Good Match
80-100 = Excellent Match
```

### Application Recommendation

```text
Yes
No
```

---

# 🎯 Smart Filtering Logic

Jobs are selected when:

```text
should_apply = Yes
OR
match_score ≥ 60
```

This ensures only relevant opportunities proceed further. 

---

# 📱 Telegram Job Alerts

For qualifying jobs, the workflow automatically sends a Telegram notification.

Example:

```text
🔥 New AI Job Found!

Title:
Machine Learning Engineer

Score:
78

Summary:
Looking for an ML Engineer with Python and AI experience...

Apply Link:
https://linkedin.com/jobs/...
```

This allows you to review opportunities instantly without manually searching LinkedIn.

---

# 🗄️ Database Storage

Relevant jobs are stored in PostgreSQL.

## Jobs Table

```sql
CREATE TABLE jobs (
    id SERIAL PRIMARY KEY,
    title TEXT,
    company TEXT,
    job_location TEXT,
    description TEXT,
    ai_summary TEXT,
    match_score INTEGER,
    apply_url TEXT,
    decision TEXT
);
```

Stored information:

* Job Title
* Company
* Location
* Description
* AI Summary
* Match Score
* Apply URL
* Decision

---

# 🔄 Duplicate Prevention

The workflow prevents duplicate records using:

```sql
ON CONFLICT (title, company)
DO NOTHING;
```

This ensures the same opportunity is not stored multiple times. 

---

# 🛠️ Technology Stack

| Category      | Technology  |
| ------------- | ----------- |
| Automation    | n8n         |
| Job Scraping  | Apify       |
| Job Source    | LinkedIn    |
| AI Evaluation | GPT-4o Mini |
| Database      | PostgreSQL  |
| Notifications | Telegram    |
| Programming   | JavaScript  |

---

# 📂 Workflow Components

```text
LinkedIn Job Scraper
│
├── Webhook Trigger
├── Apify LinkedIn Scraper
├── Dataset Retrieval
├── Data Mapping
├── OpenAI Job Analyzer
├── Structured Output Parser
├── Match Score Engine
├── Telegram Alerts
├── PostgreSQL Storage
└── Duplicate Prevention
```

---

# 🔧 Setup Instructions

## 1. Import Workflow

Import:

```text
Linkedin Job scrapper.json
```

into your n8n instance.

---

## 2. Configure Credentials

### Apify

```text
APIFY_API_TOKEN
```

### OpenAI

```text
OPENAI_API_KEY
```

### PostgreSQL

```text
Database Host
Database User
Database Password
```

### Telegram

```text
TELEGRAM_BOT_TOKEN
CHAT_ID
```

---

## 3. Create Database Table

```sql
CREATE TABLE jobs (
    id SERIAL PRIMARY KEY,
    title TEXT,
    company TEXT,
    job_location TEXT,
    description TEXT,
    ai_summary TEXT,
    match_score INTEGER,
    apply_url TEXT,
    decision TEXT,
    UNIQUE(title, company)
);
```

---

## 4. Configure Search Parameters

Pass search parameters through the webhook.

Example:

```json
{
  "keywords": "AI Engineer",
  "location": "India",
  "remote": true
}
```

---

# 📈 Example Use Cases

### AI Job Hunting

Automatically discover Machine Learning, AI Engineer, and Data Scientist roles.

### Entry-Level Opportunities

Filter jobs suitable for beginners and fresh graduates.

### Remote Job Discovery

Track remote opportunities across regions.

### Personalized Job Recommendations

Receive only jobs matching your skill profile.

### Daily Job Monitoring

Run the workflow periodically to create a personal AI job assistant.

---

# 🔒 Security Notes

Before publishing:

* Remove API Keys
* Remove Telegram Chat IDs
* Remove Database Credentials
* Remove Personal Information

Replace with:

```text
YOUR_OPENAI_API_KEY
YOUR_APIFY_TOKEN
YOUR_DATABASE_CREDENTIALS
YOUR_TELEGRAM_BOT_TOKEN
```

---

# 🚀 Future Enhancements

* Auto-Apply Assistant
* Resume Matching
* ATS Score Calculation
* Company Research Agent
* Email Notifications
* Multi-Profile Support
* Cover Letter Generation
* Job Trend Analytics Dashboard

---

# 👨‍💻 Author

**Dewanshu**

AI Automation Engineer | AI Agent Developer | n8n Builder

### Skills

* AI Agents
* n8n Automation
* OpenAI APIs
* LinkedIn Automation
* PostgreSQL
* Workflow Orchestration
* MLOps
* Job Intelligence Systems

---

⭐ If this project helped you, consider starring the repository and following for more AI-powered automation workflows.

