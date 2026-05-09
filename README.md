# LLM Agent Guide for Real Work

Live English site: https://temuulene.github.io/llm-agent-guide/
Live Mongolian site: https://temuulene.github.io/llm-agent-guide/mn/
GitHub repository: https://github.com/temuulene/llm-agent-guide

This repository now includes:

- an expanded English guide in this file
- a Mongolian guide in `GUIDE.mn.md`
- an English MotoCMS recovery playbook in `MOTOCMS-RECOVERY.md`
- a Mongolian MotoCMS recovery playbook in `MOTOCMS-RECOVERY.mn.md`
- a one-page incident checklist in `INCIDENT-CHECKLIST.md`
- a Mongolian one-page incident checklist in `INCIDENT-CHECKLIST.mn.md`
- a MotoCMS inspection checklist in `MOTOCMS-INSPECTION-CHECKLIST.md`
- a Mongolian MotoCMS inspection checklist in `MOTOCMS-INSPECTION-CHECKLIST.mn.md`
- an English website in `index.html`
- a Mongolian website in `mn/index.html`

If you want the fastest path:

1. Read this README once.
2. Open the website locally in a browser.
3. Send the Mongolian version to your brother.
4. Publish the site with GitHub Pages so he can open it on any device.

This guide is for someone who:

- has intermediate English
- is comfortable using a computer, but is not a software engineer
- wants to use AI agents for real work, not just for fun
- cannot spend money on subscriptions right now
- wants to stand out at work and create better career opportunities

If that sounds like you, the main idea is simple:

You do not need to become a programmer first.
You need to become the person who can turn unclear work into clear instructions, then use AI tools to do the first 60 to 80 percent faster.

That is how you start standing out.

## How to Use This Guide

Do not try to memorize everything.
Use it like a field manual.

- read the first half to understand the strategy
- copy the prompts that match your work
- try one website task and one office or lab task
- keep what works and ignore what does not

The mistake is not failing.
The mistake is reading about AI for weeks without using it on real work.

## Emergency: If a MotoCMS Site Is Flagged as Unsafe

This is no longer a generic website improvement situation.
It is an incident response situation.

If Google Safe Browsing says the site is unsafe and that it sends visitors to harmful websites, the most likely pattern is:

- a malicious redirect
- an injected external script or iframe
- compromised admin or hosting credentials
- hacked files outside the normal page editor

Important:
Google warns that browser warnings can vary by browsing context.
Search Console Security Issues should be treated as the source of truth when you verify what was found and whether it is fixed.

### What to do first

1. Notify the organization and stop treating this as a normal content-editing task.
2. Confirm access to all critical systems: MotoCMS admin, hosting control panel, SFTP or FTP, database access, domain registrar, DNS, Search Console, analytics, and tag managers.
3. Take a full backup or snapshot before changing anything, but do not assume the backup is clean.
4. Change passwords for MotoCMS admin, hosting, SFTP or FTP, database users, registrar, and any connected admin email accounts.
5. Look in Search Console Security Issues for the exact category and sample affected URLs.
6. Ask the hosting provider to scan the account and provide a list of recently modified files.

### Why admin access might not be enough

MotoCMS admin access helps, but it may not be sufficient.
If the infection lives in server files, injected scripts, redirect rules, or hosting-level code, someone also needs hosting and file-level access.

If your brother only has MotoCMS admin access and not hosting or SFTP access, he should still lead the process, but he will need help from whoever controls the server.

If the browser warning appears on the MotoCMS admin login URL itself, assume the admin page may also be compromised.
Do not casually type credentials into that page from a normal machine and browser until password rotation and hosting-level inspection are already underway.

### Where to inspect first in a MotoCMS setup

Common places to inspect first:

- admin users and roles
- header and footer custom code
- analytics or tag manager snippets
- custom HTML or script widgets
- popups, embeds, and third-party integrations
- uploaded files or unusual media assets
- files on the hosting account that changed recently

If you want the detailed version, use these playbooks:

- `MOTOCMS-RECOVERY.md`
- `MOTOCMS-RECOVERY.mn.md`

If you want the fastest action documents during an incident, use these checklists:

