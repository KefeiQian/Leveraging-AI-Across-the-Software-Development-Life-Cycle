# Leveraging AI Across the Software Development Life Cycle (SDLC)

**Author**: Kefei Qian

## Introduction

Artificial Intelligence (AI) is transforming software development, offering tools that augment human capabilities at every stage of the lifecycle. By integrating AI into the SDLC, teams can accelerate delivery, improve quality, and reduce the cognitive load on developers.

This guide outlines how to leverage AI throughout the entire journey of **developing a software product**, from the initial spark of an idea to its final deployment and maintenance. We will follow the standard Software Development Life Cycle (SDLC) as our roadmap:

1.  **Requirements, Design & Planning**: Clarifying what to build and how.
2.  **Implementation (Coding)**: Writing the code.
3.  **Testing & QA**: Ensuring reliability.
4.  **Bug Fixing**: Polishing the product.
5.  **Deployment & Maintenance**: Delivering and sustaining value.

## Available AI Tools

Here is an overview of the AI agents we have available and their primary strengths:

*   **Claude (via Claude Code/Anthropic)**: The "Deep Thinker." Best for complex coding tasks, architectural reasoning, and analyzing large codebases. Codeblend heavily uses Claude Code's plugin & skills for development.
*   **Microsoft Copilot**: The "Internal Assistant." Integrated into your IDE and Office 365. Use it to search internal docs and generate small code snippets.
*   **ChatGPT (OpenAI)**: The "Creative Spark." Excellent for broad brainstorming, role-playing user personas, and drafting non-technical content.
*   **Google Gemini**: The "Multimodal Researcher." Use it for analyzing images/screenshots and conducting deep web research.

> [!CAUTION]
> **Compliance Alert: ChatGPT & Gemini**
> **ChatGPT** and **Google Gemini** are **NOT** compliant with our internal security policies.
> *   **DO NOT** disclose any company sensitive information, proprietary source code, credentials, or customer PII to these two agents.
> *   Use them ONLY for generic logic queries, public information research, or non-confidential brainstorming.

## 1. Requirements, Design & Planning

The foundation of any project lies in clear requirements and a solid plan. AI acts as a sophisticated partner in this phase, helping to clarify ambiguity and generate comprehensive documentation.

**1.1 Brainstorming & Ideation**
Use LLMs to generate feature ideas, explore product directions, and uncover hidden needs.

> [!TIP]
> **Scenario-Based Tool Selection: Which Model Should You Choose?**
> *   **Google Gemini**: Best for **Product Documentation & Design**. Use it when you need deep research (e.g., market trends) and multimodal capabilities to visualize design specs.
> *   **Claude Code**: Best for **Coding Architecture & Technical Brainstorming**. Leverage its massive context window (200k+ tokens) to analyze your entire codebase and suggest architectural patterns.
> *   **ChatGPT**: Best for **General Brainstorming**. Use it for versatile, rapid conversational ideation on broad topics or "blue sky" thinking.
> *   **Microsoft Copilot**: Best for **Internal Knowledge**. Use this when you need answers rooted in your organization's internal documents, SharePoint, or Teams history.

**Quick Decision Checklist:**
*   Need to draft a PRD using the latest web info? → **Use Gemini**.
*   Need to brainstorm a microservices architecture? → **Use Claude Code**.
*   Need to role-play user personas for a new app? → **Use ChatGPT**.
*   Need to check if a feature replicates internal legacy code? → **Use Copilot**.

**Advanced Technique: "Deep Research" & Agentic Workflows**
Don't just ask for ideas; ask agents to validate them.
*   **Perspective Multiplication (Claude)**: Ask the AI to simulate 3 distinct personas (e.g., Skeptical CTO, Excited User, Competitor) to critique your idea.
*   **Deep Research (Gemini)**: Ask the model to "browse the web and find top 5 competitor implementations of this feature, then list pros/cons for each."

**Example: Deep Dive Brainstorming Prompt**
> "Act as a Product Manager. We need features for [Goal].
> 1. **Research**: Search for top 3 competitor features.
> 2. **Ideate**: Generate 10 innovative ideas based on research.
> 3. **Evaluate**: Use a 'Pre-mortem' analysis to predict why each might fail.
> 4. **Refine**: Select top 3 and output as user stories."

**1.2 Requirement Gathering & Refining**
Feed raw meeting notes, audio transcripts, or chat logs into an AI to summarize key points, extract action items, and identify gaps in requirements.

