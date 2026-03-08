# Customease – Multi-Agent Customer Support Triage & Response System
## Overview
Customease is a multi-agent AI system designed to automate customer support workflows.  
The system analyzes customer queries, classifies their intent and urgency, retrieves relevant knowledge, and generates appropriate responses using LLM-powered agents.
The goal of Customease is to simplify customer support operations and reduce manual effort in handling support tickets.
---
## Features
- Automated customer query analysis
- Intent classification and urgency estimation
- Multi-agent workflow for task orchestration
- Knowledge retrieval from FAQ database
- Context-aware response generation using LLM
- Session memory to maintain conversation context
---
## System Architecture
The system follows a **multi-agent architecture** where each agent performs a specialized task.

Workflow:
Customer Query  
↓  
Intake Agent  
↓  
Triage Agent (Intent + Urgency Detection)  
↓  
Knowledge Agent (FAQ Retrieval)  
↓  
Response Agent (LLM-based Response Generation)  
↓  
Reviewer Agent (Quality Check)  
↓  
Final Response

---
## Technologies Used
- Python
- Gemini LLM
- JSON Knowledge Base
- Prompt Engineering
- Multi-Agent Architecture
- Natural Language Processing (NLP)
---
## How to Run

1. Clone the repository 
2. Install dependencies
3. Run the notebook or Python script to simulate the multi-agent workflow
---
## Example Use Case
Customer Query: 
"I was charged twice for my subscription. Please help."
System Output:
- Intent: Billing Issue
- Urgency: High
- Suggested Team: Billing Support
- Generated Response: Assistance message for refund process
---
## Limitations
- Uses a small FAQ-based knowledge base
- Currently supports limited query scenarios
- Not integrated with real customer support ticket systems
---
## Future Improvements
- Integrate vector databases (FAISS / Pinecone) for semantic retrieval
- Implement Retrieval Augmented Generation (RAG)
- Support multilingual customer queries
- Integrate with real customer support platforms

---
## Author
Kishore Kumar  