- `INCIDENT-CHECKLIST.md`
- `INCIDENT-CHECKLIST.mn.md`
- `MOTOCMS-INSPECTION-CHECKLIST.md`
- `MOTOCMS-INSPECTION-CHECKLIST.mn.md`

## The Big Opportunity

Most people still use AI like a search box.
They ask one question, get one answer, and stop.

An agentic approach is different.
You give the AI a job, context, files, constraints, and a goal.
Then you let it plan, draft, revise, explain, and sometimes write code or create documents.

In plain language:

- normal AI use = "answer this question"
- agentic AI use = "help me finish this task from start to finish"

If your managers do not understand AI yet, that is not a disadvantage.
It is an opening.
If you become the first person in your workplace who can use AI agents well, you can produce faster drafts, better summaries, cleaner website ideas, and more polished work than people who are still doing everything manually.

## The Shift From Chatting to Running Workflows

The biggest difference between casual AI use and professional AI use is this:

- casual use ends when you get one answer
- professional use continues until the task is packaged, reviewed, and ready to show someone

Use this four-step loop:

1. Ask for a plan.
2. Ask for a draft.
3. Ask for a critique.
4. Ask for a final version in a manager-friendly format.

That loop is simple, but it changes the quality of the result.

## What You Should Believe From Day One

1. You are not too late.
2. You do not need perfect English.
3. You do not need paid tools to start.
4. You do need discipline, judgment, and repetition.
5. You must always review important output before using it.

## The Best Free-First Starter Stack

Do not try to use every tool for everything.
Use each one for what it does best.

### 1. VS Code

Use it as your main work desk.
Even if you are not writing a lot of code yet, it is still useful because it gives you one place for files, notes, prompts, drafts, and AI-assisted editing.

### 2. GitHub Copilot Free

Use it inside VS Code for:

- code suggestions
- code explanations
- editing small website files
- agent-style help inside the editor
- understanding existing folders and files

Free tier note:
It has real limits, so use it for focused work, not for random chatting all day.

### 3. Claude Free

Use it for:

- planning work
- rewriting unclear text
- simplifying English
- turning rough ideas into clean drafts
- explaining technical things in plain language
- improving prompts before you paste them into coding tools

Important:
Claude Free is useful.
Claude Code is not the free starting point.
Treat Claude Code as a later upgrade if you eventually have budget.

### 4. ChatGPT Free

Use it for:

- brainstorming
- writing and rewriting
- comparing options
- limited coding help
- limited Codex experiments

Important:
Free ChatGPT can help, but deeper Codex use is limited.
Do not build your whole workflow around heavy Codex usage if you cannot pay.

### 5. Google AI Studio / Gemini

This is one of the strongest no-cost tools for serious experimentation.
Use it for:

- prompt testing
- content generation
- code generation
- trying structured workflows
- comparing outputs with other models

Note on "Google Antigravity":
Google changes names and experiments often.
For practical use, treat Google AI Studio and Gemini as the main Google starting point.
If your Google account also gives you access to tools like Jules or newer coding agents, treat those as bonus tools, not as your foundation.

### 6. Perplexity Free

Use it mainly for:

- research
- finding sources
- checking facts
- getting cited answers quickly
- building a first research summary before rewriting it elsewhere

Important:
Perplexity is strong for research.
Perplexity Labs is not the free-first path.

## The Best Default Workflow for a Beginner

If you feel overwhelmed by many tools, use this default workflow:

1. Use Perplexity to research and gather sources.
2. Use Claude or ChatGPT to turn those notes into a plan or draft.
3. Use VS Code and Copilot when files, folders, HTML, CSS, or code are involved.
4. Use Google AI Studio when you want another strong free model to compare against.
5. Before showing anyone the result, ask one tool to critique the draft and another tool to rewrite it more clearly.

This is not the only workflow.
It is just the easiest useful starting workflow.

## The Simple Rule for Choosing a Tool

Use this rule until it becomes natural:

- for research with sources: use Perplexity
- for writing, planning, and simplification: use Claude or ChatGPT
- for code and website files in VS Code: use Copilot
- for free experimentation and model comparison: use Google AI Studio

Do not waste time arguing about which model is best.
Use the one that helps you finish the task.

## Your One-Afternoon Setup

Do this once.
After that, you can start real work.

### Step 1. Install the basics

Install:

