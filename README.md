# Complaint Classifier

Automatically routing consumer financial complaints to the right product team using classic ML and LLMs.

## Problem

Complaint teams at banks receive thousands of text complaints from customers. 
Today, staff read each complaint and manually decide which product it is about 
(for example, credit card or mortgage) so it can be sent to the right team.
This manual process is slow and costly, and mistakes send complaints to the wrong team.

**Goal:** given the text of a complaint, predict the product it is about.

- **Users:** complaint-handling staff at a bank
- **Input:** complaint text written by a customer
- **Output:** predicted product category (and the model's confidence)

This project uses public data from the 
[CFPB Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/)
to simulate this real-world use case.

## Status

In progress: Stage 1, data exploration