**Workflow: Meeting to Feature Spec**
1.  **Record & Transcribe**: Get the transcript from your **Microsoft Teams** meeting recording.
2.  **Summarize & Prioritize**: Send the transcript to **Microsoft Copilot** with the prompt: *"Summarize the key ideas and feature requirements. Then, categorize them by priority (High/Medium/Low)."*
3.  **Detail & Plan**: Use the prioritized list to ask **Copilot** or **Gemini**: *"Create a detailed feature plan based on these prioritized requirements, including user flow and constraints."*
4.  **Generate Doc**: Finally, ask the AI to formulate this into a formal Requirement Document (PRD) or project brief.

**Example Prompt:**
> "Act as a Business Analyst. Analyze the attached meeting transcript or notes.
> 1. **Summarize**: Provide a concise summary of the key business goals discussed.
> 2. **Extract Requirements**: List all functional and non-functional requirements mentioned.
> 3. **Identify Gaps**: Highlight any ambiguous statements or missing information that needs clarification.
> 4. **Action Items**: List specific next steps or tasks, including assignees if mentioned."

**1.3 User Stories & Acceptance Criteria**
AI models excel at converting high-level descriptions or business needs into structured user stories (e.g., Gherkin syntax 'Given-When-Then') and generating robust acceptance criteria.

> [!TIP]
> **Edge Case Generation**: Ask the AI to play "Devil's Advocate". After generating a happy path user story, prompt it: *"What are 5 edge cases or security vulnerabilities for this story that a developer might miss?"*

**Example Prompt:**
> "Act as a Product Manager. Draft acceptance criteria for a 'Forgot Password' feature, covering happy paths, edge cases (e.g., locked account), and security considerations."

**1.4 Design & Architecture: Key Use Cases**
*   **System Design Suggestions**: Describe your system's goals and constraints (e.g., "high write throughput, low latency"). AI can suggest architectural patterns (e.g., Event-Driven, Microservices) and weigh their pros and cons.
*   **Diagram Generation**: Generate code for diagrams using tools like Mermaid or PlantUML. You can describe a flow in text, and the AI will produce the diagram syntax.
*   **Technology Stack Recommendations**: Ask for comparisons of libraries or databases best suited for your specific use case.

**Example Prompt 1 (System Design):**
> "Act as a Senior Software Architect. Design a high-level architecture for a [Project Type, e.g., Real-time Chat App] handling [Scale, e.g., 10k concurrent users].
> 1. **Proposed Architecture**: Describe the components (e.g., Load Balancer, API Gateway, Microservices).
> 2. **Data Flow**: Explain how data flows through the system.
> 3. **Trade-offs**: Analyze the pros and cons of this approach vs. a monolithic structure."

**Example Prompt 2 (Tech Stack):**
> "Be a Tech Lead. Compare [Stack A: Next.js + Supabase] vs. [Stack B: Django + PostgreSQL] for a [Project Context, e.g., MVP dashboard for a startup]. 
> Evaluate based on: Development Speed, Scalability, and Ease of Hiring. Give a final recommendation."

**Example Prompt 3 (Diagrams):**
> "Create a Mermaid sequence diagram showing an OAuth2 login flow involving a User, Frontend, Backend API, and Auth Provider."


**1.5 Personal Recommendation**
> [!NOTE]
> **Why I Choose Google Gemini for Streamlining Work**
> I highly recommend using **Google Gemini** to streamline the entire **Requirements & Design** phase. Its ability to process multimodal inputs (like whiteboard photos) and export results directly to **Google Docs/PDF** allows you to seamlessly flow from "messy brainstorming" to structured design specifications without context switching.

## 2. Implementation (Coding)

This is the most direct application of AI, often referred to as "AI Pair Programming."