- VS Code
- Git for Windows
- a modern browser like Chrome or Edge

### Step 2. Sign into the services you already have

Make sure you can log into:

- GitHub
- Claude
- Perplexity
- ChatGPT
- Google

### Step 3. Set up VS Code

Inside VS Code:

1. Sign in with your GitHub account.
2. Install the GitHub Copilot extension.
3. If VS Code asks you to activate Copilot Free, do that.
4. Learn where chat or agent mode appears in the editor.

### Step 4. Create your work folders

Create one main folder on your computer called `ai-work`.
Inside it, create folders like:

- `website-projects`
- `lab-work`
- `reports`
- `prompts`
- `portfolio`

Why this matters:
If your files are organized, AI tools help more.
If your files are scattered, you waste time.

### Step 5. Learn one tiny Git habit

You do not need advanced Git at first.
Just learn this basic idea:

- a project lives in a folder
- Git helps you track changes in that folder
- GitHub helps you keep a safe copy online

At minimum, learn how to:

- create a GitHub repository
- save your project there
- update it after important changes

You do not need to master Git before using agents.
You only need enough skill to avoid losing your work.

### Step 6. Make one test project immediately

Do not stop after setup.
Create one practice folder and do a real task in it.

Example starter projects:

- `website-homepage-redraft`
- `lab-sop-cleanup`
- `public-info-note`

Inside that folder, put:

- one text file with the original material
- one text file with your AI prompts
- one final draft

That makes the learning real.

## The Five-Part Prompt Formula

For most useful work, write prompts in this order:

1. Goal
2. Context
3. Constraints
4. Output format
5. Quality check

Example:

> Goal: Help me improve the homepage text for my organization's website.
> Context: The audience is citizens, pet owners, and partner organizations. The current tone is too formal and unclear.
> Constraints: Use simple English. Keep it trustworthy and professional. Do not make false medical claims.
> Output format: Give me 3 headline options, 1 short introductory paragraph, and 5 service bullets.
> Quality check: Explain why each option would work for a public website.

If the task is big, add one more sentence:

> First give me a step-by-step plan before doing the work.

That single sentence often makes the output much better.

## What Good Inputs Look Like

When people say AI gave a weak answer, often the real problem is weak input.

Good input usually includes:

- who the audience is
- what the result should accomplish
- what the tone should feel like
- what must not be changed
- what the output should look like
- what the AI should check before finishing

Bad input is short and lazy.
Good input is specific and useful.

## The Right Mindset: Treat AI Like a Junior Coworker

Do not treat AI like magic.
Treat it like a smart junior coworker who is fast, tireless, and sometimes confidently wrong.

That means:

- give it enough context
- tell it what success looks like
- check its work
- fix weak output
- ask for a second version when needed

Bad users say:

> Make this better.

Better users say:

> Rewrite this page for ordinary citizens. Use shorter sentences, clear headings, and a more modern tone. Keep the same meaning. Then show me the old and new structure side by side.

## Your First 7 Days

Do not try to become an expert in one weekend.
Just stack small wins.

### Day 1: Set up the tools

- install VS Code and Git
- activate Copilot Free
- open Claude, ChatGPT, Google AI Studio, and Perplexity
- ask each tool to explain one task in simple English

### Day 2: Audit your organization's website

Use Claude, ChatGPT, or Perplexity with this prompt:

> Review this website as if you are a public user visiting for the first time. Tell me what is unclear, old-fashioned, too formal, or hard to trust. Then give me the top 10 improvements in priority order.

### Day 3: Rewrite one page

Take one page like:

- homepage
- about page
- contact page
- service page

Ask the AI to rewrite it in clearer language.

### Day 4: Create a better website draft

Use Copilot or Google AI Studio to generate:

- a cleaner page structure
- a simple HTML prototype
- better section headings
- a mobile-friendly layout idea

### Day 5: Improve one lab or office workflow

Choose one real task, such as:

- summarizing a procedure
- drafting an internal email
- turning rough notes into a checklist
- cleaning up a training document

### Day 6: Build one reusable prompt

Save one strong prompt for:

- website content
- report writing
- SOP drafting
- research summaries

### Day 7: Prepare one visible demo

Show someone:

- before and after website text
- before and after document structure
- a prototype page
- a faster reporting workflow

