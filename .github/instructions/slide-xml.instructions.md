---
description: "Use when editing Office Open XML slide content, presentation structure, or relationship files inside a .pptx.src directory. Covers OOXML namespaces, element structure, and common pitfalls."
applyTo: "**/*.pptx.src/**/*.xml, **/*.pptx.src/**/*.rels"
---

# Office Open XML Slide Editing Guidelines

## Namespaces

Always preserve these namespace declarations — PowerPoint will reject the file if they are missing or altered:

```xml
<!-- Slide XML (ppt/slides/slide*.xml) -->
xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main"
xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships"
xmlns:p="http://schemas.openxmlformats.org/presentationml/2006/main"

<!-- Relationships (*.xml.rels) -->
xmlns="http://schemas.openxmlformats.org/package/2006/relationships"

<!-- Content Types ([Content_Types].xml) -->
xmlns="http://schemas.openxmlformats.org/package/2006/content-types"
```

## Slide Structure

A slide's text lives inside shape trees. The hierarchy is:

```
p:sld
  p:cSld
    p:spTree              ← shape tree (all visual elements)
      p:sp                ← shape (text box, title, etc.)
        p:txBody          ← text body
          a:p             ← paragraph
            a:r           ← run (styled text segment)
              a:rPr       ← run properties (bold, font, size)
              a:t         ← actual text content
```

## Common Edit Patterns

### Changing text content
Edit the `<a:t>` element. Do NOT remove or alter the surrounding `<a:r>` or `<a:rPr>` elements — they carry formatting.

### Adding a bullet point
Duplicate an existing `<a:p>` block within the same `<p:txBody>`. Keep the `<a:pPr>` (paragraph properties) to preserve indentation level and bullet style.

### Adding an image
1. Place the image file in `ppt/media/`
2. Add a `<Relationship>` entry in `ppt/slides/_rels/slideN.xml.rels` with a unique `rId`
3. Reference that `rId` in the slide XML via `<a:blip r:embed="rIdX"/>`
4. Add the MIME type to `[Content_Types].xml` if it's a new extension

## Rules

- **Never remove namespace prefixes** from elements — `<p:sp>` is not the same as `<sp>`
- **Preserve `r:id` references** — every relationship ID must match between `.xml` and `.xml.rels`
- **Keep XML well-formed** — a missing closing tag breaks the entire presentation
- **Do not reorder `<p:spTree>` children** unless intentionally changing z-order
- **Sizes use EMUs** (English Metric Units): 1 inch = 914400 EMU, 1 pt = 12700 EMU
- **Slide dimensions** are in `ppt/presentation.xml` under `<p:sldSz>`
- After editing, verify well-formedness: `xmllint --noout file.xml`
