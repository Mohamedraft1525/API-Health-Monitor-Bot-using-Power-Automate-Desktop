# API Health Monitor Bot using Power Automate Desktop

A practical API health monitoring bot built with **Microsoft Power Automate Desktop**.

The bot reads API endpoints and settings from an Excel configuration file, checks each enabled API, measures response time, classifies the result as **UP**, **SLOW**, or **DOWN**, sends Outlook alert emails when needed, writes alert logs, and generates a daily Excel health report.

This project was built to simulate a real IT monitoring process where teams need to check multiple APIs or internal services regularly without doing repetitive manual work.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Solution](#solution)
- [Features](#features)
- [Workflow](#workflow)
- [Project Structure](#project-structure)
- [Main Subflows](#main-subflows)
  - [ReadConfig](#1-readconfig)
  - [CheckAPI](#2-checkapi)
  - [SendAlert](#3-sendalert)
  - [GenerateReport](#4-generatereport)
- [Configuration File](#configuration-file)
- [Output Files](#output-files)
- [Report Columns](#report-columns)
- [Alert Email Example](#alert-email-example)
- [Logging](#logging)
- [Error Handling](#error-handling)
- [Best Practices Applied](#best-practices-applied)
- [Tools Used](#tools-used)
- [How to Run the Project](#how-to-run-the-project)
- [Scheduling the Bot](#scheduling-the-bot)
- [Sample Screenshots](#sample-screenshots)
- [Possible Improvements](#possible-improvements)
- [Use Case](#use-case)
- [Author](#author)

---

## Project Overview

This project automates the process of monitoring API availability and performance.

Instead of checking each API manually, the bot reads all required data from an Excel configuration file and performs the monitoring process automatically.

For each enabled API, the bot checks:

- Whether the API is reachable
- Whether the returned status code matches the expected status code
- How long the API took to respond
- Whether the response time is within the allowed threshold

Based on these checks, the bot classifies each API as:

| Status | Meaning |
|---|---|
| UP | The API returned the expected status code and responded within the configured time limit |
| SLOW | The API returned the expected status code but response time was higher than the configured threshold |
| DOWN | The API failed, returned an unexpected status code, or could not be reached |

At the end of the run, the bot generates an Excel report and sends it by email.

---

## Problem Statement

IT teams, support teams, and operations teams often need to monitor multiple APIs, websites, and internal services.

Doing this manually every day can cause several problems:

- Wasted time on repetitive checks
- Delayed detection of API failures
- No clear daily report
- No centralized log of incidents
- Higher chance of missing slow or unavailable services

The goal of this project is to reduce manual work and provide a simple automated monitoring process using Power Automate Desktop.

---

## Solution

The bot automates the full monitoring cycle.

It starts by reading settings and endpoint data from Excel, then loops through all enabled APIs, sends requests, measures response time, classifies the results, sends alerts when needed, and generates a final report.

The automation is designed to be easy to maintain because most values are stored in the Excel configuration file instead of being hardcoded inside the flow.

---

## Features

- Read settings from an Excel configuration file
- Read API endpoints from a dedicated Excel sheet
- Enable or disable endpoints without editing the flow
- Send web requests to configured APIs
- Measure API response time
- Compare actual status code with expected status code
- Classify API status as UP, SLOW, or DOWN
- Send Outlook alert emails for slow or down APIs
- Write alert details to a log file
- Generate a daily Excel health report
- Send the daily report by email
- Continue checking other APIs even if one endpoint fails
- Use modular subflows for better maintainability

---

## Workflow

```text
Start
  |
  v
Launch Outlook
  |
  v
Read Config File
  |
  v
Load Settings and API Endpoints
  |
  v
Loop Through Enabled APIs
  |
  v
Call API Endpoint
  |
  v
Measure Response Time
  |
  v
Compare Status Code and Response Time
  |
  v
Classify Result: UP / SLOW / DOWN
  |
  v
Send Alert if Result is SLOW or DOWN
  |
  v
Write Alert Log
  |
  v
Generate Excel Health Report
  |
  v
Send Daily Report Email
  |
  v
Close Outlook
  |
  v
End
