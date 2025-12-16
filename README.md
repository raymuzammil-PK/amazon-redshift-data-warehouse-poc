# Amazon Redshift Data Warehouse POC

## Overview
This project demonstrates a proof-of-concept data warehouse built using Amazon Redshift.
A large music ticket sales dataset stored in Amazon S3 is loaded into Redshift and queried
using SQL, the Redshift console, and the Redshift Data API.

## Architecture
- Data Source: Amazon S3 (text files)
- Data Warehouse: Amazon Redshift
- Access Control: AWS IAM
- Query Interfaces:
  - Redshift Query Editor
  - Redshift Data API
  - AWS CLI

## Data Model
- users: customer attributes
- date: calendar dimension
- sales: fact table containing ticket sales

## Data Ingestion
Data is loaded from S3 using the COPY command with:
- Tab and pipe delimiters
- Explicit timestamp formatting
- IAM role-based authentication

## Analytics Examples
- Total items sold on a specific date
- Top 10 buyers by quantity purchased

## Programmatic Access
Queries are executed using the Redshift Data API and AWS CLI,
returning results as JSON for application-level processing.

## Security
- IAM role used by Redshift for S3 access
- IAM policy created for data scientists with limited query permissions

## Key Learnings
- Columnar storage benefits for analytics
- Efficient bulk loading with COPY
- Importance of distkeys and sortkeys
- Secure access patterns for analytics teams
- Using Redshift programmatically via API