**2.1 Advanced Workflow: From PRD to Feature Spec with Claude Task Master**
For a highly structured approach to managing complex builds, I recommend using **[Claude Task Master](https://github.com/eyaltoledano/claude-task-master)** during the implementation setup.

**Why use it?**
It provides specialized tools like `initialize_project` and `complexity_report` that systematically break down architecture into actionable tasks.

**Setup (for Claude Code usage):**
```bash
claude mcp add taskmaster-ai -- npx -y task-master-ai
```

**Step-by-Step Workflow:**
1.  **Ingest PRD**: Feed your PRD.
2.  **Generate Feature List**: Use `parse_prd`.
3.  **Create Tasks**: Use `initialize_project` to create a `task.md` and track progress.

**Example Prompt with Task Master:**
> "I have installed the `taskmaster-ai` MCP. Please read the attached `PRD.md`.
> 1. Use `parse_prd` to extract all functional requirements.
> 2. Create a structured Feature List in JSON format.
> 3. Initialize the project tracking with `initialize_project`."

**2.2 Refining the Task List**

After the AI generates your initial `task.md`, it is crucial to pause and **polish the plan** before diving into code. While the Task Master is powerful, you are the architect.

**Why is this necessary?**
*   **Context Clarity**: The AI might miss subtle dependencies or business rules.
*   **Scope Creep**: Ensure the tasks are strictly keeping to the MVP requirements.
*   **Logical Flow**: Verify that the order of tasks makes sense (e.g., database schema before API endpoints).

**Action**: Review the `task.md` file. Add comments, reorder items, or clarify descriptions to ensure the "Coding Agent" has a perfect roadmap to follow.

**2.3 Autonomous Execution with Cloud Agent SDK**

For the actual "Deployment" of your coding phase—where the heavy lifting happens—we leverage the **Cloud Agent SDK**. This allows us to run a **Coding Agent** autonomously, using the state-of-the-art **Claude 3 Opus** model to handle complex, long-running coding tasks without constant human interruption.

**Why use the Cloud Agent SDK?**
*   **Uninterrupted Workflow**: Unlike a chat interface that might time out or require constant prompting, the SDK can run a loop until the task is done.
*   **Deep Reasoning**: connecting to **Claude 3 Opus** gives you the highest level of reasoning for complex architectural changes.
*   **Scalability**: You can script this agent to run overnight or in the background while you focus on high-level design.

**Example: The "Task Runner" Script**
You can create a simple python script to initialize the agent and have it work through your task list.

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

# Configure the agent to use the SOTA model (Opus) and allow necessary tools
options = ClaudeAgentOptions(
    model="claude-3-opus-20240229",
    allowed_tools=["Read", "Write", "Bash", "Find"], # Give it power to explore and edit
    cwd="/path/to/your/project"
)

async def run_coding_agent():
    # The prompt directs the agent to the task list we just polished
    instruction = """
    We are in the Implementation Phase.
    1. Read the 'task.md' file.
    2. Pick the next unchecked item.
    3. Implement it fully, running tests to verify.
    4. Mark it as done in 'task.md'.
    5. Repeat until all tasks are complete.
    """
    
    # query() creates an autonomous loop where the agent thinks, acts, and observes
    async for message in query(prompt=instruction, options=options):
        print(f"Agent: {message}")

if __name__ == "__main__":
    asyncio.run(run_coding_agent())
```

**2.4 Daily Development with Claude Code**

For smaller, daily updates where you don't need a full task planner, you can simply "talk" to your code using the **Claude Code** CLI. However, to truly supercharge your efficiency, you should leverage the official plugin ecosystem.

**One-Time Setup:**

To fully empower your Claude Code environment, you need a mix of official plugins (managed via `/plugin`) and specialized community skills (managed via `npx skills add`).

**1. Official Plugins (Core Workflow)**
Run these commands inside Claude Code:
```bash
/plugin install feature-dev    # Structured feature planning
/plugin install commit-commands # Git automation
/plugin install ralph-loop     # Iterative self-correction
/plugin install code-review    # Automated peer review
```

**2. Community Skills (Specialized Capabilities)**
Run these commands in your standard terminal to add powerful third-party skills:

| Category | Skill Name | Installation Command | Description |
| :--- | :--- | :--- | :--- |
| **Planning & Specific** | [**Superpowers Brainstorming**](https://skillsmp.com/skills/obra-superpowers-skills-brainstorming-skill-md) | `npx skills add obra/superpowers:brainstorming` | Deep design thinking and ideation partner. |
| | [**Skill Lookup**](https://skillsmp.com/skills/f-awesome-chatgpt-prompts-plugins-claude-prompts-chat-skills-skill-lookup-skill-md) | `npx skills add f/awesome-chatgpt-prompts:skill-lookup` | Find the right prompt or tool for the job. |
| | [**Prompt Lookup**](https://skillsmp.com/skills/f-awesome-chatgpt-prompts-plugins-claude-prompts-chat-skills-prompt-lookup-skill-md) | `npx skills add f/awesome-chatgpt-prompts:prompt-lookup` | Access a vast library of optimized prompts. |
| | [**TypeScript Architect**](https://skillsmp.com/skills/lobehub-lobehub-agents-skills-typescript-skill-md) | `npx skills add lobehub/lobehub-agents:typescript` | Expert TypeScript patterns and type-safety checks. |
| | [**Backend Patterns**](https://skillsmp.com/skills/affaan-m-everything-claude-code-skills-backend-patterns-skill-md) | `npx skills add affaan-m/everything-claude-code:backend-patterns` | Best practices for robust backend architecture. |
| | [**Coding Standards**](https://skillsmp.com/skills/affaan-m-everything-claude-code-docs-zh-tw-skills-coding-standards-skill-md) | `npx skills add affaan-m/everything-claude-code:coding-standards` | Enforces team coding conventions. |
| | [**Playwright Terminal**](https://skillsmp.com/skills/microsoft-playwright-packages-playwright-src-mcp-terminal-skill-md) | `npx skills add microsoft/playwright:terminal` | Specialized terminal control for E2E testing. |
| **Review & Quality** | [**Frontend Code Review**](https://skillsmp.com/skills/langgenius-dify-agents-skills-frontend-code-review-skill-md) | `npx skills add langgenius/dify:frontend-code-review` | Design-aware review for UI/UX code. |
| | [**Metabase Doc Review**](https://skillsmp.com/skills/metabase-metabase-claude-skills-docs-review-skill-md) | `npx skills add metabase/metabase:docs-review` | Specialized review for data documentation. |
| | [**Upstash Doc Lookup**](https://skillsmp.com/skills/upstash-context7-plugins-claude-context7-skills-documentation-lookup-skill-md) | `npx skills add upstash/context7:documentation-lookup` | Instant access to serverless data docs. |
| **Ops & Utilities** | [**Release Note Gen**](https://skillsmp.com/skills/microsoft-powertoys-github-skills-release-note-generation-skill-md) | `npx skills add microsoft/powertoys:release-note-generation` | Auto-generate changelogs from commits. |
| | [**GitHub Skill**](https://skillsmp.com/skills/openclaw-openclaw-skills-github-skill-md) | `npx skills add openclaw/openclaw-skills:github` | Advanced GitHub interactions and repository management. |
| | [**Nano PDF Reader**](https://skillsmp.com/skills/openclaw-openclaw-skills-nano-pdf-skill-md) | `npx skills add openclaw/openclaw-skills:nano-pdf` | Efficiently read and extract text from PDFs. |
| | [**Skill Creator**](https://skillsmp.com/skills/openclaw-openclaw-skills-skill-creator-skill-md) | `npx skills add openclaw/openclaw-skills:skill-creator` | Meta-tool to help you build your own skills. |

**3. Custom Skills (Vibe Coding)**
To create more custom tools like the ones above—a style we call **Vibe Coding**—use the **Skill Creator** skill. Simply tell Claude Code:
> *"Use the skill-creator skill to generate a new skill that [your specific task]"*

This allows you to rapidly build bespoke tools for your unique workflow, tailored exactly to your project's needs.

**Example:**
Check out the **[CodeBlend Commit Skill](.claude/skills/codeblend-commit/SKILL.md)** included in this project to see a real-world example of a custom skill for automating semantic git commits.


**The "Power-User" Daily Loop:**

Instead of generic chatting, combine specialized **plugins** with your new **skills** for a seamless flow:

**1. Deep Planning & Architecture**
*   **Action**: Before coding, use the **Superpowers Brainstorming** skill to refine your approach, then switch to the **Feature Developer** plugin to scaffold it.
*   **Workflow**:
    *   *Skill Prompt*: `"Brainstorm structure for the new dashboard state management."` (Triggers Superpowers)
    *   *Plugin Command*: `/feature-dev "Scaffold the dashboard based on the agreed Redux structure"`

**2. Intelligent Implementation**
*   **Action**: While coding, leverage specific tech-stack skills to ensure best practices.
*   **Workflow**:
    *   *Skill Prompt*: `"Use backend patterns to refactor this API route to use the repository pattern."`
    *   *Skill Prompt*: `"Act as TypeScript architect and fix these type errors in the component props."`

**3. Visual & UI Refinement**
*   **Action**: Use the **Frontend Design** plugin for aesthetics, then verify with the **Frontend Code Review** skill.
*   **Workflow**:
    *   *Plugin Trigger*: `"Use frontend-design to style this button with a glassmorphism effect"`
    *   *Skill Prompt*: `"Review my new Button component for accessibility and style consistency."`

**4. Iteration & Improvement**
*   **Action**: If you hit a complex bug, let **Ralph Loop** hammer away at it.
*   **Plugin Command**: `/ralph-loop:ralph-loop "Fix the race condition in the useAuth hook" --completion-promise "Tests pass"`

**5. Shipping with Confidence**
*   **Action**: Generate release notes automatically and maintain coding standards before pushing.
*   **Workflow**:
    *   *Skill Prompt*: `"Check file structure against team coding standards."`
    *   *Skill Prompt*: `"Draft changelog for the last 5 commits using release note generation."`
    *   *Plugin Command*: `/commit-push-pr`


**2.5 Integrated Testing & QA**

Testing is a critical part of the SDLC. Leverage your AI agents to handle both frontend and backend testing efficiently.

*   **Frontend Testing**: Use **Google Antigravity** (this agent) to conduct frontend testing. It can visually inspect UI, interact with the browser, and verify design aesthetics directly.
*   **Backend Testing**: Use **Claude Code** to generate and run unit tests.

**Workflow: Backend Unit Test Generation**

1.  **Plan**: Ask Claude to create a test plan first.
    > "Analyze `src/api/user.ts` and outline a unit testing strategy. detailed list of test cases including happy paths, edge cases (e.g., null inputs, network timeouts), and error handling scenarios."

2.  **Generate**: Careful prompting is key.
    > "Generate `pytest` unit tests for the `calculate_discount` function. Cover: a happy path with a valid discount, an edge case with 0% discount, and invalid inputs (negative values)."

3.  **Run & Refine**: Run the tests and ask Claude to fix any failures.
    > "Analyze the provided test failures from `pytest tests/test_calculator.py`. Suggest and implement changes to fix the assertion errors in `test_divide_by_zero`."

**2.6 Claude Code Key Use Cases**
*   **Code Generation**: Generate boilerplate code, standard algorithms, or entire functions from natural language descriptions.
*   **Code Explanation**: Paste complex legacy code to get a step-by-step explanation of what it does, lowering the barrier to entry for new contributors.
*   **Refactoring**: Ask for suggestions to make code more readable, efficient, or idiomatic (e.g., "De-duplicate logic").
*   **Documentation Generation**: Automatically generate docstrings, API documentation, or README files based on the code structure.

**Example Prompt 1 (Code Generation):**
> "Create a React functional component for a 'UserDashboard' that fetches data from `/api/users`. Include a loading state, error handling, and a responsive grid layout using Tailwind CSS."

**Example Prompt 2 (Explanation):**
> "Explain this complex SQL query step-by-step. Specifically, clarify what the nested sub-query in line 4 is doing and how it impacts performance."

**Example Prompt 3 (Refactoring):**
> "Refactor this legacy Java class to use modern streams and lambdas. Identify any potential thread-safety issues in the current implementation."

**Example Prompt 4 (Documentation):**
> "Generate a README.md file for this project. Include sections for Installation, Environment Variables (based on usage), and API Endpoints (inferred from `routes.ts`)."

## 3. Bug Fixing & Bug Triage

Efficiently verifying and fixing bugs significantly reduces downtime and maintenance costs. The most powerful modern approach is to move beyond pasting stack traces and instead teach Claude Code to "read" your runtime logs directly using custom **Skills**.

### 3.1 Advanced Strategy: Utilizing Your Log Analyzer Skill

To triage bugs effectively, we leverage the custom created **CodeBlend Log Analyzer Skill**. This skill allows Claude to ingest, parse, and reason about raw log files within your workspace.

**Skill Definition**:
You can find the detailed definition of this skill here:
**[Log Analyzer Skill](.claude/skills/log-analyzer/SKILL.md)**

**Capabilities**:
*   **Ingest**: Reads CodeBlend extension and server logs.
*   **Filter**: Focuses on "ERROR" and "WARN" levels, filtering out noise.
*   **Correlate**: Matches timestamps with source code execution paths.
*   **Root Cause Analysis**: Investigates source code to find the origin of errors.

**Usage**:
Since the skill is already configured in your `.claude/skills` directory, you can simply invoke it by saying:
> "Analyze the logs in `debug_error.log`"
or
> "Check logs for any errors related to authentication."

### 3.2 Workflow: The "Bug Triage" Loop

Use this step-by-step workflow to fix issues using your skill:

**1. Capture the Log**
Reproduce the bug and save the output to a file.
```bash
npm run start > debug_error.log 2>&1
```

**2. Analyze & Triage (The "Bug Charge")**
Use the skill to "charge" directly at the problem.
> "Use the **log-analyzer** skill to read `debug_error.log`. Find the root cause of the crash."

Claude will output a structured report identifying the error category, severity, and potential fix. Claude also needs to have background knowledge of the repo, so don't forget to use `/init` to generate the `CLAUDE.md` for your repo and important subfolders.

**3. One-Shot Fix**
Now that the context is clear, ask for the solution.
> "Fix the issue in `AuthService.ts` by adding a null check. Then restart the server to verify."

### 3.3 Key Use Cases Recap
*   **Automated Bug Classification**: Analyze bug reports and categorize them by severity or component.
*   **Root Cause Analysis**: Direct log reading via the [Log Analyzer Skill](.claude/skills/log-analyzer/SKILL.md).
*   **Patch Generation**: Request specific code to fix identified vulnerabilities or logic errors.

**Example Prompt (Standard):**
> "Here is a Python 'IndexError' stack trace. Explain why this might be happening in the context of this loop and suggest a safe guard fix."

## 4. Deployment & Maintenance

AI helps keep systems running smoothly, automates deployment pipelines, and even creates self-healing repositories. This phase is about leveraging **Claude Code** to maintain the health of your application in production.

### 4.1 Intelligent Deployment Pipelines with Claude Code

We can leverage **Claude Code** to not only write the app code but also the infrastructure code. A powerful use case is to have Claude Code generate and update the deployment pipeline configurations (YAML files) for your CI/CD systems, such as **MOBR Pipelines** or **GitHub Actions**.

**Why use AI here?**
*   **Context Awareness**: Claude can read your `package.json` or `requirements.txt` to ensure the build steps match your actual dependencies and test scripts.
*   **Syntax Precision**: It generates correct YAML syntax for complex pipeline definitions, reducing the "commit-fail-retry" loop of pipeline debugging.

**Example Prompt:**
> "Analyze my project structure (specifically the build scripts in `package.json`) and generate a `cloudbuild.yaml` file that:
> 1. Installs dependencies using `npm ci`.
> 2. Runs the test suite.
> 3. Builds a Docker image and pushes it to Artifact Registry.
> 4. Deploys to Cloud Run ONLY if the tests pass."

### 4.2 Automated Issue Triage & Self-Healing Repos

Maintenance is more than just fixing bugs—it's about responsiveness. By integrating **Claude Code** with **GitHub Hooks**, you can create a "Self-Healing" workflow.

**The Workflow:**
1.  **Monitor**: A GitHub hook detects a new Issue creation.
2.  **Triage**: The Github Actions triggers Claude Code to read the issue details.
3.  **Analyze & Fix**: Claude attempts to reproduce the issue, creates a new test case that fails, and then writes the code to fix it.
4.  **PR & Review**: It automatically submits a Pull Request with the fix and the test case, ready for human review.

**Example Prompt (for the Triage Agent):**
> "Act as a DevOps Triage Bot.
> 1. Read the details from GitHub Issue #45 ('API returns 500 on valid input').
> 2. Create a reproduction script `repro_issue_45.py`.
> 3. Once reproduced, implement a fix in `api_handler.py`.
> 4. Run tests to verify the fix.
> 5. Submit a PR titled 'fix: resolve API 500 error (Issue #45)'."

## 5. Conclusion: The Agentic Future

The efficient SDLC of the future is not about typing code faster; it's about orchestrating intelligence. As we have seen, the optimal workflow involves a **Multi-Agent Strategy**:

*   **Google Gemini** is your **Product & Design Partner**. Use it to **"Think Wide"**—analyzing markets, visualizing concepts, and drafting requirements documents.
*   **GitHub Copilot** is your **Daily Co-Pilot**. Use it to **"Move Fast"**—getting instant autocomplete, small refactors, and answering quick context-aware questions(especially company internal knowledge) directly in your IDE.
*   **Claude Code** is your **Engineering Engine**. Use it to **"Act Deep"**—navigating massive codebases, adhering to strict patterns, and managing deployment pipelines.

To truly scale, you must move beyond simple "Chat." Adopt **Agentic Workflows**—use **Task Master** to plan, **Ralph Loop** to iterate, and **Claude Code** to repair. The developers who thrive will be those who master the art of the *prompt*, transforming from simple coders into architects of AI labor.

