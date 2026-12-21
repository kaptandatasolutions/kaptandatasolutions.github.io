---
layout: post
title: Build Your Second Brain with Claude Code A Complete Step-by-Step Guide  
subtitle: How I automated 30 hours per week using Context, Connections, Capabilities, and Cadence  
cover-img: /assets/img/crag_chatbot_local_spc_agent_cover1.png
thumbnail-img: /assets/img/second_brain_architecture_with_claude_code.jpeg
share-img: /assets/img/second_brain_architecture_with_claude_code.jpeg
tags: [Claude Code, second brain, AI automation, knowledge management, productivity]  
author: Kayhan Kaptan - Medical Physics, Quality Control, Data Science and Automation
---

[![](/assets/img/second_brain_architecture_with_claude_code.jpeg)](https://www.youtube.com/channel/UCWkX7E-ImVbf0O3ocAW51wg)

A “second brain” is more than a note‑taking system – it’s a personal AI assistant that remembers, connects, and acts on your behalf. Using Claude Code, I built a second brain that saves me 25‑30 hours every week by automating research, email drafting, content creation, and knowledge maintenance. In this guide, I’ll show you the exact architecture and step‑by‑step process so you can build your own.

The entire system rests on four pillars: **Context**, **Connections**, **Capabilities**, and **Cadence**. Once you understand these, you can assemble a second brain that works for you around the clock.

---

## Step 1: Build the Context (Memory System)

Your second brain needs a durable memory that Claude Code can read and update. I use a simple folder of Markdown files – no separate database. The core is an **LLM wiki**:

- **Index file** – loaded at the start of every conversation. It lists every entity (clients, projects, repositories) and concept (frameworks, processes) in your knowledge base.
- **Entity / Concept files** – each contains two sections:  
  – **Current state** – a mutable summary of the latest facts.  
  – **Log** – append‑only entries that track changes over time.  
  This dual structure keeps the LLM grounded in current reality while preserving history.

Beyond the wiki, I maintain four essential memory files:

- **soul.md** – defines the behaviour of the AI: when to ask for approval, how to present results, and where to act autonomously.
- **user.md** – describes my tone, goals, and priorities so the AI can imitate me.
- **repositories.md** – an index of active code repositories (optional, but useful for developers).
- **memory.md** – a high‑level snapshot of ongoing work, recent activities, and next steps. It is updated daily by a scheduled routine.

### Daily Journal & Summary Hook

A Claude Code hook runs at the end of each session. It summarises the conversation and extracts key facts into a daily log file. Later, a daily routine scans these logs and decides what to promote into `memory.md` or update in the entity files. This keeps your memory fresh without manual effort.

---

## Step 2: Establish Connections (Integrations)

Your second brain must talk to the tools you already use. You have two options:

- **MCP servers** – quick to set up directly in Claude Desktop or the terminal.
- **Custom CLI scripts** – more control. I write small command‑line tools that connect to Gmail, Google Calendar, Slack, and task management platforms.

Crucially, I only grant the permissions I want. For example, my Gmail connection can read emails and create drafts, but never send anything automatically. Each connection is referenced in my skills, so the AI knows exactly which tool to invoke for a given task.

---

## Step 3: Define Capabilities (Skills)

Skills are Markdown documents that describe a complete workflow. They are the secret sauce that turns a generic LLM into a domain‑specific assistant. Each skill specifies:

- **Trigger** – a phrase or command that activates it.
- **Steps** – a list of actions, often calling connections and reading the knowledge base.
- **Expected output** – e.g., an email draft, a diagram, or a summary.

For instance, my **email‑drafting skill** tells Claude Code to:
1. Fetch recent email threads via the Gmail CLI.
2. Read my `user.md` and past emails to match my tone.
3. Apply rules I’ve defined for different types of messages.
4. Create drafts and update my knowledge base if I provide feedback.

Skills can be shared and adapted. I’ve published a starter skill that builds the entire second brain structure from scratch – link in the resources.

---

## Step 4: Implement Cadence (Scheduling)

To make your second brain proactive, schedule routines that run without your initiation. Claude Code’s built‑in scheduler (available in the desktop app) lets you define recurring tasks.

**Live example – building a weekly review skill:**

I asked my second brain to create a skill named `weekly-review` that:
- Reads the daily logs of the past week.
- Checks `memory.md` and all entity files for inconsistencies.
- Highlights overdue tasks, duplicate commitments, and new additions.
- Generates an HTML report with cross‑references to the original notes.

After planning, Claude Code wrote the skill autonomously, tested it against my vault, and saved it. I then turned the skill into a **scheduled routine**: every Friday at 3:55 PM it runs in the cloud, updates my knowledge base, and pushes changes to the main branch. Now the review waits for me each week, and my memory stays in sync.

---

## Putting It All Together

The four C’s form a virtuous cycle:

- **Context** gives the AI a deep understanding of your world.
- **Connections** let it interact with your real‑life tools.
- **Capabilities** turn that understanding into useful actions.
- **Cadence** makes those actions happen automatically.

You can start small: just the LLM wiki and one skill. As you get comfortable, add more connections and schedule recurring tasks. Because the entire system lives in Markdown files, it’s trivial to evolve – Claude Code can even write new skills and routines for you.

I’ve linked a complete set of my core skills and the LLM wiki template below. Use them as a foundation, then tailor them to your own workflow. With an afternoon of setup, you’ll have a second brain that pays for itself every single week.

---

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kaptan Data Solutions</title>
    <style>
        .citation {
            background-color: #f3e8ff;
            border-left: 4px solid #8b5cf6;
            padding: 20px;
            margin: 20px 0;
            border-radius: 8px;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            line-height: 1.6;
        }
        .citation h3 {
            color: #6b21a8;
            margin-top: 0;
        }
        .citation a {
            color: #7c3aed;
            text-decoration: none;
        }
        .citation a:hover {
            text-decoration: underline;
        }
        .expertise-list {
            margin: 15px 0;
        }
        .hashtags {
            font-weight: bold;
            color: #7c3aed;
            margin-top: 15px;
        }
    </style>
</head>
<body>
    <div class="citation">
        <h3>🔍 Discover Kaptan Data Solutions — your partner for medical-physics data science & QA!</h3>

    <p>We're a French startup dedicated to building innovative web applications for <strong>medical physics, and quality assurance (QA)</strong>.</p>

    <p>Our mission: provide hospitals, cancer centers and dosimetry labs with powerful, intuitive and compliant tools that streamline beam-data acquisition, analysis and reporting.</p>

    <p>
      <a href="https://kaptandatasolutions.github.io/">🌐 Explore all our medical-physics services and tech updates</a><br>
      <a href="https://kaptan-data-solutions.app/">💻 Test our ready-to-use QA dashboards online</a>
    </p>

    <p><strong>Our expertise covers:</strong></p>
    <div class="expertise-list">
      📊 Interactive dashboards for linac performance & trend analysis<br>
      🔬 Patient-specific dosimetry and image QA (EPID, portal dosimetry)<br>
      📈 Statistical Process Control (SPC) & anomaly detection for beam data<br>
      🤖 Automated QA workflows with n8n + AI agents (predictive maintenance)<br>
      📑 DICOM-RT / HL7 compliant reporting and audit trails
    </div>

    <p>Leveraging advanced Python analytics and n8n orchestration, we help physicists automate routine QA, detect drifts early and generate regulatory-ready PDFs in one click.</p>

    <p>Ready to boost treatment quality and uptime? Let’s discuss your linac challenges and design a tailor-made solution!</p>

    <div class="hashtags">
      #MedicalPhysics #Radiotherapy #LinacQA #DICOM #DataScience #Automation
    </div>

    <p><a href="https://kaptandatasolutions.github.io/submit-project/">Request a quote</a></p>
        
        <p>Get in touch to discuss your specific requirements and discover how our tailor-made solutions can help you unlock the value of your data, make informed decisions, and boost operational performance!</p>
        
        <div class="hashtags">
            #DataScience #Automation #Python #n8n #Streamlit #DataAnalysis #AI #Visualization
        </div>
        
        <p><a href="https://www.kaptan-data-solutions.app/contact/">Submit your project brief and receive a proposal</a></p>
    </div>
</body>
</html>