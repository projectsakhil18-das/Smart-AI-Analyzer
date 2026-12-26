# Smart-AI-Analyzer
Smart AI Analyzer is a full-stack web application that uses AI to analyze articles, notes, and feedback. It generates summaries, sentiment, keywords, insights, and recommendations. Built with React, Node.js, Express, Supabase PostgreSQL, and OpenRouter, it includes Google login, saved history, sharing, and a responsive light/dark interface online.


### One-line website description

**Smart AI Analyzer is an AI-powered full-stack website that analyzes text and generates summaries, sentiment, keywords, insights, and recommendations.**

live webisite link:https://smart-ai-analyzer.vercel.app

### Website flow

```text
User opens website
        ↓
Google sign-in
        ↓
Dashboard
        ↓
User enters text
        ↓
Clicks “Analyze with AI”
        ↓
React frontend sends request
        ↓
Node.js + Express backend
        ↓
Validates Supabase user session
        ↓
Sends text to OpenRouter AI
        ↓
Receives AI analysis
        ↓
Saves result in Supabase PostgreSQL
        ↓
Displays report to user
        ↓
User can copy, share, search, or delete report
```

### System architecture flow

```text
React + Vite Frontend
        ↓ REST API request
Node.js + Express Backend
        ↓ Authentication check
Supabase Auth
        ↓ Database operation
Supabase PostgreSQL

Node.js Backend
        ↓ AI request
OpenRouter API
        ↓ AI response
Node.js Backend
        ↓
React Analysis Report
```

### Main website pages

```text
Login Page
   ↓
AI Analyzer Page
   ↓
Analysis Results
   ↓
History Page
   ↓
Profile Page
```

### Project objective

The objective of Smart AI Analyzer is to help users understand text quickly by using artificial intelligence to convert unstructured content into clear, organized, and actionable information.
