---
framework_version: 1.0.0
---

# Interview Preparation Guide

<!-- SETUP: STAR examples are personalized by running /setup based on your actual experience -->

## STAR Format

Structure answers as: **Situation** (context), **Task** (your responsibility), **Action** (what you did), **Result** (outcome).

Keep answers to 1-2 minutes. Be specific. End with what you learned or would do differently.

## Ready-Made STAR Examples

<!-- These are populated by /setup from your actual experience. Below are templates showing the format. -->

### 1. Concurrent EV-Charging Session-State Race Condition (Concurrency & Architecture)
**S:** At Enercent Technologies, simultaneous EV-charging sessions rendered on the same screen in production Flutter apps were experiencing data races and state-consistency bugs.
**T:** Diagnose the root cause and design a reliable concurrent session-state management mechanism across the multi-tenant white-label apps.
**A:** Redesigned real-time session-state isolation and synchronization using Clean Architecture boundaries so each active charging session's BLE/API stream updates deterministically without cross-session interference.
**R:** Eliminated a recurring class of production data-consistency bugs across the app portfolio.
**Use for:** "Tell me about a hard bug you solved", "How do you handle concurrency/state management?"

### 2. TruePower & EV App Startup + Runtime Performance Optimization (Performance Engineering)
**S:** Production Flutter apps in the EV-charging portfolio suffered from ~6s cold startup times and frame drops during heavy background sync.
**T:** Cut startup latency and improve overall runtime responsiveness without breaking offline-first reliability.
**A:** Introduced lazy loading, widget rebuild optimization, isolate-based background processing, legacy code refactoring, and offline-first data sync.
**R:** Reduced app startup time by ~50% (6s → 3s) and improved overall runtime performance by ~35%.
**Use for:** "Tell me about a performance optimization", "How do you profile and optimize mobile apps?"

### 3. Resilient Dio Networking & Payment Gateway Migration (Reliability & Ownership)
**S:** Mobile apps communicating with chargers and backend APIs experienced ~25% higher failed requests under flaky networks, and the business needed to migrate payments from Razorpay to HDFC.
**T:** Build a fault-tolerant networking layer and execute the payment gateway migration with zero production disruption across white-label flavors.
**A:** Architected a centralized Dio networking layer (token refresh, request cancellation, retry strategies, centralized error handling) and led the Razorpay-to-HDFC migration plus release sign-off gates.
**R:** Reduced failed API requests by ~25% and shipped the HDFC payment migration cleanly across all white-label app flavors.
**Use for:** "Describe end-to-end ownership", "How do you handle API reliability and third-party integrations?"

### 4. Arise CLI & CI/CD Pipeline Optimization (Developer Tooling & Automation)
**S:** Bootstrapping new Flutter projects with consistent Clean Architecture and routing was repetitive, and at Kaza, GitHub Actions deployments took 90 minutes.
**T:** Automate project scaffolding via an open-source CLI and optimize CI/CD deployment workflows.
**A:** Built Arise (YAML-driven template engine in Dart with automated GitHub Actions CI) and refactored Kaza's GitHub Actions pipeline.
**R:** Published Arise v1.1.0 to pub.dev with 0 validation warnings and 169+ downloads; cut Kaza's deployment time by 94% (90 min → 5 min).
**Use for:** "Tell me about a side project or automation you built", "How do you improve team velocity?"

<!-- Add more STAR examples as needed. Aim for 4-6 covering different competencies. -->

## Common Tough Questions

### "Why did you leave [previous company]?"
> [PREPARE YOUR ANSWER - be honest, forward-looking, no negativity about former employer]

### "You don't have [specific skill/experience]."
> [PREPARE YOUR ANSWER - acknowledge the gap, bridge to adjacent experience, show willingness to learn]

### "Where do you see yourself in 5 years?"
> [PREPARE YOUR ANSWER - show ambition aligned with the role's growth path]

### "What's your biggest weakness?"
> [PREPARE YOUR ANSWER - genuine weakness with concrete mitigation strategy]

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