Do not try to impress people with technical terms.
Impress them with visible results.

## What the First 30 Days Should Look Like

Week 1 is about setup and small wins.
Week 2 is about repetition.
Week 3 is about visible outputs.
Week 4 is about showing value.

### Week 1: Learn the workflow

- set up tools
- test prompts
- improve one page or one document
- save your first working prompt library

### Week 2: Build repeatable routines

- use AI every workday on at least one real task
- compare two tools on the same assignment
- learn which tool you trust most for which type of work

### Week 3: Create visible assets

- make one website improvement draft
- make one cleaner internal document
- make one summary or checklist somebody else can actually use

### Week 4: Package and present

- collect before and after examples
- estimate time saved
- prepare one short demonstration for a manager or coworker

That month will teach more than 100 social media posts about AI.

## Website Work Playbook

This section matters because website work is the easiest place to create visible wins.
Even small improvements are easy for managers to see.

### Website task 1: Audit the current site

Prompt:

> I want to improve my organization's website. Act like a UX reviewer, content strategist, and public-service communications editor. Review the text, structure, trust signals, clarity, and user journey. Give me: 1) the biggest problems, 2) quick wins, 3) a 30-day improvement plan.

### Website task 2: Rewrite homepage copy

Prompt:

> Rewrite this homepage copy for ordinary citizens. Use simple, trustworthy language. Keep it professional. Make the organization sound modern, capable, and public-service oriented. Give me 3 versions: conservative, modern, and stronger public-facing.

### Website task 3: Improve page structure

Prompt:

> Here is the current page text. Reorganize it into a better website structure with a hero section, short explanation, key services, trust section, and contact section. Explain why your structure is better.

### Website task 4: Generate a simple prototype

If the site is code-based or if someone can later implement code changes, use a coding tool.

Prompt:

> Create a simple, clean homepage prototype in HTML and CSS for a public veterinary organization website. The style should feel trustworthy, modern, and easy to read on mobile. Use placeholder text first. Keep the code simple and easy to edit.

### Website task 5: Understand existing files in VS Code

If you open a website project folder in VS Code, ask Copilot:

> Read this project and explain it to me like I am new. Which file controls the homepage? Which files contain styles? Which files are safe to edit first if I only want to change text and layout?

That one prompt can save hours.

### Website task 6: Make safer edits

Do not say:

> Fix the whole website.

Say:

> Change only the homepage hero section and service cards. Do not touch other pages. First explain what you plan to change. Then make the edit.

Smaller scope gives better results and reduces mistakes.

### If the site is WordPress or another CMS

Even if you cannot edit code directly, you can still use AI for:

- rewriting page text
- planning page structure
- drafting FAQ sections
- writing announcement posts
- drafting service descriptions
- creating better calls to action

You can prepare the content with AI first, then paste the final result into the website editor.

### What a good website improvement package looks like

If you want to impress a boss, do not just say "I rewrote the website."

Prepare a small package with:

1. a one-page summary of the current problems
2. a rewritten version of one important page
3. a simple mockup or prototype
4. a short list of next steps in priority order

That feels more professional than showing random ideas.

### Three high-value website wins for a beginner

If you are not sure where to start, start here:

1. rewrite the homepage so ordinary citizens understand it faster
2. improve the contact or service page so people know what to do next
3. create one clean mobile-friendly prototype that shows the site can look more modern

## Veterinary and Lab Work Playbook

This is where you can become unusually valuable.
Many people think AI is only for programmers.
That is wrong.

If you work in a veterinary or lab environment, AI can help you produce better thinking, better writing, and better structure around technical work.

### Use case 1: Turn messy notes into a procedure

Prompt:

> Turn these rough notes into a clear step-by-step procedure. Use numbered steps, clear warnings, required materials, and a short final checklist. Keep the wording formal but easy to follow.

### Use case 2: Summarize regulations or guidelines

Prompt:

> Summarize this regulation in plain English for staff who are busy and not legal specialists. Give me: 1) what it requires, 2) what staff must do, 3) common mistakes to avoid, 4) a short version for training.

### Use case 3: Draft internal emails faster

Prompt:

> Draft a professional internal email based on these points. Keep it respectful, concise, and clear. Give me one normal version and one more diplomatic version.

### Use case 4: Create public-facing information

