---
layout: post
title: "How to Evaluate Real AI Agent Experiences Beyond Per-Turn Metrics"
subtitle: "Why traditional per-turn evaluations fail and how to measure the complete user journey"
cover-img: /assets/img/crag_chatbot_local_spc_agent_cover1.png
thumbnail-img: /assets/img/agent_experience_evaluation_system_diagram.png
share-img: /assets/img/agent_experience_evaluation_system_diagram.png
tags: [AI Agents, Agent Evaluation, User Experience, LLM Evaluation, Conversational AI, Production AI, AI Quality Assurance, Agent Monitoring, AI Testing, Agent Experience]
author: Kayhan Kaptan - Medical Physics, Quality Control, Data Science and Automation
---

[![](/assets/img/agent_experience_evaluation_system_diagram.png)](https://www.youtube.com/channel/UCWkX7E-ImVbf0O3ocAW51wg)

If you are building AI agents for real users, you absolutely need agent evaluations. They are the only way to know whether your agent actually works in production. During local testing, you can only guess how users will interact with your system. However, most evaluations today are not good enough.

What I have observed across many companies is the setup of an evaluation platform like LangSmith to monitor and evaluate every single agent response. Did it make the right tool calls? Was the response in the correct format? These per-turn metrics often pass with high scores. But when you step back and look at the full conversation, the user simply did not get what they needed. If that is the case, it does not matter how good each individual exchange appears – your agent still has a major issue.

I have seen this repeatedly with my own production agents. Local tests seem to validate individual interactions, but the overall conversation, the complete experience with the agent, is actually quite poor. In this post, I will help you understand what the complete agent experience really means and why traditional evaluations fall short. I will then show you how to use an agent like Claude Code, equipped with a skill I developed for you, to conduct this global experience evaluation. This is extremely important. Even if you start small, sampling a few conversations from your production agent each week, you will immediately identify areas for improvement.

We will set everything up from scratch. And at the end, to truly scale this process, we will look at a platform called Conviva. They solve this exact problem for companies evaluating tens of thousands of conversations every week. The core of this post is to help you build your own solution. But there comes a point where it no longer makes sense to maintain a custom solution, which is why I will show you a purpose-built platform and extract key lessons on what it takes to really scale.

To illustrate everything, I will use a sample agent: a customer support agent for a fictional outdoor equipment store. It can browse the catalog, add items to your cart, and help you track orders. The architecture and behavior are modeled on systems I have actually deployed, but I have simplified it to avoid showing real customer data.

For my evaluation platform, I use LangSmith, which tracks every conversation with my production agent. Here we have 300 simulated conversations. I used Claude Code to act as a customer 300 times, speaking with the customer service agent and interacting with the store. For each customer, Claude varied its behavior. Sometimes it looked for a specific item that might be in stock or not. Other times it knew exactly what it wanted and tried to purchase it. All conversations are tracked in LangSmith so I can examine individual tool calls and responses. I also set up an LLM-as-a-judge to get that traditional per-turn evaluation.

This version of the agent is intentionally unrefined to surface many problems. Out of 300 conversations, there were 63 in LangSmith where the LLM judge gave a score of at least 0.8 to every turn. You might think these are conversations where the customer got what they wanted because each individual response was good. But when you dig deeper, only 8 of those 63 conversations actually resulted in the customer successfully purchasing the product they were looking for before the chat ended. For all the others, the customer had to go to the store and buy the item manually. Claude Code, simulating the user, eventually did it themselves when they could not get the help they needed from the agent.

This is quite bad, and it gets worse. Here are a few more examples. Many customers in these simulated conversations asked the agent to help with an order that was not showing up. The agent simply did not have the tools to assist, like a tool to transfer the call to a human. The customer had to repeat themselves over and over. They never got what they wanted, yet the LLM judge still gave a score of 0.8 or higher to every response in those conversations. There was even one instance where the agent completely hallucinated a fake order number, and the customer had to correct it themselves. The LLM judge still scored that response as perfect in terms of accuracy.

That is surprising, but it makes sense. If we are not looking at the overall experience, we do not know that the customer had to correct the agent on that fabricated order number. Looking at just that one response, without checking the database to see if the order number is real, it appears the agent did exactly what it was supposed to do. It is unrealistic to expect your LLM judge to verify every tiny detail the agent provides. That is why it is powerful to rely on signals emitted by the user during the conversation. If they get frustrated, if they have to repeat themselves, if they have to correct something from the agent, these are all strong indicators of a broader failure in the agent experience.

Anthropic discusses this extensively in their guide to evaluating agents. They explain that for conversational agents, the quality of the interaction itself is a large part of what we need to evaluate. The fascinating thing is that by focusing on the interaction quality, we reverse the traditional logic of evaluations. Usually, with an LLM judge, we focus intensely on the agent, its tool calls, its response, and the correct format. But when we look at the agent experience globally, we focus much more on what the customer did, because we are looking for those signals. If they had to repeat themselves or correct the agent, these are major indicators that even if individual agent responses are good, it is still not sufficient.

In both cases, the underlying trace on an evaluation platform like LangSmith remains the primary data we look at to determine what to change in our agent, like the system prompt. But when we focus on the customer, we look at their actions. Are there major problems there? If we identify something, we then go examine the trace.

You might be wondering: this sounds great, but how do we actually do it? It is impossible to manually search through LangSmith for all conversations where users do not get what they want. Of course, we will use an agent to help us, at least initially. It will go through conversations, dig into LangSmith, and help us identify when users are not getting what they want. I have packaged all of this into a skill that I will show you now, and it will be linked in the description.

You can use this skill with any agent, like your Second Brain or a coding agent like Claude Code or Codex. I use Claude Code, but it does not matter. Just give this skill to an agent, and it will explore your LangSmith environment, or wherever you do your evaluations, to find these problematic conversations. The skill I have linked is a slightly more general starting point than the one I use for my customer support demo. The way you evaluate agent experience depends on your agent and your evaluation platform.

The first time you ask your agent to use this skill, it will analyze your codebase and environment to personalize the tool and will ask you clarifying questions if needed. Follow that process the first time, and after that, you will have evaluations perfectly tailored to your setup. Each time you run the skill, you give it a parameter, like examining 10 example conversations or everything from last week, and it dynamically extracts those sessions from LangSmith. It then goes through them and tags them, essentially assigning categories.

For my customer support agent, a category could be "this is about an order we are reviewing" or "this is about a product we want to buy." Your agent will often struggle with very specific types of conversations. We will tag them, analyze them, and then it will score each conversation. Each score falls into one of four categories:

- **Confirmed success:** The user got exactly what they were looking for.
- **Laborious success:** They got what they wanted but had to clarify something or repeat themselves.
- **Total failure:** They ended the conversation without getting what they wanted.
- **Other:** For miscellaneous cases where the evaluation agent cannot determine if the user got what they needed.

Let me show you what executing this skill looks like. I opened a brand new coding agent session in Claude Code. I told it to run the "agent experience report". This triggers the skill on a random sample of 10 conversations from my recent history. You can ask it to analyze an entire week, or just a random sample. I am doing a very limited sample for demonstration.

It loaded the skill, then queried LangSmith with scripts designed for this skill to extract 10 random conversations. At the top, it usually gives you a title. After finishing its analysis, the average score across all turns of the 10 extracted conversations was 0.85. 81% of turns scored 0.8 or higher. But here is the critical point. Looking at the actual agent experience, only 3 out of 10 conversations were confirmed successes, meaning the customer got what they wanted very easily. 2 out of 10 were laborious successes. 4 out of 10 were complete failures, and 1 was off-topic.

Keep in mind that your agent, my Claude Code here, is the one deciding the category for each conversation. Especially when you first start using this skill and adapting it to your application, you might sometimes disagree with its analysis. It might classify many conversations as confirmed successes when you would put them in the laborious category. Feel free to adjust the skill's command prompts as you customize it. Overall, I find using an agent to evaluate the flow of the conversation to be very accurate. I am not often in disagreement with the agent.

The skill result does not just give you the title. It also identifies patterns for us. What is actually failing and leading to a bad customer experience? This is very useful for analyzing traces and determining how to improve your agent with tools, system prompts, or any other suggestions.

For example, our pattern here is the same every time. The agent says there is nothing matching the budget, but the customer manages to find what they are looking for on the site. These are mostly failed conversations where the agent does not add the item to the cart or buy it, but the customer ends up finding it after talking to the agent. The agent said there was no women's rain jacket under $130, yet the site filter showed a "Drizzle Daily" at $99. That is probably what the people ended up buying after talking to the agent. So there is a problem with the agent's tool, or it is not configured to use the right parameters. Something is not working. The agent is failing because we know the jacket exists.

By looking at the analysis agent's output, it finds the root cause. We immediately know what we can fix in the agent. We can make that correction, test it locally, deploy it, and then repeat this monitoring process in production. In this specific case, one of the agent's tools is faulty. It only returns a maximum of five results and never takes a price argument. A search like "women's insulated jacket budget" returns a bunch of items over $150. The agent simply considers these as the entire catalog. If we added a price argument, it would get an accurate reading and give the right answer to the customer.

If for some reason the agent using the "agent experience" skill does not immediately identify the root cause as it did here, and we need to dig deeper, that is when we go to our evaluation platform like LangSmith. Even in that same conversation, we can ask our agent to help us query LangSmith to extract the traces of those problematic interactions. Whether we evaluate entire conversations or individual turns, we keep the underlying traces because they are the data we analyze once we identify the bad conversations.

No matter the problem, I can simply go to my agent, like Claude Code, and say: "I need you to look in LangSmith. We have a problem here. The agent is making a lot of queries where it is not finding all the items in the catalog. I want you to examine each tool call and each response to see what is wrong with the instructions or parameters." It will come back with potential solutions and show us the main problem. We can choose one, apply the change locally, test it, and then deploy it to production.

Once your change has been in production for a while, you need to evaluate if your fix was worth it. Did you solve the underlying user experience issue? Again, we can use our agent to perform this type of evaluation. There is another aspect that comes with the "agent experience" skill: it can compare two sets of conversations, where version two is after the fix and version one is before the fix. I said I deployed V2 yesterday with the addition of the price filter in the tool. Now I want you to compare V1 and V2. It analyzes every conversation from last week involving the two versions. Following the agent experience skill, it extracts all traces from LangSmith, performs the tagging, grouping, and calculation of all the statistics, then gives us the comparative data.

There is a lot of information here, because I worked on several other fixes, not just the price filter. For price filtering, the success rate went from 25% to 32%. A 7% increase, so progress. But there were other problems with questions about item availability in our size. That's where we saw massive improvements, because we also made other changes. In the initial version, we only had an 18% success rate for this kind of question. Now with V2, 73%. That is an incredible increase. It even tells us that the budget filter is still failing because the new filters are applied in the wrong order.

I wanted to show you an example where we attempted a change that helped a bit but not enough. This is a decidedly iterative process. You have to be patient, keep working with your agent to correct, test locally, deploy to production, re-evaluate, and repeat this cycle to make your agent increasingly reliable over time.

The craziest part is that between the two versions, the average per-turn score was 0.85 for both. It appears that no matter what, the agent was doing pretty well per turn. But there is obviously a huge difference in the overall user experience between the two versions. This proves that evaluating your agents only on a per-turn basis is insufficient. If we truly want to improve the user experience over time, we must examine the entire conversation.

Even with these changes in V2, the success rate is still not very high. There is still a lot of room for improvement. As I said, I intentionally made this agent mediocre for demonstration purposes, but we can get there by iterating.

## Scaling Evaluation with Dedicated Infrastructure

So far, we have covered the skill in detail and how you can use it yourself. The link is in the description. But I want to talk about when this stops working. Using your agent as a co-pilot or Claude Code to analyze all these conversations works reasonably well, even for hundreds of conversations. But what happens when you truly start to scale and you have thousands, tens of thousands, or even hundreds of thousands of conversations per week to analyze? At that scale, a single agent with a skill will not work because it would take too much time and too many tokens. You would be forced to sample. Sampling is risky because if you only look at a small subset of all your conversations, you might miss some important things.

Even with my testing on the previous 300 conversations, when I did two random samplings of 10 conversations, the agent focused on two very different problems. One was only about price, the other about stock checks. If we look at the whole set, we find both. Otherwise, we only identify one of these major problems.

So how do we really scale? The answer came from observing how Conviva does it. I want to show you how their platform works and the big lessons we can learn from it. Conviva has been measuring user experience for a long time. Their software runs directly in streaming applications and tracks playback for every viewer, like video start time or buffering. They did this for 20 Super Bowls and 10 Olympic Games. They do not stream the content; they measure it. Now they are doing the same thing with AI agents using agent experience analytics. They apply everything they did for video playback to agents, evaluating every conversation.

For this Conviva demo, it is an online shopping assistant, very similar to the one I used throughout this post. The first big lesson is that they start by identifying what each customer was trying to do, to group things, just like my skill does with tagging. For example, is this someone trying to add an item to their cart? Is this someone trying to find a product? They measure every conversation, not just by sampling.

The second lesson is how they keep this affordable. Instead of having the model evaluate every response, it only scores a few key points for each exchange, like whether the customer had to repeat themselves or correct the agent. They just do this once. For all subsequent evaluations, they only count these items. For example, you could say it is a laborious success if they got what they wanted but had to correct the agent twice or repeat themselves three times.

They give a great analogy with football. If you ask three different people to rate a quarterback, you will probably get three very different scores. But what a statistics team does is simply record what happened action by action. Every statistic afterwards is just counting those actions. This is very different from how my skill works, because mine forces the agent to re-read every conversation each time, which is simple when you do not need to scale. If you want to work like Conviva, you definitely need some infrastructure.

The third lesson is to divide conversations into groups, for example by department. In their demo, the agent seemed to perform well and pass every evaluation, but it was failing for a very specific group of buyers. They have an AI analyst that goes through all these segments for you and comes back with what happened, the people affected, and an example conversation. The example they found was a customer looking for a rain jacket under $150 in size M. The cause was a tool search problem, just like my earlier example. The jacket was considered a match if any version was in size M and any version was under $150, even though the size M cost $189.

This shows that with the right infrastructure, you can scale agent experience evaluation to handle massive volumes of conversations while maintaining accuracy and affordability. The key is to move from reading every conversation from scratch to efficiently tracking key user signals and segmenting conversations by intent.

By implementing these lessons, you can move beyond per-turn metrics and truly understand and improve the complete user experience with your AI agents.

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