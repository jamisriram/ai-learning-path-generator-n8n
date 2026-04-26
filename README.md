# 🚀 Learning Path Generator AI Agent

An intelligent AI-powered learning planner built with n8n that automatically generates structured learning paths, finds resources, creates documentation, and schedules your study sessions in Google Calendar.

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [How It Works](#how-it-works)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Setup Instructions](#setup-instructions)
- [Configuration](#configuration)
- [AI Agent Logic](#ai-agent-logic)
- [Scheduling Details](#scheduling-details)
- [Output Format](#output-format)
- [Example](#example)
- [Known Issues](#known-issues)
- [Future Improvements](#future-improvements)
- [Contributing](#contributing)
- [License](#license)

## Overview

The Learning Path Generator transforms a simple learning goal into a fully actionable learning system:

📅 Day-wise learning plan
🔍 Curated resources (videos, articles, docs)
📄 Auto-generated Google Docs
🗓️ Scheduled calendar events

All powered by an autonomous AI agent.

**Example input:**
> "Create a 5-day learning plan for React starting tomorrow"

## Features
- ✅ AI-generated structured curriculum (beginner → advanced)
- ✅ Automatic resource discovery using web search
- ✅ Google Docs creation with full learning plan
- ✅ Google Calendar scheduling (daily sessions)
- ✅ Smart date handling (today, tomorrow, next Monday, custom date)
- ✅ Fully automated workflow (no manual steps)

## How It Works

The workflow is built using n8n AI Agent architecture:

```
Chat Trigger → AI Agent → Tools (Docs, Calendar, Search)
```

### Execution Flow

1. **User Input**
   - User provides a learning goal via chat

2. **Curriculum Planning**
   - AI breaks goal into day-wise structure

3. **Date Resolution**
   - Determines start date based on user input

4. **Resource Research**
   - Uses SerpAPI to fetch:
     - YouTube videos
     - Articles
     - Documentation

5. **Document Creation**
   - Creates a Google Doc with title

6. **Content Generation**
   - Populates full structured learning plan

7. **Calendar Scheduling**
   - Creates daily 2-hour events

8. **Final Output**
   - Returns:
     - Google Doc link
     - Calendar summary
## Architecture

### Workflow Nodes

- **Chat Trigger** - Entry point for user input
- **AI Agent** - Orchestrates the entire workflow
- **Google Gemini Chat Model** - Generates curriculum and content
- **SerpAPI** - Searches for learning resources (or HTTP workaround)
- **Google Docs (Create + Update)** - Creates and populates learning documents
- **Google Calendar (Create Event)** - Schedules study sessions

### Workflow Diagram

![n8n Learning Path Generator Workflow](screenshots/Workflow.png)

**Workflow JSON:** See [Learning Path Generator.json](Learning%20Path%20Generator.json)

## Tech Stack

| Component | Tool |
|-----------|------|
| Automation | n8n |
| AI Model | Google Gemini (gemini-2.0-flash) |
| Search | SerpAPI |
| Docs | Google Docs API |
| Scheduling | Google Calendar API |
## Setup Instructions

### Step 1: Clone Repository

```bash
git clone https://github.com/jamisriramai-learning-path-generator-n8n.git
cd learning-path-generator
```

### Step 2: Import Workflow into n8n

1. Open n8n
2. Click **Import Workflow**
3. Upload the [Learning Path Generator.json](Learning%20Path%20Generator.json) file

### Step 3: Configure Credentials

See the [Configuration](#configuration) section below.

## Configuration

### Google Gemini API

1. Get API key from [Google AI Studio](https://aistudio.google.com)
2. In n8n, add credentials with type **Google Gemini (PaLM) API**
3. Paste your API key

### SerpAPI

1. Sign up at [serpapi.com](https://serpapi.com)
2. Copy your API key
3. In n8n, add credentials with your API key

> **⚠️ Note:** If SerpAPI node fails, use an HTTP Request node as a workaround

### Google Docs & Drive API

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project
3. Enable the following APIs:
   - Google Docs API
   - Google Drive API
4. Configure OAuth consent screen
5. Create OAuth 2.0 credentials (Desktop application)
6. Add the credentials to n8n

### Google Calendar API

1. In the same Google Cloud project, enable **Google Calendar API**
2. Use the same OAuth credentials created above
3. Connect to n8n
## AI Agent Logic

The agent follows a strict 7-step execution process:

1. **Plan curriculum** - Break down the learning goal into structured topics
2. **Determine start date** - Parse user input to set the study start date
3. **Research resources** - Find relevant videos, articles, and documentation
4. **Create document** - Initialize a Google Doc for the learning plan
5. **Update document** - Populate with day-wise content and resources
6. **Create calendar events** - Schedule daily study sessions
7. **Return final output** - Provide links to the doc and calendar summary

> Full prompt logic is included in the [Learning Path Generator.json](Learning%20Path%20Generator.json) file

## Scheduling Details

### Default Schedule

- **Duration:** 2 hours/day
- **Time:** 11:00 AM – 1:00 PM
- **Timezone:** +05:30 (IST)

### Date Input Rules

| Input | Behavior |
|-------|----------|
| "tomorrow" | Uses next day |
| "next Monday" | Calculates next Monday |
| Custom date | Uses given date |
| None | Defaults to today |
## Output Format

### Google Docs Structure

```
Day 1: Topic Name
━━━━━━━━━━━━━━━━━━━━━
Description: [Overview of what you'll learn]

Key Learning Points:
• Point 1
• Point 2
• Point 3

Reference Links:
🎥 Video: [URL]
📰 Article: [URL]
📚 Docs: [URL]

Duration: 2 hours
```

### Calendar Event

- **Title:** Day X: [Topic Name]
- **Description:** Full learning content
- **Time:** 11:00 AM – 1:00 PM
- **Reminders:** Enabled (15 min before)
## Example

### Input
```
Create a 3-day Python learning plan starting tomorrow
```

### Output

✅ **Google Doc** - 3-day Python learning roadmap with:
   - Daily topics and learning points
   - Curated video and article links
   - Clear descriptions

✅ **Calendar Events** - 3 scheduled sessions:
   - Day 1 (Tomorrow): Python Basics
   - Day 2: Data Structures
   - Day 3: Functions & Modules

✅ **Resource Links** - Collection of:
   - YouTube tutorials
   - Official documentation
   - Practice articles
## Known Issues

⚠️ **SerpAPI Integration**
- The SerpAPI node may occasionally fail in the current n8n AI Agent version
- **Workaround:** Replace with an HTTP Request node to directly call SerpAPI


## Inspiration

This project demonstrates how AI agents combined with automation tools can replace manual planning and turn learning ideas into fully executable systems instantly. It's a proof of concept for intelligent workflow automation.

---

**Built with ❤️ using n8n + Google Gemini**