Prompt:

> Write a public information note for citizens about this veterinary topic. Use simple language. Avoid jargon. Keep it accurate and calm. Include a short headline, key points, and a clear action section.

### Use case 5: Build training material

Prompt:

> Create a short training handout for new staff based on this procedure. Use sections, bullet points, common errors, and 5 quick questions to check understanding.

### Use case 6: Research with citations

Use Perplexity for the first pass.

Prompt:

> Research this topic and give me a concise answer with sources. Separate well-supported facts from uncertain or changing information.

Then take the result to Claude or ChatGPT and say:

> Rewrite this research summary into plain English for internal staff. Keep the meaning, but make it easier to understand.

### High-value wins in a lab or public veterinary office

The easiest wins are usually not advanced science.
They are communication, structure, and consistency.

Good starting targets:

- clearer SOPs
- faster meeting summaries
- cleaner training handouts
- public information notes that ordinary people can understand
- better formatted inspection or process summaries
- shorter internal updates that still sound professional

If you do these well, people notice.

## A Daily Agentic Workflow You Can Actually Follow

Use this simple routine.

### Every morning

Ask:

> Here are my tasks for today. Group them into: 1) deep work, 2) quick wins, 3) tasks that AI can help me draft first.

### Before starting a large task

Ask:

> Help me plan the fastest good-quality way to finish this task. Tell me what I should do myself, what AI should draft first, and what must be checked manually.

### After getting a draft

Ask:

> Critique this draft. What is weak, unclear, repetitive, risky, or unprofessional? Then improve it.

### At the end of the day

Save:

- one good prompt
- one useful output
- one lesson about what worked

That is how you build your own system.

## A Weekly Operating System

If you want this to change your career, use a weekly rhythm.

### Monday

- identify the 2 or 3 tasks most worth improving with AI

### Tuesday

- use AI to create first drafts and alternatives

### Wednesday

- refine the strongest draft and get critique from another model

### Thursday

- turn one result into something visible: page draft, memo, checklist, prototype, or summary

### Friday

- save good prompts, archive your best output, and note what to show next week

This turns AI from curiosity into habit.

## How to Work Well With Free Tiers

Because you are using free plans, work smart.

### Scope work into smaller jobs

Bad:

> Build my whole website.

Better:

> Rewrite the homepage headline and first three sections.

### Use the right tool for the right job

- research in Perplexity
- writing in Claude or ChatGPT
- code edits in Copilot
- experiments in Google AI Studio

### Save good outputs

Do not keep paying with time for the same thinking.
If a prompt worked well once, save it in your `prompts` folder.

### Reuse structure

If you create one good SOP prompt, email prompt, or website prompt, you can use it many times.

## Privacy, Safety, and Professional Judgment

This section is non-negotiable.

Do not paste confidential or sensitive government, lab, or personal data into public AI tools.

That includes things like:

- names
- phone numbers
- personal identifiers
- internal documents that should stay private
- sensitive lab results
- unapproved reports
- anything that could create legal or ethical problems if leaked

If you need AI help on sensitive work:

- remove names
- remove identifying details
- replace specific values with placeholders
- summarize the case instead of pasting raw material

Also remember:

- AI can invent facts
- AI can misunderstand regulations
- AI can sound confident while being wrong

For anything important, you must verify the final result yourself.

## How to Impress Superiors Who Know Nothing About AI

Do not try to impress them by saying:

> I used a cutting-edge multi-agent workflow.

That usually does not help.

Instead, show:

- a clearer homepage draft
- a better public information page
- a faster report format
- a more professional internal memo
- a one-page summary of a complex issue
- a cleaner training checklist

Managers care about visible outcomes.
They care about:

- speed
- clarity
- professionalism
- fewer mistakes
- better public-facing work

### A simple formula for showing value

When you show your work, frame it like this:

1. Here was the original problem.
2. Here is the improved version.
3. Here is how much time it saved.
4. Here is why this is better for the organization.

That is much stronger than just saying "AI helped me."

### Boss-ready examples you can show

Here are examples of things a manager can understand in 30 seconds:

- old homepage text versus improved homepage text
- a confusing procedure versus a clean checklist version
- an unstructured report versus a one-page executive summary
- a plain text idea versus a simple visual prototype

