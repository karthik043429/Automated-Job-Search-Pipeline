Overview
A fully automated job search workflow built on n8n that scrapes LinkedIn job listings, uses an AI agent to evaluate and enrich each posting, logs results to Google Sheets, and delivers curated alerts via Telegram — all on a scheduled trigger.

Built as a Data Analyst actively looking for opportunities. This workflow removes manual job hunting and surfaces only high-signal roles — automatically, every day.


Workflow Steps
1.Schedule Trigger — Runs the pipeline on a defined cron schedule
2.Download File + Extract from PDF — Pulls and parses the source resume/config PDF
3.Google Sheets — Read Rows — Loads existing tracked jobs to avoid duplicates
4.Create Search URL + Fetch LinkedIn Jobs — Builds a dynamic LinkedIn search URL and scrapes HTML job listings
5.Split Out + Loop Over Items — Iterates over each job posting individually
6.HTTP Request + HTML Extraction — Fetches full job page and extracts structured content
7.AI Agent (OpenRouter) — Evaluates job fit, extracts key fields, and scores the listing
8.Edit Fields + Append to Google Sheets — Structures and logs enriched job data
9.If + Telegram Alert — Sends a message for high-match jobs only

Tech Stack

n8n (self-hosted)
OpenRouter Chat Model
Google Drive API
Google Sheets API
Telegram Bot API
LinkedIn (web scrape)
HTML parser nodes


Setup

Import the workflow JSON into your n8n instance.
Add credentials: Google OAuth, Telegram Bot token, OpenRouter API key.
Set your LinkedIn search URL parameters in the Create Search Url node.
Point the Google Sheets nodes to your tracker spreadsheet.
Activate the schedule trigger.


Why I Built This
Manual job searching is repetitive and time-consuming. As a Data Analyst, I wanted a pipeline that mirrors how I approach data problems — automated ingestion, structured storage, and intelligent filtering — applied to my own job hunt.
