# AI Sales Qualification System

An AI-powered sales lead qualification and follow-up automation system built using n8n, Groq AI, Google Sheets, and Gmail. The workflow evaluates incoming leads, processes qualification results, updates lead records, and automates email communication.

## Overview

This project automates the lead qualification process by connecting Google Sheets with an AI-powered workflow. It uses an AI Agent to evaluate lead information, processes the results using JavaScript, updates records in Google Sheets, and sends automated email communications based on qualification conditions.

## Features

- Automatically detects new lead entries in Google Sheets.
- Evaluates lead information using an AI Agent powered by Groq.
- Processes AI-generated results using JavaScript.
- Updates lead records in Google Sheets.
- Uses conditional logic to control workflow execution.
- Sends automated email communications through Gmail.

## Technologies & Integrations

- **n8n:** Workflow orchestration and automation.
- **Groq AI:** AI-powered lead evaluation and qualification.
- **Google Sheets:** Lead data collection, storage, and record updates.
- **JavaScript:** Data processing and transformation.
- **Gmail:** Automated email communication.

## Workflow Architecture

1. **Google Sheets Trigger:** Detects newly added lead records.
2. **Conditional Check:** Evaluates incoming data using an IF node.
3. **AI Lead Evaluation:** An AI Agent powered by Groq processes and evaluates lead information.
4. **Data Processing:** JavaScript processes the AI-generated results.
5. **Google Sheets Update:** Appends or updates the corresponding lead record.
6. **Conditional Routing:** An IF node evaluates the processed information and controls the next workflow action.
7. **Automated Email:** Sends an email through Gmail when the configured condition is satisfied.

## Workflow Preview

### Complete Workflow

![Workflow Overview](screenshots/workflow-overview.png)

### AI Processing

![AI Qualification](screenshots/ai-qualification.png)

## Automation Output

### Output 1: Google Sheets Lead Record
Automatically processes the lead information and updates the corresponding Google Sheets record with the AI-generated qualification results.

![Google Sheets Output](screenshots/automation-output1.png)

### Output 2: Automated Email Communication
Sends an automated email through Gmail based on the lead qualification results and configured workflow conditions.

![Gmail Output](screenshots/automation-output2.png)

## Setup Instructions

1. Install or access an n8n instance.
2. Clone or download this repository.
3. Import the workflow JSON file into n8n.
4. Configure your Google Sheets credentials and spreadsheet.
5. Configure your Groq API credentials.
6. Set up Gmail authentication.
7. Review the workflow conditions and JavaScript configuration.
8. Test the automation using sample lead data.

## Security

API keys, authentication credentials, and private lead information are not included in this repository. Users must configure their own credentials before executing the workflow.

## Project Category

AI Automation | Lead Qualification | Workflow Orchestration | API Integration