If the improvement can be seen quickly, your case becomes stronger.

## Build a Small Portfolio of Wins

Inside your `portfolio` folder, keep examples like:

- before and after website copy
- prototype screenshots
- report templates
- training checklists
- research summaries
- document rewrites

You are not only improving your current job.
You are also building proof that you can work in a more modern way.

That proof matters when new opportunities appear.

## If English Feels Like a Barrier

Use AI to reduce the language burden.
You do not need to fight the tool.

You can say:

> Rewrite your answer in simpler English.

Or:

> Explain this like I am intelligent but new to the topic.

Or:

> Keep the technical meaning, but use shorter and easier sentences.

If needed, you can also ask for a Mongolian explanation after you get the English version.
What matters is understanding the work, not looking perfect.

## Prompts You Can Reuse Immediately

### Prompt: Website audit

> Act as a website reviewer for a public organization. Review this website for clarity, trust, structure, outdated language, and user experience. Give me the top problems, quick wins, and a practical improvement plan.

### Prompt: Homepage rewrite

> Rewrite this homepage text in simple, professional English for ordinary citizens. Make it clearer, warmer, and more modern without sounding casual.

### Prompt: Explain codebase

> Read this project and explain what each main file does. Tell me which files are safest for a beginner to edit if the goal is to improve text and layout only.

### Prompt: SOP draft

> Turn these notes into a clean SOP with purpose, required materials, numbered steps, common mistakes, and a quick checklist.

### Prompt: Internal memo

> Turn these points into a professional internal memo. Keep it concise, clear, and respectful. Then suggest a better subject line.

### Prompt: Research summary

> Research this topic and summarize the strongest facts with sources. Separate confirmed facts from uncertain or disputed claims.

### Prompt: Boss-ready summary

> Turn this work into a one-page summary for a manager who does not know AI. Focus on business value, time saved, and visible improvement.

## What to Avoid

Avoid these common mistakes:

- using AI for sensitive data without anonymizing it
- asking huge vague questions
- trusting the first answer too quickly
- using one tool for every job
- talking too much about AI instead of outcomes
- trying to look advanced instead of being useful

## A Realistic Goal for the First 30 Days

If you take this seriously for one month, a realistic goal is this:

- improve at least one website page
- create at least three reusable prompts
- speed up your writing and reporting
- create one small portfolio of visible wins
- become the person in your workplace who knows how to get practical results from AI

That is already enough to change how people see you.

## A 30-60-90 Day Career Roadmap

If you keep using this approach, here is a realistic path.

### First 30 days

- learn the tools
- produce a few visible wins
- build confidence

### By 60 days

- become faster than before on writing, summarizing, and drafting
- have a reusable prompt library
- have 3 to 5 concrete examples of improved work

### By 90 days

- become the person other coworkers ask for help
- contribute more confidently to website or communications improvements
- have proof that you can work in an AI-first way

That is where better opportunities often begin.

## Paid Upgrades for Later

Do not start here.
Start free first.

But later, if money becomes available, the most useful upgrades are likely:

- Claude Code, if you begin doing heavier code tasks
- higher ChatGPT tiers, if you want more serious Codex use
- richer GitHub Copilot plans, if you live in VS Code every day
- Perplexity Pro, if research becomes a major part of your workflow
- Google's newer coding-agent tools, if they become clearly available and useful for your account

Paid tools are not the main advantage.
Skill is the main advantage.

## How to Publish the Website for Free

The easiest free option is GitHub Pages.

This repository is already structured for that approach:

- `index.html` is the English homepage
- `mn/index.html` is the Mongolian homepage
- `styles.css` and `app.js` are shared by both pages

Basic publish flow:

1. Put this folder into a Git repository.
2. Push it to GitHub as a public repository.
3. Enable GitHub Pages from the `main` branch and the repository root.
4. Open the published URL and share it.

If you want to test locally first, just open `index.html` in a browser.

If you later want a custom domain, you can add that after the basic site is live.

## Final Message

The biggest mistake would be waiting until you feel "ready."

You are ready enough now.

Start with one page, one report, one procedure, one prompt, one demo.
Do not try to master the future in a week.
Just become more useful, more modern, and more effective than you were yesterday.

That is how people begin to notice.

That is how careers change.