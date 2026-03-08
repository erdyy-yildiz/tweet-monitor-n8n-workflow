# 🐦 Midas Tweet Monitor

An automated n8n workflow that monitors X (Twitter) for mentions of **@getmidas** related to **opsiyon** (options) and **vergi** (tax), analyzes their sentiment using AI, and routes them to the right action automatically.

---

## 🔍 What It Does

Every 30 minutes, the workflow:

1. **Searches X** for tweets containing `@getmidas opsiyon`, `@getmidas vergi`, `Midas opsiyon`, or `Midas vergi`
2. **Deduplicates** tweets to ensure nothing is processed twice
3. **Analyzes** each tweet using Claude AI (Anthropic) to detect intent, sentiment, topic and generates a Turkish summary
4. **Routes** each tweet to the correct action based on the analysis:

| Intent | Action |
|--------|--------|
| 📋 Request | Logged to Google Sheets for product team review |
| 🚨 Complaint / Critical | Immediate email alert sent |
| ✨ Compliment / Positive | Logged to Google Sheets for weekly report |

---

## 🧱 Workflow Structure

```
Schedule Trigger (every 30 min)
      ↓
Search Tweets (X API)
      ↓
Remove Duplicates (within run)
      ↓
Remove Duplicates (across runs)
      ↓
Analyze Sentiment & Intent (Claude AI)
      ↓
Parse AI Response
      ↓
Route by Intent (Switch)
      ├── 📋 Request       → Google Sheets (Feature Requests)
      ├── 🚨 Complaint     → Gmail (Immediate Alert)
      └── ✨ Compliment    → Google Sheets (Positive Tweets)
```

---

## 🛠️ Requirements

### Accounts & API Keys
- **X Developer Account** — Basic tier or above (for tweet search)
- **Anthropic API Key** — for Claude AI sentiment analysis
- **Google Account** — for Google Sheets and Gmail

### n8n Nodes Used
- Schedule Trigger
- X (Twitter) node
- Remove Duplicates node (x2)
- Basic LLM Chain + Anthropic Chat Model
- Code node
- Switch node
- Google Sheets node (x2)
- Gmail node

---

## ⚙️ Setup Instructions

### 1. Import the workflow
- In n8n, go to **Workflows** → **Import**
- Upload `Midas_Tweet_Monitor_Safe.json`

### 2. Configure credentials
Replace all `YOUR_CREDENTIAL_ID` placeholders by connecting:

| Node | Credential Needed |
|------|------------------|
| Search Tweets | X OAuth2 |
| Anthropic Chat Model | Anthropic API Key |
| Google Sheets nodes | Google OAuth2 |
| Gmail node | Gmail OAuth2 |

### 3. Set up Google Sheets
Create a spreadsheet called `Midas Tweet Monitor` with two sheets:

**Sheet 1 — Feature Requests**
```
tweet_id | username | text | tweet_url | created_at | intent | sentiment | summary | topic | in_reply_to_user_id
```

**Sheet 2 — Positive Tweets**
```
tweet_id | username | text | tweet_url | created_at | topic | summary | sent
```

### 4. Update the Gmail node
- Replace `YOUR_EMAIL@gmail.com` with your actual email address

### 5. Update Google Sheet IDs
- Replace `YOUR_GOOGLE_SHEET_ID` with your actual spreadsheet ID
- You can find this in your Google Sheet URL:
  `https://docs.google.com/spreadsheets/d/YOUR_GOOGLE_SHEET_ID/edit`

### 6. Activate the workflow
- Toggle the workflow to **Active** in n8n
- It will start running every 30 minutes automatically

---

## 🤖 AI Analysis Fields

Each tweet is analyzed and classified into:

| Field | Possible Values |
|-------|----------------|
| `intent` | `request`, `complaint`, `compliment`, `neutral` |
| `sentiment` | `positive`, `negative`, `neutral` |
| `topic` | `opsiyon`, `vergi`, `other` |
| `summary` | One sentence summary in Turkish |

---

## 📧 Email Alert Example

When a complaint is detected, an immediate HTML email is sent containing:
- Twitter username
- Tweet date
- Topic (opsiyon / vergi)
- Sentiment
- Original tweet text
- AI-generated Turkish summary
- Direct link to the tweet

---

## 📌 Notes

- The workflow uses **mock data** (pinned) on the Search Tweets node for testing. Remove the pin when going live.
- X API **Basic tier ($100/month)** is required for tweet search. Free tier does not support search endpoints.
- Claude AI model used: `claude-sonnet-4-5`
- Duplicate tweets are filtered both **within** the same run and **across** previous runs using n8n's built-in deduplication.

---

## 📁 Files

```
├── Midas_Tweet_Monitor_Safe.json   # n8n workflow (credentials removed)
└── README.md                       # This file
```
