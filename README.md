# AI Job Data Collection Agent

An automated job data collection workflow built using **n8n**. It collects job listings from the Remotive API, extracts important job details, filters listings based on Java-related roles and selected locations, and stores the results in Google Sheets.

## Features

- Automated job collection using Schedule Trigger.
- Fetches job listings through the Remotive API.
- Extracts job title, company, location, salary, and application URL.
- Filters Java-related opportunities.
- Supports Tamil Nadu and Bangalore location filtering.
- Validates job details.
- Stores collected job information in Google Sheets.

## Tech Stack

- n8n
- JavaScript
- Remotive API
- Google Sheets API
- REST API

## Workflow Architecture

1. **Schedule Trigger** – Runs the workflow daily at 9 AM.
2. **HTTP Request** – Fetches job listings from Remotive API.
3. **Code Node** – Extracts and structures job information.
4. **Java Location Filter** – Filters Java-related jobs based on selected locations.
5. **IF Node** – Validates job title and application URL.
6. **Google Sheets** – Stores the collected job details.

## Data Fields

- Job Title
- Company
- Location
- Application URL
- Description
- Salary
- Employment Type
- Posted Date
- Source
- Collected Date

## Setup

1. Install and run n8n.
2. Import the workflow JSON file.
3. Configure the Remotive API HTTP Request node.
4. Connect your Google Sheets account.
5. Select your Google Spreadsheet and Jobs sheet.
6. Execute the workflow or activate the schedule.

## Important Note

This project currently uses the Remotive API. Results depend on the listings available from that source. It does not guarantee complete coverage of all Java jobs or internships in Tamil Nadu and Bangalore.

## Future Improvements

- Integrate additional job portals and career-page sources.
- Add duplicate job detection.
- Include stipend-based internship filtering.
- Add email notifications for matching opportunities.
- Generate daily job reports.
