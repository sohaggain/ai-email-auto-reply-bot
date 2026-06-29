# AI Email Auto Reply Bot

An AI-powered Email Auto Reply System built using **n8n**, **Google Gemini AI**, and **Gmail**.

This workflow automatically reads incoming emails, understands the sender's intent using Gemini AI, generates a personalized professional response, and sends the reply automatically through Gmail.

## Features

✅ Gmail Trigger for new incoming emails

✅ AI-powered email understanding using Gemini

✅ Automatic personalized email replies

✅ Human-like professional responses

✅ Reply sent directly from Gmail

✅ No coding required

✅ Built entirely with n8n

## Workflow Overview

1. New email arrives in Gmail
2. Gmail Trigger activates
3. Gemini AI analyzes the email
4. Gemini generates a personalized reply
5. Gmail sends the response automatically

Total processing time: usually under 60 seconds.

## Tech Stack

* n8n
* Google Gemini AI
* Gmail API
* Google OAuth

## Use Cases

* Customer Support
* Lead Qualification
* Business Inquiries
* Appointment Requests
* Freelance Client Communication
* Startup Operations
* Personal Productivity

## Workflow Architecture

Gmail Trigger
↓
Gemini AI
↓
Gmail Send Message

## Gemini System Prompt

You are a professional AI Email Assistant.

Your job is to analyze incoming emails and generate clear, helpful, professional, and human-like email replies.

* Understand sender intent
* Write concise responses
* Maintain professional tone
* Personalize replies
* Avoid robotic language
* Return only the email response

## Installation

### Step 1

Clone the repository.

### Step 2

Import the workflow JSON into n8n.

### Step 3

Connect Gmail credentials.

### Step 4

Connect Gemini API credentials.

### Step 5

Activate the workflow.

### Step 6

Send a test email.

## Example

Incoming Email:

Subject: Need help with AI automation

Message:
Can you help automate our customer support process?

Generated Reply:

Hi,

Thank you for reaching out.

Yes, we can help automate your customer support workflow using AI-powered solutions. Could you share more information about your current process and goals?

Looking forward to hearing from you.

Best regards

## Future Improvements

* Google Sheets logging
* CRM integration
* Slack notifications
* Multi-language support
* Attachment analysis
* Lead scoring

## License

MIT License

## Author

Sohag Gain

Founder, AI Smart Galaxy
