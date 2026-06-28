# Workflow Documentation

## Trigger

Manual trigger simulates a customer request.

## Input Data

Customer name:
John Smith

Customer issue:
Air conditioner stopped working and water is leaking.

## AI Processing

The AI Agent analyzes:

- Problem description
- Urgency
- Recommended response

## Output

The AI generates:

- Issue summary
- Priority classification
- Recommended action

## Architecture

Customer Request

↓

n8n Workflow

↓

AI Agent

↓

Local LLM (Ollama)

↓

Structured Response