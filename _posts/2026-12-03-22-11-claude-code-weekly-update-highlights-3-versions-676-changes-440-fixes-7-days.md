---
layout: post
title: Claude Code Weekly Update Highlights: 3 Versions, 676 Changes, 440 Fixes in 7 Days
subtitle: A Deep Dive into the Latest Improvements for Smarter AI-Assisted Coding
cover-img: /assets/img/crag_chatbot_local_spc_agent_cover1.png
thumbnail-img: /assets/img/claude_code_weekly_update_highlights.png
share-img: /assets/img/claude_code_weekly_update_highlights.png
tags: [Claude Code, AI coding tools, software development, code review, MCP connectors, AI automation, developer tools]
author: Kayhan Kaptan - Medical Physics, Quality Control, Data Science and Automation
---

[![](/assets/img/claude_code_weekly_update_highlights.png)](https://www.youtube.com/channel/UCWkX7E-ImVbf0O3ocAW51wg)

In the fast-paced world of AI-assisted coding, staying updated is crucial. Over the last seven days alone, Claude Code has seen three version releases, encompassing 676 changes and 440 fixes. This rapid iteration means your development environment is being refined nearly every hour. Let's walk through the most impactful updates you need to know about.

## 1. Automatic Context Compaction at 400,000 Tokens

One of the biggest changes is the automatic compaction of the context window. While Claude Code offers a window of up to 1 million tokens, the most efficient range for token usage is between 350,000 and 400,000 tokens. Previously, power users manually limited their windows, but now this optimization is automatic for everyone.

Why does this matter? The token range from 400,000 to 1 million is where most token waste occurs. By keeping the context compacted to around 400,000 tokens, you consume fewer tokens for both prompts and the model's responses, making your workflow far more economical.

**How to ensure you have the latest version:**
Before launching Claude, run `claude update` in your terminal to get the latest release. If you've set up automatic updates, you'll already be on the newest version.

## 2. Smarter Working Memory Management

Previously, after every conversation summary, Claude would automatically reload all previously sent and downloaded files. This meant even irrelevant or bulky files were reloaded, wasting tokens unnecessarily.

Now, Claude retains only the summary. If it needs to reference a specific file, it will read it from scratch on demand. This is a much more intelligent approach to working memory, saving significant tokens for everyone, from beginners to experts.

## 3. Code Review Rules That Are Finally Followed

A long-awaited feature has arrived: custom review rules. You can now create a `review.md` file at the root of your project and define specific instructions in plain text. These rules are automatically followed when you run a code review command.

You can place a `review.md` file at the project root or inside subdirectories. For example, a `review.md` in your `documentation` folder will apply different review criteria than one at the root. This gives you fine-grained control over how Claude audits your code.

## 4. One-Line MCP Connector Setup

Connecting tools via the Model Context Protocol (MCP) is now dramatically simpler. You can add any MCP—whether it's an off-the-shelf connector for CRM, Eleven Labs, Blender, or a custom-built one—using a single command line.

For example:
```
claude mcp add web-my-agenda
```

This streamlined setup makes integrating external tools significantly faster. Additionally, these MCP connectors are now available in the Claude web application (cloud.ai), though you'll need a paid plan to use them.

## 5. New Hook: Interrupt Source Tracking

Hooks are automated actions that trigger at specific moments using predetermined code. A new hook called "Interrupt" has been introduced. It activates when Claude's work is interrupted mid-process (due to network bugs, system errors, or manual stops).

The key improvement: this hook now records the source of the interruption. It tells you whether the interruption was caused by you, another session, or the system itself. This is invaluable for team environments and for building development memory bases in tools like Obsidian. By tracking who or what caused breakdowns, you can refine your configuration, fix recurring errors, and build a more reliable workflow over 30 days or more.

## 6. Audit for Legacy Agent Code

For those who have used Claude Code for several months, or who have worked with other AI models (like older Opus versions), your codebase likely contains outdated guard rails and unnecessary overhead. These remnants include forced loops, redundant callbacks, excessive code splitting, and irrelevant comments.

Now you can run a single command:
```
claude api-harness audit
```

This scans your project for obsolete code written for older models, proposes a correction plan, and waits for your approval before making changes. It's a powerful way to clean up legacy artifacts—just be sure to review the suggestions carefully to avoid conflicts with your own custom systems.

## 7. Cloud Sessions with Plugin Support

If you work with Claude Code on remote servers or in the cloud via cloud.ai, you'll appreciate this update. Previously, plugins (stored in `~/.claude/skills`) were not loaded in remote sessions, forcing you to duplicate them. Now, your skills are automatically loaded into cloud sessions. This eliminates the previous "carnage" of missing plugins and repetitive setup.

## 8. Tab Completion and Inline File Opening

A few comfort improvements help you code faster:
- **Tab completion for skills:** Type `/` followed by part of a skill name, press Tab, and it auto-completes. This is especially useful for long skill names.
- **Click-to-open files:** When Claude cites a file in the conversation, you can click it to open the file at the exact line mentioned, directly beside the chat.

## 9. Security: Expiring Permissions

For the "computer use" feature (where Claude can click and type on your behalf), permissions now expire automatically: after 2 hours of inactivity and a maximum of 24 hours regardless. This prevents leaving a permission open indefinitely, which could be a security risk if someone gains access to your PC or if an AI agent persists more than allowed.

## 10. Custom Model Selection Improvements

If you use custom models in Claude Code, when your model list exceeds 25 options, a search bar now appears. This saves you from scrolling through a long list—just type the model name to find it quickly.

## 11. Linux and ARM Windows Support

On Linux and Windows PCs with ARM processors, the command `claude desktop` now opens a session in the desktop application. If you're on those platforms, test it out to see if it improves your workflow.

## 12. Slack and Scheduled Tasks Flexibility

Scheduled tasks (automated jobs that run at fixed times) are now more flexible. You can set them to run once or on a custom calendar. For example, instead of running an automation every day at 9 AM (including days you don't work), you can specify only the days you need. This saves tokens and effort.

On Slack, a new "Claude Tag" feature allows you to copy settings from one channel to another. If you have a highly customized channel with automations, you can duplicate those settings to a new channel and then tweak them.

## 13. Expanded Mods Library

For creators and advanced users, mods (plugins) now gain 40 new building blocks. These include capabilities like reading responses as they stream, reacting to keyboard inputs, resuming conversations without conflicts, and more. They are essentially small but powerful widgets that can be added or removed to avoid bloat.

If you are technically inclined, exploring these 40 new mods is highly recommended. They can help you save tokens, compress time, and even earn more money by fine-tuning your workflow.

## 14. Visual Updates in VSCode

For those still using VSCode, the extension's look has been updated. Check it out if you're in that environment—though many power users have migrated to more agentic, less rigid tools.

## Conclusion

With 440 fixes in just one week, Claude Code is evolving at a breathtaking pace. The most important takeaway is the automatic 400,000-token context compaction, a decision that will save tokens and money for everyone, even beginners who weren't aware they were burning through credits.

The other updates—from smarter memory management and customizable code reviews to better plugin support in the cloud and improved security—make Claude Code a more reliable, efficient, and powerful assistant for developers at all levels.

If you noticed any updates I missed, feel free to share them in the comments. And if you found this useful, like, share, and subscribe for more deep dives into cutting-edge AI coding tools.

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
---