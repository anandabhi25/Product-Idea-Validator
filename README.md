# Product Idea Validator

An AI agent skill that pressure-tests a startup concept, product or feature before you spend serious time or money on it. It acts as a skeptical product strategist and helps you decide whether to proceed, pivot, test or stop.

## What it covers

- Customer discovery
- Competitors and differentiation tests
- Feature scoring
- Market sizing (TAM/SAM/SOM)
- Industry and regulatory context
- Business model, cost and unit economics
- Go-to-market and launch plan

## Structure

```text
product-idea-validator/
├── SKILL.md             The skill's instructions
├── agents/openai.yaml   Display name, icon and default prompt for OpenAI agents
└── assets/icon.svg      Icon
product-idea-validator.zip   The same folder, packaged for upload
```

## Use it

- **Upload:** use `product-idea-validator.zip` where your assistant accepts a skill package.
- **Claude Code:** copy the `product-idea-validator/` folder into `~/.claude/skills/`.

Then ask, for example: "Use product-idea-validator to stress-test this idea from discovery through launch."

After editing anything in the folder, rebuild the zip so the two stay the same.
