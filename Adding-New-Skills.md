ManBot's skill system is dynamic and filesystem-based. Adding a new skill is as simple as creating a folder and a markdown manual.

## Skill Structure

Every skill lives in the `/skills` directory:

```
skills/
├── [skill-name]/
│   └── SKILL.md      # The "Brain" of the skill
└── CONFIG.md         # Global priority and descriptions
```

## Creating the SKILL.md

The `SKILL.md` file acts as the system prompt for the agent when the skill is active. It should include:

1.  **Role & Purpose**: What does this skill do?
2.  **When to Use**: Clear triggers for the agent.
3.  **Strategy/Workflow**: Step-by-step instructions (Plan → Search → Analyze → Summarize).
4.  **Commands**: The actual shell or tool commands the agent should execute.
5.  **Guidelines**: Constraints and best practices (e.g., token efficiency).

## Registering the Skill

After creating your skill folder, add it to `skills/CONFIG.md` with a one-sentence description and its priority.

## Contributing to Official Skills

If you've built a useful skill, please consider contributing it to the [Official Skills Repository](https://github.com/ManBotHQ/manbot-skills)!
