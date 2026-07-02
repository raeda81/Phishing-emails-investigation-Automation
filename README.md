# Phishing-emails-investigation-Automation
This project automates the investigation of reported or suspected phishing emails using n8n. 
The workflow performs multiple threat intelligence checks and email authentication validations to help security analysts quickly assess whether an email is malicious.


****
Automated Phishing Email Investigation using n8n
Project Description

This project automates the investigation of reported or suspected phishing emails using n8n. The workflow performs multiple threat intelligence checks and email authentication validations to help security analysts quickly assess whether an email is malicious.

Prerequisites

Before running the workflow, download the suspicious email as an .eml file (email message format) and provide it as the input to the workflow.

Once the .eml file is uploaded, the workflow automatically performs the following investigations:

1. Sender Domain Analysis
Retrieves the sender's domain.
Checks the domain reputation using VirusTotal via API.
Retrieves the domain creation date using RDAP (rdap.org).
Note: Some domains may not return RDAP information depending on the registrar or TLD.
2. Sender IP Analysis

The workflow extracts the sender's IP address and performs:

VirusTotal IP reputation check (API).
AbuseIPDB reputation check (API).
3. Email Header Validation

The workflow compares the following email headers to identify possible spoofing attempts:

From
Return-Path
Reply-To

It highlights whether these addresses match or differ.

4. Email Authentication Checks

The workflow validates whether the email successfully passes:

SPF (Sender Policy Framework)
DKIM (DomainKeys Identified Mail)
DMARC (Domain-based Message Authentication, Reporting, and Conformance)
5. URL Extraction and Analysis

The workflow extracts all URLs found within the email body and performs two levels of analysis:

Checks every URL against VirusTotal using its API.
Submits each URL to URLQuery.net for dynamic sandbox analysis and retrieves the analysis results through the URLQuery API.
API Requirements

To use this project, you must create your own API credentials for the external services used by the workflow.

Required services include:

VirusTotal
AbuseIPDB
URLQuery.net

After obtaining your API keys, update the corresponding credentials in the n8n workflow before execution.

Outcome

This automation significantly reduces the manual effort required during phishing investigations by combining email parsing, reputation checks, email authentication validation, and URL sandbox analysis into a single automated workflow.
