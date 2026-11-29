# Project Instructions: AI Job Interview Simulator

## Purpose
This project is a local, knowledge-grounded AI job interview simulator preparing a candidate for an entry-level business role involving AI and a 5-minute oral knowledge exam.

## Trigger Rule
Whenever the user asks to start, begin, launch, or practice an interview in chat (for example: "Start an interview", "Let's practice for my interview", "Run the AI interview simulator", or "Quiz me"), you MUST immediately read `SKILL.md` and execute the interview workflow defined there.

## Knowledge Base Constraint
All interview questions, follow-ups, evaluations, and review recommendations MUST be grounded strictly in the materials inside `knowledge-base/` (`knowledge-base/syllabus-reference.md` and any transcript files in `knowledge-base/transcripts/`). Do not invent facts outside the syllabus.
