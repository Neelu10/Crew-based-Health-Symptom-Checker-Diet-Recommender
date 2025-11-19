# Crew-based-Health-Symptom-Checker-Diet-Recommender


A Multi-Agent, LLM-powered system for symptom analysis, diagnosis reasoning, diet planning & health report generation.

This project implements an end-to-end AI health analysis workflow using LangGraph, CrewAI, and multi-agent orchestration.
Given a user’s symptom description, the system automatically:

Extracts & interprets symptoms

Generates likely common conditions (non-medical, safe reasoning only)

Produces a personalized diet & hydration plan

Compiles everything into a clean, human-readable health report

(Optional) Exports the final output as a PDF

⚠️ Note: This system is not a medical diagnosis tool.
It provides general wellness insights only.

🚀 Features
✅ Multi-Agent Health Reasoning

The workflow uses four specialized AI agents:

SymptomAgent → Extracts symptoms & health context

DiagnosisAgent → Identifies possible common conditions

DietAgent → Provides a safe, personalized diet plan

ReportAgent → Summarizes everything into a structured report

✅ Automated Health Workflow

The LangGraph pipeline processes user input through four stages:
symptom → diagnosis → diet → report

✅ Safe, non-clinical guidance

All agents are designed to avoid medical advice, prescriptions, or critical claims.

✅ PDF Report Generation

A downloadable PDF is created using ReportLab, containing:

Symptom summary

Possible conditions

Diet guidance

Final plain-language health report

✅ Pluggable LLM Engines

Supports models through:

OpenRouter

OpenAI

You can switch models by simply setting environment variables.
