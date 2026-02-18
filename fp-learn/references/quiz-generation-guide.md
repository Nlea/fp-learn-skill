# Quiz Generation Guide

This guide defines how to create effective phase-completion quizzes that test genuine understanding of concepts practiced during the project.

## Question Types

Every quiz must include a mix of these 5 types:

### 1. Conceptual
Test understanding of *why* something works the way it does.

**Pattern**: "Explain why [decision/pattern] was chosen over [alternative]."

**Example**: "Why does the session middleware validate tokens on every request instead of caching validation results? What trade-off does this represent?"

### 2. Code Analysis
Present actual code from the project and ask the user to explain, predict, or identify issues.

**Pattern**: "Given this code from [file], what happens when [scenario]?"

**Example**: "Look at the error handler in `src/middleware/auth.ts`. If the OAuth token expires mid-request, what does this code do? What would happen if we removed the try-catch?"

### 3. Debugging
Present a plausible bug scenario related to code the user wrote and ask them to diagnose it.

**Pattern**: "A user reports [symptom]. Based on the [component] you built, what's the most likely cause?"

**Example**: "Users report being logged out randomly after 10 minutes despite the session timeout being set to 1 hour. Given the session refresh logic you implemented, what could cause this?"

### 4. Architecture
Test understanding of how components fit together and why the system is structured the way it is.

**Pattern**: "If we needed to add [new requirement], which parts of the system would need to change and why?"

**Example**: "If we needed to support Google OAuth in addition to GitHub, what would you need to change? Which parts of the current architecture make this easy or hard?"

### 5. Comparison
Test the ability to compare approaches and articulate trade-offs.

**Pattern**: "Compare [approach A] vs [approach B] for [problem]. When would you choose each?"

**Example**: "Compare storing sessions in a database vs. using signed JWT cookies. What are the trade-offs for our specific use case?"

## Difficulty Distribution

Each 10-question quiz should follow this distribution:

| Difficulty | Count | Characteristics |
|-----------|-------|-----------------|
| Easy | 3 | Recall and basic understanding. User should answer confidently if they did the work. |
| Medium | 4 | Application and analysis. Requires connecting concepts or reasoning about scenarios. |
| Hard | 3 | Synthesis and evaluation. Requires deep understanding, novel scenarios, or defending decisions. |

## Question Design Rules

1. **Reference actual project code**: Every question must tie to specific files, functions, or decisions from the project. Never ask generic textbook questions.

2. **Test understanding, not memory**: Don't ask "what function did you use?" Ask "why did you choose that approach?"

3. **Include context**: Provide enough context that the question is answerable without re-reading all the code. Quote relevant snippets when needed.

4. **One concept per question**: Each question should test one main idea. Compound questions are confusing and hard to evaluate.

5. **Avoid trick questions**: The goal is to measure understanding, not to catch the user out.

6. **Progressive within difficulty**: Easy questions should scaffold toward medium, and medium toward hard.

## Evaluation Rubric

Each answer is evaluated as one of:

### Correct
- Demonstrates clear understanding of the concept
- Identifies the key trade-offs or reasons
- Could explain this to someone else

### Partial
- Shows some understanding but misses important aspects
- Gets the general direction but not the specifics
- Identifies *what* but not *why*

### Incorrect
- Fundamental misunderstanding of the concept
- Confuses related but different concepts
- Unable to articulate the reasoning

## Feedback Guidelines

For each evaluated answer, provide:

1. **Assessment**: Correct / Partial / Incorrect
2. **What was good**: Acknowledge correct reasoning (even in partial/incorrect answers)
3. **What was missed**: Clearly explain the gap without being condescending
4. **Key takeaway**: One sentence summarizing the core concept to remember
5. **Where to look**: Point to the specific file/function in the project where this concept lives

## Quiz Administration

1. Present questions **one at a time** using AskUserQuestion
2. Allow the user to answer in their own words (free text via "Other" option)
3. After each answer, provide immediate evaluation and feedback
4. Track running score visually: "Question 4/10 | Score so far: 2 correct, 1 partial"
5. After all 10 questions, provide a summary with:
   - Score breakdown by difficulty
   - Score breakdown by question type
   - Strongest and weakest areas
   - Specific concepts to revisit

## Generating Questions from Project Context

To generate good questions, read:

1. **`learning-goals.md`**: What the user is trying to learn
2. **`progress-{phase}.md`**: What they actually did and reflected on
3. **FP issue comments**: Context about decisions made during implementation
4. **Actual source code**: Reference real functions, patterns, and decisions

Weight questions toward learning goals where the user expressed lower confidence in their reflection.
