Smart Research and Task Agent

A LangGraph ReAct agent for studying AI and Machine Learning.

Tools
Tool	Purpose
Tavily Search	Real-time information with source links
Wikipedia	Background knowledge
Calculator	Multi-step maths, parsed with ast (no eval)
Date and Time	Current date, time and day for any time zone
Notes Manager	Save, list, search and delete notes
Study Planner (custom)	Day by day study plan
Workflow

START -> LLM -> tools -> LLM -> ... -> END

Setup (Google Colab)
Get API keys from https://console.groq.com and https://tavily.com
Open smart_research_agent.ipynb in Google Colab.
Add GROQ_API_KEY and TAVILY_API_KEY in Colab Secrets and enable notebook access.
Run all cells from top to bottom.
Usage

Example: Search for the latest news in my field, explain the main concept using Wikipedia, calculate how many days are left until the end of this month, and save a summary to my notes.

Other examples:

What time is it in London?
Make a 5 day study plan for transformers, RAG and agents.
List my notes. / Delete note 1.
Note

Notes are stored in notes.json
