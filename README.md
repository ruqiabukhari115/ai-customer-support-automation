# AI-Powered Customer Support Automation

## Project Overview

This project is an AI-powered customer support automation system built with **n8n, Python-independent API integrations, Groq AI and Google Sheets**.

It automatically analyzes incoming customer messages, classifies support requests, assigns priority levels and departments, generates suggested responses and routes tickets for normal processing or human review.

The goal is to reduce manual customer support work, organize incoming requests and improve the consistency of ticket handling.

## Tools and Technologies

- **n8n** – Workflow automation and orchestration
- **Groq API** – AI-powered customer message classification
- **Google Sheets** – Support ticket storage and error logging
- **HTTP Request** – API communication
- **JavaScript** – JSON parsing and data processing
- **Webhooks** – Receiving customer messages and human approval decisions

## How It Works

1. **Receive Customer Message:** An n8n webhook receives customer information, order details and the message.
2. **AI Classification:** The Groq API analyzes the message and returns structured JSON.
3. **Parse and Process:** The workflow extracts the AI response and combines it with the original customer information.
4. **Human Review Routing:** High-priority messages, product issues and return requests are routed for human review.
5. **Normal Processing:** Other messages are marked ready for support.
6. **Google Sheets Storage:** Support tickets are saved with their category, priority, suggested response, processing status and human decision.
7. **Human Approval:** A separate workflow receives approval or rejection decisions and updates the corresponding ticket.
8. **Error Logging:** A dedicated error workflow records automation errors in Google Sheets for review.

## Support Categories

The AI classifier identifies five categories:

- Order Status
- Product Issue
- Return Request
- Payment Issue
- General Inquiry

It also assigns a priority level (High, Medium, or Low) and a relevant department.

## Project Workflows

The project contains three separate n8n workflows:

- **Customer Support Automation:** Main workflow for receiving, classifying, routing and saving support tickets.
- **Human Approval Handler:** Processes approval or rejection decisions and updates ticket records.
- **Error Logging:** Captures workflow execution errors and stores them for review.

## Testing

The system was tested using multiple customer support scenarios including:

- General inquiries
- Order status questions
- Damaged product complaints
- Return requests
- Payment issues
- Human approval and rejection
- Automation error logging

Eight project test scenarios were completed successfully.

## Project Structure

```text
Day37_AI_Customer_Support_Automation/
│
├── README.md
│
├── workflows/
│   ├── customer_support_automation_PUBLIC.json
│   ├── human_approval_handler_PUBLIC.json
│   └── error_logging_PUBLIC.json
│
├── screenshots/
│
└── documentation/
```

## Setup and Usage

1. Install and start n8n.
2. Import the required workflow JSON files.
3. Configure your own Groq API credentials.
4. Connect your own Google Sheets account.
5. Create a Google Spreadsheet with the required worksheet names and column headings.
6. Configure webhook URLs and workflow connections.
7. Test the workflows using sample customer messages.

**Security Note:** The exported public workflow files are demonstration copies. They do not include working credentials. Users must configure their own API credentials, Google Sheets connections and webhook URLs. Do not expose unauthenticated production webhooks publicly.

## Limitations

- AI-generated classifications and responses may require human verification.
- Google Sheets is used as the storage layer rather than a production database.
- The suggested responses are generated for support staff the system does not automatically send replies to customers.
- This project does not process refunds or verify actual payments.

## Author's Note

This project was developed as a practical demonstration of AI-powered workflow automation, API integration, structured data processing, human-in-the-loop workflows and error handling using n8n.
