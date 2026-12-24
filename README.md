# Natural Writing Skill

A reusable agent skill for improving AI-generated and human-edited writing.

It helps produce text that is clear, specific, natural, accurate, and appropriate to its audience. The guidance is inspired by Wikipedia's **Signs of AI Writing** page and other writing, language, and academic-integrity resources.

## What it does

Use this skill whenever an AI is asked to write, rewrite, edit, summarize, explain, or improve text.

It encourages the model to:

- Avoid generic AI-sounding phrases and empty transitions.
- Remove inflated claims and unnecessary emphasis.
- Vary sentence structure without forcing artificial variety.
- Use direct, precise vocabulary.
- Keep formatting purposeful.
- Avoid unsupported claims and vague attributions.
- Preserve the writer's meaning, personality, and voice.
- Respect linguistic and cultural diversity.
- Check factual claims and citations when relevant.
- Treat AI-writing patterns as editing signals, not proof of authorship.

## Project structure

```text
natural-writing/
├── README.md
├── SKILL.md
├── references/
│   ├── curated-reading-list.md
│   └── wikipedia-ai-writing-guide.md
└── examples/
    ├── before-after.md
    └── writing-checklist.md
```

## Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/thedirtyastro/natural-writing.git
   ```

2. Copy the `natural-writing/` folder into the skills directory used by your AI agent.
3. Make sure the agent can read `SKILL.md`.
4. Configure the agent to load this skill for writing-related tasks.

Skill directory locations differ between tools. Follow the relevant agent's documentation for the correct location and activation method.

## How to use

Ask your AI assistant to write or edit something normally. When this skill is active, it should apply the standards in `SKILL.md` automatically.

Example:

> Rewrite this LinkedIn post so it is clear, specific, and conversational. Preserve my meaning and apply the Natural Writing Skill.

You do not need to paste the entire checklist into every prompt once the skill is configured.

## References

The `references/curated-reading-list.md` file contains links and short descriptions of resources used to inform the skill, including:

- Wikipedia: Signs of AI Writing
- ETBI Digital Library: Signs of AI Writing
- Westcliff University Writing Center: Avoiding AI-Like Writing
- UNESCO: AI and the Great Linguistic Flattening
- New York Magazine: The People Getting Falsely Accused of Using AI to Write
- University of Liverpool: Academic integrity guidance on generative AI

Read the linked sources for their full context. The skill's summaries are original descriptions, not copies of those articles.

## Important note

This is a writing-quality guide, not an AI detector or a method for concealing authorship. No single word, punctuation mark, or writing pattern proves that a text was written by AI. The goal is better communication, factual accuracy, and preservation of the author's voice.

## Updating the skill

Review the reference links periodically. If a source changes or a better resource becomes available, update the reading list and revise `SKILL.md` only when the new guidance improves clarity, accuracy, or usefulness.

## License and attribution

This project is an original set of editorial instructions informed by the public resources linked in `references/curated-reading-list.md`. The referenced articles remain the property of their respective authors and publishers. Check each source's license before reproducing its content.
