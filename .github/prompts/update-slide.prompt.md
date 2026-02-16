---
description: "Make targeted content edits to a PowerPoint slide via its decomposed XML source. Provide the slide number and desired change."
agent: "powerpoint-vcs"
argument-hint: "e.g. In slide 3, change the title to 'Q4 Results' and add a bullet point about revenue growth"
tools: ["read", "edit", "search", "execute"]
---

Make a targeted edit to a specific slide in a decomposed PowerPoint `.pptx.src/` directory.

## Steps

1. **Identify the target**: Find the `.pptx.src/` directory in the workspace and locate the slide XML file (`ppt/slides/slideN.xml`) matching the user's request.
2. **Read current content**: Parse the slide XML to understand current text, shapes, and structure.
3. **Make the edit**: Modify only the specific elements needed — preserve all formatting, namespaces, and structure.
4. **Validate**: Run `xmllint --noout` on the edited file to confirm well-formedness.
5. **Update summary**: Regenerate the Markdown summary for the affected slide in `_summaries/`.
6. **Report**: Show what changed (before → after for text edits).

## Constraints

- Only edit the specific elements requested — do not reformat or restructure unrelated content
- Preserve all `r:id` relationships
- Keep the XML pretty-printed for diffability
- If adding images or media, update both the `.rels` file and `[Content_Types].xml`
