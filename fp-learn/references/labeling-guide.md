# Task Labeling Guide: DIY vs DELEGATE

This guide defines how to classify FP tasks as learning opportunities (DIY) or delegatable work (DELEGATE). The classification is applied as a title prefix on each FP issue.

## Prefix Format

- **DIY**: `[DIY: <goal-keyword>] Original task title`
- **DELEGATE**: `[DELEGATE] Original task title`

The `<goal-keyword>` references a learning goal from `learning-goals.md` so the user can see which goal each task supports.

## Classification Rules

### Always DIY

These tasks should always be marked DIY because they contain the highest learning density:

| Category | Examples | Why |
|----------|----------|-----|
| Core business logic tied to a learning goal | Implementing auth flow, writing a parser, designing a state machine | Forces understanding of the domain problem |
| First use of a new API or library | First Drizzle query, first React hook, first WebSocket handler | Learning happens on the first encounter, not repetition |
| Architecture decisions | Choosing data model shape, designing middleware pipeline, structuring routes | These decisions require understanding trade-offs |
| Writing tests for concepts being learned | First test for a new pattern, testing error handling strategies | Tests force you to think about edge cases and contracts |
| Error handling strategy | Designing retry logic, choosing between fail-fast vs graceful degradation | Reveals understanding of failure modes |
| Algorithm or data structure implementation | Custom sort, tree traversal, caching strategy | Direct skill building |

### Always DELEGATE

These tasks should be delegated because they have low learning value:

| Category | Examples | Why |
|----------|----------|-----|
| Config scaffolding | tsconfig, eslint config, package.json setup | Boilerplate with no conceptual depth |
| Boilerplate the user has done before | CRUD endpoints after the first one, repetitive form components | No new learning after first instance |
| Dependency installation and setup | `npm install`, configuring build tools | Mechanical, no design decisions |
| Formatting and linting fixes | Running prettier, fixing lint errors | Automated, no learning value |
| File/folder structure creation | Creating directory trees, stub files | Mechanical scaffolding |
| Copy-paste adaptations | Adapting an existing component to a new but identical use case | Repetition without variation |

### Ask the User

These tasks fall in a gray area. Present the classification choice to the user:

| Category | When DIY | When DELEGATE |
|----------|----------|---------------|
| Second instance of a pattern | User wants to reinforce the pattern | User already feels confident |
| Writing tests | Testing is a learning goal | Testing is not a current focus |
| Refactoring | Understanding code structure is a goal | Just cleaning up for readability |
| Documentation | Writing docs deepens understanding | Standard API docs or README updates |
| Integration code | First integration with a service | Connecting similar services after the first |

## Application Process

1. **Read `learning-goals.md`** to understand what the user wants to learn
2. **For each task in the FP plan**, evaluate against the rules above
3. **Match to goals**: If a task directly exercises a learning goal, mark `[DIY: <goal>]`
4. **Check history**: If the user has already done a similar task (in this project or stated), lean toward DELEGATE
5. **When uncertain**: Ask the user with a brief explanation of the trade-off

## Updating Labels

Labels can change during the project:

- A DIY task can become DELEGATE if the user demonstrates mastery mid-project
- A DELEGATE task can become DIY if the user discovers they need to understand it
- Use `fp issue update --title "[new prefix] title" <ID>` to relabel

## Writing Issue Descriptions with Learning Goals

Learning goals are embedded directly in the issue **description**, not as separate comments. This makes each issue self-contained — when you pick up a task, everything you need is right there.

### DIY Issue Description Structure

Every DIY issue description follows this format:

| Section | Purpose | Source |
|---------|---------|--------|
| Title + 🎓 banner | Immediately signals this is a learning task | Task title + matched learning goals |
| Steps | Concrete implementation instructions | Task requirements |
| Learning Goals | What the user will learn by doing this | `learning-goals.md`, narrowed to this task |
| Key Insight | The core "why" — the conceptual insight worth understanding | Derived from architecture/design decisions |
| Files to Create/Modify | Scope of changes | Task requirements |
| Definition of Done | Observable outcomes that prove it works | Task acceptance criteria |

### Writing good Learning Goals

- Focus on **understanding**, not just **doing** — "Understand why X needs Y" not "Add Y to X"
- Connect to the broader system — "Learn output modes (static vs hybrid vs server)"
- Limit to 3-5 goals per task — more dilutes focus

### Writing good Key Insights

The Key Insight section is the most valuable part. It answers "why does this work this way?" with a concise explanation:

- Use a clear title that names the concept: "Why Hybrid?", "Why Server-Side?", "The Middleware Chain"
- Use short bullet points that build understanding step by step
- Show the contrast or trade-off that makes this interesting

### Writing good Definition of Done

- Must be **observable** — the user can verify it themselves
- Focus on outcomes, not process: "Can visit /admin without errors" not "Configured the route correctly"
- Include what "working" looks like visually or functionally
