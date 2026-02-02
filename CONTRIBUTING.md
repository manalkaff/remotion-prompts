# Contributing to Remotion Prompts

Thank you for your interest in contributing to the Remotion Prompts repository! This guide will help you submit high-quality prompts that benefit the community.

## What Makes a Good Prompt?

A good Remotion prompt should:

1. **Be proven**: You've tested it and it works
2. **Be clear**: Easy to understand and use
3. **Be reusable**: Others can adapt it to their needs
4. **Be documented**: Includes context and customization options
5. **Be impressive**: Showcases Remotion's capabilities

## Submission Process

### 1. Check for Duplicates

Before submitting, search existing prompts to ensure yours is unique or offers a meaningful variation.

### 2. Prepare Your Prompt

Create a folder in `prompts/` with a descriptive name (use kebab-case):

```
prompts/
└── your-prompt-name/
    ├── README.md
    ├── metadata.json (optional)
    └── preview.mp4 (optional)
```

### 3. Write README.md

Your `README.md` should include:

```markdown
# Your Prompt Name

Brief description of what the prompt does.

## Prompt

\`\`\`
[The actual prompt text, formatted clearly]
\`\`\`

## Setup

Prerequisites and setup instructions.

## Customization

How to adapt the prompt for different use cases.

## What it does

Explain the output and effects.

## Requirements

List dependencies and requirements.

## Author

Created by [@yourhandle](https://x.com/yourhandle)

[Original Tweet](https://x.com/yourhandle/status/123) (if applicable)
```

### 4. Create metadata.json (Optional)

The `metadata.json` file is optional but recommended for better organization and searchability:

```json
{
  "name": "Your Prompt Name",
  "author": "@yourhandle",
  "authorUrl": "https://x.com/yourhandle",
  "tweetUrl": "https://x.com/yourhandle/status/123",
  "category": "Image Animation|Text Effects|UI Demos|Tools & Workflows",
  "tags": ["tag1", "tag2", "tag3"],
  "description": "One-line description",
  "difficulty": "beginner|intermediate|advanced",
  "requirements": ["requirement1", "requirement2"]
}
```

If you skip the metadata.json, make sure your README.md includes all relevant information like author, category, tags, and requirements.

### 5. Add a Preview (Optional)

Include a `preview.mp4` or `preview.gif` showing your prompt in action. Keep file sizes reasonable (<10MB).

### 6. Update Documentation

1. Add your prompt to the main table in `README.md`
2. Add it to the relevant category file in `categories/`
3. If it fits a new category, create a new category file

### 7. Submit a Pull Request

1. Fork the repository
2. Create a branch: `git checkout -b add-your-prompt-name`
3. Commit your changes: `git commit -m "Add [Your Prompt Name]"`
4. Push to your fork: `git push origin add-your-prompt-name`
5. Open a Pull Request with:
   - Clear title: "Add [Your Prompt Name]"
   - Description of what the prompt does
   - Link to example output (if available)
   - Any special notes or context

## Quality Standards

### Prompt Quality

- **Tested**: You've successfully used the prompt
- **Complete**: Includes all necessary details
- **Reproducible**: Others can achieve similar results
- **Well-formatted**: Easy to copy and paste

### Documentation Quality

- **Clear writing**: No jargon without explanation
- **Proper grammar**: Proofread your submission
- **Complete examples**: Show actual usage
- **Helpful customization**: Explain what users can change

### Technical Requirements

- All file paths use forward slashes (`/`)
- JSON files are valid and properly formatted
- Markdown follows GitHub-flavored markdown
- No hardcoded personal information (paths, API keys, etc.)

## Categories

Choose the most appropriate category:

- **Image Animation**: Animating static images
- **Text Effects**: Typography and text animations
- **UI Demos**: Product and interface demonstrations
- **Tools & Workflows**: Meta-tools and automation

If your prompt spans multiple categories, choose the primary one and mention others in tags.

## Difficulty Levels

- **Beginner**: Simple prompts, minimal setup, few dependencies
- **Intermediate**: Moderate complexity, some customization required
- **Advanced**: Complex workflows, significant setup, or multiple integrations

## Attribution

- Always credit the original creator
- Include links to original tweets or sources
- If adapting someone else's prompt, note the changes

## Code of Conduct

- Be respectful and professional
- Give credit where it's due
- Focus on quality over quantity
- Help others improve their submissions
- No spam or self-promotion

## Questions?

Open an issue with the `question` label or reach out to [@mankaff_](https://x.com/mankaff_).

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to the Remotion Prompts community!
