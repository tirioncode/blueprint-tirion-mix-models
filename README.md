# How to mix multiple models in one Tirion session

> Last updated: December 2026
>
> The observed output reflects its recorded environment and may differ by release. Check the current documentation before using these instructions in a live environment.

This guide is a follow-up to [How to install Tirion and build your first project] (https://github.com/tirioncode/blueprint-tirion-install-and-setup) and builds off of the Tirion-generated website therein.

Night Shift, a late-night coffee pop-up, lists its hours, but is the shop open right now? In this guide, we’ll add a badge to answer that question, using the CST time zone (not the visitor’s time zone, necessarily). For this specific implementation, I use GPT-6 Astra to decide the rule, GPT-6.2 Sol to implement it, and GPT-6 Luna to test it, but feel free to use the providers and models that you prefer. The plan, edit, and test all stay fresh in one conversation despite leveraging different models.

## Prerequisites

* Tirion installed, with a connected provider. To follow along exactly, your OpenAI account needs access to GPT-6 Astra, GPT-6.2 Sol, and GPT-6 Luna.

* The Night Shift index.html from the first guide.

## Step by step

### 1. Set the Plan and Build defaults

Open a fresh Tirion session by running tirion in the directory containing index.html. Enter /config. In the model assignments for each mode, set Plan → GPT-6 Astra and Build → GPT-6.2 Sol (or any other providers and models that you have access to). Confirm both assignments and return to the conversation.

![Set the Plan and Build defaults](images/step-01.png)

Use this same session for the remaining steps.

### 2. Let Astra decide whose midnight counts

Switch to Plan (/plan) mode and confirm Astra is active. Ask:

> Plan an “Open now” badge for Night Shift. We’re open 8 pm to midnight daily in Austin. Which clock should we use, and exactly when should the badge flip? Two bullets; no edits.

Check the plan before switching modes: use Austin time (America/Chicago), open at 8 pm inclusive, and close at midnight. A visitor in another time zone should see the same status at the same instant.

![Let Astra decide whose midnight counts](images/step-02.png)

### 3. Let Sol implement the existing plan

Enter /build. Confirm GPT-6.2 Sol is active, then refer to the plan without copying it:

> Implement that plan in index.html. Put the badge beside the hours. Let the status function accept a timestamp so we can test it.

![Let Sol implement the existing plan](images/step-03.png)

### 4. Switch to Luna and test midnight

Stay in Build so the model can fix a failure (should one arise). Enter /model and select GPT-6 Luna for the active session. Don’t start a new chat, but instead ask:

> Test the actual badge logic at 11:59 pm and midnight Austin time on consecutive dates. Print the local time and result for each. If either fails, fix it and rerun both.

Read the two results together: 11:59 pm → Open; 12:00 am the following day → Closed. If both pass immediately, no edit is needed.

![Switch to Luna and test midnight](images/step-04.png)

If Luna changes the code, confirm both checks pass after the edit and refresh the page.

![Switch to Luna and test midnight](images/step-05.png)

## What to know

* /config establishes the models for Plan and Build (but also Ask, Orchestrate, and Freehand). The last /model selection changes the model for the active role in this session; you don’t have to replace your configured Build default to run one test.

* All three models in the guide are from OpenAI. With another provider connected and its models available, you can also [mix providers in one Tirion session](https://tirioncode.com/blog/introducing-tirion/).
