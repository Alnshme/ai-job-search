# Interview Preparation Guide

<!-- SETUP: STAR examples are personalized by running /setup based on your actual experience -->

## STAR Format

Structure answers as: **Situation** (context), **Task** (your responsibility), **Action** (what you did), **Result** (outcome).

Keep answers to 1-2 minutes. Be specific. End with what you learned or would do differently.

## Ready-Made STAR Examples

### 1. RAG Enrichment Pipeline (Selling.com) - Gen AI / RAG
**S:** Selling.com's platform holds a 400M+ user/company database, and 2,000+ unstructured customer conversations (via Intercom) held valuable knowledge that wasn't feeding into the AI agent system.
**T:** Build a pipeline to ingest, analyze, and convert those chat logs into structured data usable by downstream AI agents.
**A:** Engineered a Python pipeline using the Intercom API to ingest and analyze the conversations, then built an automated RAG enrichment system using LLMs to transform unstructured logs into structured JSON vector chunks (Rules, Workflows), with prompt engineering to enforce strict JSON schemas.
**R:** Significantly improved retrieval accuracy for downstream AI agents and automated what had been a manual knowledge-gap identification process.
**Use for:** "Tell me about a Gen AI/RAG project you built", "How do you handle unstructured data at scale?"

### 2. Agentic AI Interview Platform (Yudu Robotics) - Agentic AI system design
**S:** Yudu Robotics needed an AI-driven interview platform capable of autonomously evaluating candidates.
**T:** As Full Stack Developer, build the agentic architecture and integrate reasoning models for candidate ranking.
**A:** Built the platform in Python/NestJS implementing Agent-to-Agent (A2A) communication and Model Context Protocol (MCP) for autonomous tool usage, and integrated OpenAI's Chain of Thought reasoning to rank candidates with explainable decisions.
**R:** Delivered an autonomous, explainable AI ranking system.
**Use for:** "Describe a system you designed from scratch", "Tell me about your agentic AI / multi-agent systems experience"

### 3. Real-Time Data Flow Revamp (Ground0) - Ownership / efficiency improvement
**S:** Ground0 was onboarding 500+ new users weekly, and the existing data flow struggled with real-time state synchronization.
**T:** As Software Developer, own the redesign of the data flow.
**A:** Revamped the data flow using WebSockets and Redux, and separately optimized CI/CD data pipelines to speed up deployment.
**R:** Handled real-time state synchronization reliably at 500+ weekly users, and halved deployment time, accelerating the team's feedback loop.
**Use for:** "Tell me about improving a process/pipeline", "Describe a time you worked independently"

### 4. AI Proctoring Fraud Detection v2 (Yudu Robotics) - Real-time / scale
**S:** The interview platform's AI proctoring system needed a v2 capable of reliably detecting fraud during live interviews.
**T:** Build out the expanded system to process real-time audio and visual streams at scale.
**A:** Developed v2 of the AI proctoring system with 40+ endpoints, processing real-time audio/visual data streams for fraud detection.
**R:** Delivered a production-scale real-time fraud-detection system supporting the interview platform's core trust guarantee.
**Use for:** "Tell me about a real-time / high-scale system you built", "How do you approach reliability in production systems?"

## Common Tough Questions

### "Why did you leave [previous company]?"
> Each move has been a deliberate step deeper into Gen AI and agentic AI engineering: from general full-stack work at Ground0, to building an agentic AI platform at Yudu Robotics, to a dedicated Gen AI & Data role at Selling.com designing AI-first platform strategy.

### "You don't have [specific skill/experience]."
> Acknowledge the gap directly, then bridge to the closest adjacent experience (e.g., the RAG/agentic AI systems already shipped), and note a track record of picking up new stacks quickly (comfortable learning a new testing framework or tool within a weekend if a posting calls for it).

### "Where do you see yourself in 5 years?"
> Continuing to deepen expertise in applied Gen AI and agentic AI systems, growing into a role with more architectural ownership over AI platform strategy.

### "What's your biggest weakness?"
> Defaults to autonomous, independent work (consistent with an INTJ self-assessment); mitigates this by proactively looping in collaborators on shared work rather than waiting to be asked.

### "Why this company specifically?"
> Customize per company. Must reference: specific projects, company values, market position, or team structure. Never give a generic answer.

## Questions You Should Ask Interviewers

### About the Role
- "What does a typical week look like in this role?"
- "What would success look like in the first 6 months?"
- "What's the biggest challenge the team is facing right now?"

### About the Team
- "How big is the team, and how do you divide work?"
- "What does the development/project lifecycle look like, from idea to production?"
- "How do you onboard new team members?"

### About Tech & Growth
- "What's your current tech stack for [relevant area]?"
- "Is there room to grow into more architectural or strategic decisions?"
- "How does the team stay current with new tools and methods?"

### About Culture (use these to prevent disappointment)
- "How would you describe the team culture?"
- "What does professional development look like here?"
- "Is there flexibility for remote/hybrid work?"
- "What's the balance between development/new projects and maintenance work?"
- "How would you describe the leadership style in this team?"
- "What do people who thrive here have in common?"

## Phone/Video Interview Tips
- Have STAR examples written out (use this file)
- Keep a glass of water nearby
- Smile when speaking (it changes your tone)
- Ask for clarification if a question is vague
- It's OK to take 5 seconds to think before answering
- End with: "Is there anything else you'd like to know about my background?"

## After the Application (Best Practice)

### Follow-Up Etiquette
- **Don't call to "stand out"** or to learn more about the role post-submission - this risks a negative impression
- If the employer specified a timeline, respect it and wait
- If no timeline was given and significant time has passed (2+ weeks), a brief call to ask about status is acceptable
- If you have genuinely new, relevant information to share, a short follow-up is fine

### Thank-You Notes
- When you receive any update (interview invitation, rejection, or status update), send a brief thank-you message
- Express appreciation for their time and the process
- Keep it short (2-3 sentences)

## Roleplay Guidelines
When the user asks for interview practice:
1. Ask which role/company to simulate
2. Start with easy warm-up questions ("Tell me about yourself")
3. Progress to role-specific technical questions
4. Include 1-2 behavioral questions using the competencies from the job posting
5. End with a tough question or curveball
6. After each answer, give brief feedback: what worked, what to sharpen
7. Suggest which STAR example would work best for each question
