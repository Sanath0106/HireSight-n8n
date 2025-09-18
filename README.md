# HireSight : Email-to-Events Automation

Welcome to HireSight! This project features dual automation suites that streamline placement and hiring workflows through intelligent email processing and event management.

## What's Inside

The project contains two interconnected n8n automation suites in `HireSight.json`:
- **Email Automation Suite**: Processes Gmail triggers and enriches placement data
- **Event Automation Suite**: Handles webhook events and creates calendar entries

## How It Works

HireSight operates as two coordinated automation systems:

### Email Automation Suite
1. **Gmail Trigger** monitors placement-related emails
2. **Raw Data Extractor** pulls key information from messages  
3. **Structured Data** processor organizes content using AI
4. **Data Enrichment** enhances records with Gemini and Tavily research
5. **Google Sheets Integration** stores and updates organized data

### Event Automation Suite  
1. **Webhook Trigger** receives event data
2. **Event Processor** handles incoming placement events
3. **Company Info Lookup** gathers additional company details
4. **Calendar Event Creator** generates calendar entries
5. **Telegram Notifications** sends real-time updates

## What You'll Need (Credentials & API Keys)

- Gmail OAuth2 for email monitoring
- Google Sheets & Calendar OAuth2 for data management  
- Google Gemini API for AI processing
- Tavily API for company research
- Telegram Bot API for notifications

## Workflow Diagram
![n8n Workflow](docs/workflows/n8n-workflow.png)

That's it! The complete workflow is in HireSight.json - happy automating!