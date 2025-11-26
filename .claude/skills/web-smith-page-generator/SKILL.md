---
name: web-smith-page-generator
description: Generate structured YAML page configurations for web-smith based on repository data sources (code, documentation, etc.). Use this skill when users need to create or update page YAML files that follow the web-smith format for deployment-ready webpages.
---

# Web Smith Page Generator

This skill helps generate structured YAML page configuration files that can be converted into deployment-ready webpages through the web-smith workflow.

## When to Use This Skill

Use this skill when:
- Creating new page YAML files from data sources (documentation, code, README files, etc.)
- Converting existing content into web-smith compatible YAML format
- Updating or restructuring existing page YAML configurations
- Ensuring YAML files conform to web-smith component library standards

## Core Workflow

### 1. Analyze Data Sources

First, examine the available data sources specified in the project configuration:
- Review `.aigne/web-smith/config.yaml` for `sourcesPath` and `defaultDatasources`
- Read source files (README.md, documentation, code comments, etc.)
- Extract key information: features, benefits, use cases, CTAs

### 2. Structure Content

Organize content into logical sections:
- **Hero section**: Primary value proposition and CTA
- **Feature sections**: Key capabilities and benefits
- **Content sections**: Detailed information, resources, tools
- **CTA sections**: Conversion-focused calls-to-action

### 3. Map to Components

Select appropriate components based on content structure. Common patterns:
- Hero sections → "Spilt Hero With Bg Color", "Vertical Hero Align left", "Central Hero"
- Feature grids → "Layout 3 Column Grid (Center)", "Layout 2 Column Grid (Center)"
- Content blocks → "Feature Left Image", "Feature Right Image"
- CTAs → "CTA" component

For complete component list and field specifications, see `references/components.md`.
For usage patterns and best practices, see `references/component-usage.md`.

### 4. Generate YAML Structure

Follow the schema defined in `references/yaml-schema.md`:

```yaml
meta:
  title: "Page title for SEO"
  description: "Page description for SEO"
  image: "mediakit://hero-image.jpg"
sections:
  - sectionName: "uniqueSectionId"
    sectionSummary: "Brief description of section purpose"
    componentName: "Component Name"
    # Component-specific properties
```

### 5. Best Practices

- **Section naming**: Use camelCase for `sectionName` (e.g., "membershipBenefits")
- **Section summaries**: Write clear, purpose-driven summaries for each section
- **Media references**: Use `mediakit://` protocol for images
- **Actions**: Always provide `text` and `link` for CTAs, use empty strings if unused
- **Lists**: Use YAML list format for repeating elements (cards, items, actions)
- **Icons**: Use Iconify tokens (e.g., "lucide:award", "lucide:video")

## Key Configuration Files

- **Project config**: `.aigne/web-smith/config.yaml` - Project settings and data sources
- **Output directory**: `.aigne/web-smith/pages/workspace/{locale}/` - Generated page files

## Output Location

Generated YAML files should be saved to:
- **English pages**: `.aigne/web-smith/pages/workspace/en/{page-name}.yaml`
- **Translated pages**: `.aigne/web-smith/pages/workspace/{locale}/{page-name}.yaml`

## References

For detailed information, load these references as needed:
- `references/components.md` - Complete list of available components with field specifications
- `references/yaml-schema.md` - Complete YAML schema specification
- `references/component-usage.md` - Component usage patterns and examples

## Example Usage

User: "Create a features page based on the README"
1. Read README.md and extract features
2. Load references/components.md to select appropriate components
3. Structure content into sections (hero, features grid, CTA)
4. Generate YAML following schema in references/yaml-schema.md
5. Save to `.aigne/web-smith/pages/workspace/en/features.yaml`
