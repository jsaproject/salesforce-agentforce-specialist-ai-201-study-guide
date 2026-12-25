# Salesforce Certified Agentforce Specialist (AI-201) Study Guide and Practice Questions (2026)

Practical open study guide for **Salesforce Certified Agentforce Specialist (AI-201)**: official exam format, domain weight breakdown, high-yield concepts, and 5 explained practice questions.

> Full interactive study guide and free 20-question timed mock: [PassIT AI-201 Study Guide](https://passitstudy.com/en/guides/salesforce_agentforce/) ([Español](https://passitstudy.com/guides/salesforce_agentforce/) | [Português](https://passitstudy.com/pt-br/guides/salesforce_agentforce/))

## Exam format at a glance

- **Exam code:** `AI-201`
- **Vendor:** Salesforce
- **Mock format:** 60 questions in 105 minutes
- **Passing threshold:** 72%
- **Official syllabus:** [Salesforce official exam guide](https://trailhead.salesforce.com/en/credentials/agentforcespecialist)

## Official syllabus domains and weights

Focus your first study sessions on **AI Agents** (35% of the exam).

| Domain | Weight |
| :--- | :---: |
| AI Agents | 35% |
| Prompt Engineering | 20% |
| Data 360 Fundamentals | 20% |
| Testing, Deployment, and Maintenance | 10% |
| Governance and Observability | 10% |
| Multi-Agent Orchestration | 5% |

## High-yield concepts and exam traps

### Data Sources and Connections

Agents access information through connectors that bring data from both relational sources (CRM, ERP) and external sources (emails, logs, documents).

- Structured sources => Salesforce Objects, external databases
- Unstructured sources => PDF files, emails, social media, system logs

### Autonomy vs. Assistance

An autonomous agent makes decisions and executes actions on its own without continuous human intervention, whereas an assistant requires guided prompts and human supervision to complete tasks.

> **Exam trap:** Confusing Agentforce (autonomous) with Einstein Bots (rule-based/decision trees); the exam clearly distinguishes this difference.

### Security Layers

- CRUD and FLS: The agent inherits CRUD (Create, Read, Update, Delete) and FLS (Field-Level Security) permissions from the user executing it.
- Record-level security: Agents can only access records the user has read or edit permissions for.
- Inherited from context: Permissions are evaluated at runtime based on the active user session.

- **User permissions**: Automatically applied to agent actions
- **Sensitive data**: Blocked if user lacks FLS

### Agentforce Definition

Agentforce is Salesforce's native platform for creating and customizing autonomous AI agents that operate within the CRM, capable of executing actions and making decisions based on unified data.

- **Agentforce**: Salesforce platform for autonomous AI agents within CRM
- **Autonomous**: Ability to make decisions and execute actions without continuous human intervention

### Ideal Prompt Structure

The ideal prompt follows a logical order to guide the agent: System defines the personality and rules, User provides the query context and Assistant specifies how the final response should be formatted.

- **System**: Agent personality, role, tone and constraints.
- **User**: Specific context, customer data and user question.
- **Assistant**: Expected format (JSON, text) and response structure.

## Sample practice questions (with explanations)

### Question 1

A company currently uses a menu-driven chatbot that only follows predefined decision trees. Leadership asks how an Agentforce agent fundamentally differs from this bot. What is the best description?

- **A.** It uses the Atlas Reasoning Engine to interpret intent, plan, and choose actions dynamically.
- **B.** It is only a large language model that writes free-text answers and cannot take actions in Salesforce.
- **C.** It requires a human agent to review and approve each response before it is sent to the customer.
- **D.** It is the same decision-tree chatbot with a new name, still following fixed, pre-scripted dialog branches.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A**

The Atlas Reasoning Engine is the core differentiator of Agentforce agents, enabling them to interpret user intent, dynamically plan a sequence of steps, and execute actions within Salesforce, unlike a menu-driven bot that merely follows static decision trees. Option B is incorrect because Agentforce agents are not just LLMs; they can invoke tools and update data. Option C is incorrect because human-in-the-loop is optional and configured via guardrails, not a requirement for every response. Option D is incorrect because Agentforce agents are designed to adapt and take action, not be limited to fixed dialog branches.

</details>

### Question 2

Universal Containers will deploy a Service Agent that must retrieve a customer's private order history. Some visitors are logged in and some are anonymous. What is the correct design?

- **A.** Store each visitor's order data on the shared guest user record so any visitor can read it.
- **B.** Allow every visitor, verified or not, to retrieve any customer's full order history on request.
- **C.** Disable the agent for logged-in users and serve only anonymous guests with their order history.
- **D.** Require verification before any action that exposes personal data; give guests public actions only.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: D**

Option D is correct because the design requires verification before any action that exposes personal data, giving guests only public actions to protect privacy. Option A is incorrect because storing order data on a shared guest user record would allow any visitor to read others' data, violating privacy. Option B is incorrect because allowing any visitor to retrieve any customer's full order history would expose sensitive data indiscriminately. Option C is incorrect because disabling the agent for logged-in users unnecessarily restricts legitimate access to personal order history.

</details>

### Question 3

While configuring an agent in Agent Builder, the specialist completes the agent's role, the company name, and a description. What is the primary purpose of these fields?

- **A.** They automatically grant the agent full System Administrator permissions to complete requests.
- **B.** They give the agent business context that grounds its tone, scope, and behavior.
- **C.** They replace the need to build any subagents or actions for the agent to do its work.
- **D.** They are cosmetic labels shown only in Setup and have no effect on how the agent responds.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

Option B is correct because the agent's role, company name, and description provide business context that grounds the agent's tone, scope, and behavior. Option A is incorrect because these fields do not automatically grant System Administrator permissions. Option C is incorrect because these fields do not replace the need to build subagents or actions. Option D is incorrect because these fields are functional configuration inputs, not merely cosmetic labels in Setup.

</details>

### Question 4

While building an agent, the specialist wants to see which subagent the reasoning engine selected and why, in order to debug misrouting. Where in Agent Builder can they check this?

- **A.** The Apex debug logs only, since the Builder itself surfaces nothing about routing decisions.
- **B.** The Setup audit trail, which logs each routing decision the reasoning engine makes.
- **C.** The conversation preview's reasoning details, which show the selected subagent and why.
- **D.** The org's login history, which records which subagent handled each authenticated session.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: C**

The conversation preview's reasoning panel displays the exact subagent selected by the reasoning engine and the chain of intent classification that led to that choice, which is essential for debugging misrouting. Apex debug logs may capture underlying execution but do not surface the routing decision UI within Agent Builder. The Setup audit trail tracks configuration changes, not per-session routing logic. Login history records authentication events, not subagent assignment details.

</details>

### Question 5

Universal Containers wants to ensure the agent never issues a refund above a set threshold without manager approval. Where should this guardrail primarily live for reliability?

- **A.** In the agent's display name, so reviewers can spot the approval limit.
- **B.** As explicit guardrail instructions plus a deterministic guard on the refund action.
- **C.** Only as a hopeful reminder sentence added to the agent's opening greeting message.
- **D.** In the messaging window color and theme settings for the web deployment.

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B**

Option B is correct because Agentforce guardrails are explicit instructions and deterministic checks that validate actions before execution, ensuring refunds stay within approved limits. Option A is wrong because a display name is cosmetic and offers no runtime enforcement. Option C is incorrect as a reminder in a greeting is ignored during action execution. Option D is incorrect because theme settings control appearance, not business logic or approval flows.

</details>

## Continue practicing

- **Full online study guide & flashcards:** [AI-201 Study Guide on PassIT](https://passitstudy.com/en/guides/salesforce_agentforce/)
- **5 more explained exam questions:** [AI-201 Free Exam Questions](https://passitstudy.com/en/certifications/salesforce_agentforce/practice/)
- **Free 20-question timed mock (no sign-up):** [Start free AI-201 mock exam](https://passitstudy.com/en/demo/salesforce_agentforce/#demo)
- **Complete bank (2,627 explained questions, 120 flashcards, 58 cheat-sheet cards, 6 guide chapters, €2.99 one-time, no subscription):** [AI-201 Certification Pack](https://passitstudy.com/en/certifications/salesforce_agentforce/)

## Disclaimer

Independent exam preparation notes written from public Salesforce exam objectives. Not affiliated with or endorsed by Salesforce. Contains original practice questions, never leaked dumps.
