# PWAF Cursor Rules & Agents

Personal collection of Cursor AI rules and agents for Partner Well Architected Framework (PWAF) and related documentation work.

## Structure

```
pwaf-cursor-rules/
├── agents/                    # AI agent configurations
│   └── pwaf-docs-agent.mdc   # PWAF documentation assistant
├── rules/                     # Cursor rules (.mdc files)
│   └── (future rules)
├── prompts/                   # Reusable prompts
│   └── (future prompts)
└── README.md
```

## Agents

### PWAF Documentation Agent (`agents/pwaf-docs-agent.mdc`)

Documentation assistant for the Partner Well Architected Framework. Helps with:
- Editing docs and adding hyperlinks
- Maintaining consistent writing patterns
- Managing git branches and PRs
- Running the Docusaurus dev server

**Trigger phrases:**
- "pwaf docs"
- "update telemetry docs"
- "add doc links"
- "partner docs help"

## Usage

### Option 1: Copy to workspace
Copy the `.mdc` files to your project's `.cursor/rules/` or `ai_tools/cursor/rules/` folder.

### Option 2: Reference globally
Add to your Cursor global rules at `~/.cursor/rules/`.

## Author

- **GitHub**: [kiran76git](https://github.com/kiran76git)
- **Email**: kiran.thotakura@databricks.com
