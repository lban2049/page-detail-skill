# Web Smith Page YAML Schema

This document defines the complete schema for web-smith page YAML files.

## File Structure

```yaml
meta:
  title: string (required)
  description: string (required)
  image: string (optional)
sections:
  - [section object] (array, required)
```

## Meta Object

The `meta` object contains SEO and page-level metadata:

```yaml
meta:
  title: "Page Title for SEO - Brand Name"
  description: "Page description for search engines and social sharing"
  image: "mediakit://hero-image.jpg"  # Optional, use mediakit:// protocol
```

### Meta Fields

- **title** (required): SEO-optimized page title, typically 50-60 characters
- **description** (required): SEO meta description, typically 150-160 characters
- **image** (optional): Hero or featured image for social sharing, use `mediakit://` protocol

## Section Object

Each section represents a component on the page:

```yaml
sections:
  - sectionName: string (required)
    sectionSummary: string (required)
    componentName: string (required)
    [component-specific properties]
    list: array (optional)
```

### Section Fields

- **sectionName** (required): Unique identifier in camelCase (e.g., "heroSection", "membershipBenefits")
- **sectionSummary** (required): Brief description of the section's purpose and content
- **componentName** (required): Name of the component (see references/components.md for available components)
- **Component-specific properties**: Varies by component (see Component Properties below)
- **list** (optional): Array of child components or items

## Component Properties

**Critical Requirement**: The combination of properties in a section must match exactly with the `fieldCombinations` defined for that component in `references/components.md`. This ensures the component can be properly rendered during deployment.

Each component has a specific set of required field combinations. You must include all fields from the component's `fieldCombinations` list to ensure proper rendering.

### Example: Split Hero With Bg Color

```yaml
componentName: "Spilt Hero With Bg Color"
splitHeroWithBgColorTitle: "Main Heading"
splitHeroWithBgColorSubTitle: "Subheading or Tagline"
splitHeroWithBgColorDescription: "Longer description text"
splitHeroWithBgColorActions:
  - text: "Primary CTA"
    link: "/target-page"
  - text: "Secondary CTA"
    link: "/another-page"
splitHeroWithBgColorImage: "mediakit://hero-image.jpg"
```

### Example: Layout 3 Column Grid (Center)

```yaml
componentName: "Layout 3 Column Grid (Center)"
threeColumnGridTitle: "Section Heading"
list:
  - sectionName: "item1"
    sectionSummary: "Description of this item"
    componentName: "Content Card With Icon"
    iconName: "lucide:award"
    cardTitle: "Card Title"
    cardDescription: "Card description text"
  - sectionName: "item2"
    # ... more items
```

### Example: Feature Left Image

```yaml
componentName: "Feature Left Image"
featureLeftImageTitle: "Feature Heading"
featureLeftImage: "mediakit://feature-image.jpg"
list:
  - sectionName: "benefit1"
    sectionSummary: "Description of this benefit"
    componentName: "Description Item"
    descriptionItemText: "Benefit description with **bold text** support"
featureLeftImageActions:
  - text: "Learn More"
    link: "/details"
  - text: ""
    link: ""
```

### Example: Feature Right Image

```yaml
componentName: "Feature Right Image"
featureRightImageTitle: "Feature Heading"
featureRightImage: "mediakit://feature-image.jpg"
list:
  - sectionName: "item1"
    sectionSummary: "Description"
    componentName: "Description Item"
    descriptionItemText: "Item description"
featureRightImageActions:
  - text: "Action Text"
    link: "/target"
  - text: ""
    link: ""
```

### Example: CTA Component

```yaml
componentName: "CTA"
ctaTitle: "Call to Action Heading"
ctaDescription: "Supporting text to encourage action"
ctaActions:
  - text: "Primary Button"
    link: "/signup"
  - text: ""
    link: ""
```

### Example: Content Card With Icon

```yaml
componentName: "Content Card With Icon"
iconName: "lucide:award"  # Iconify token
cardTitle: "Card Heading"
cardDescription: "Card description text"
```

### Example: Description Item

```yaml
componentName: "Description Item"
descriptionItemText: "Text content, supports **markdown bold** formatting"
```

## Common Patterns

### Actions Array

Most components with CTAs use an actions array with exactly 2 items. If only one action is needed, use empty strings for the second:

```yaml
componentActions:
  - text: "Primary Action"
    link: "/target-page"
  - text: ""
    link: ""
```

### Media References

All media assets use the `mediakit://` protocol:

```yaml
image: "mediakit://image-name.jpg"
```

### Icons

Icons use Iconify tokens with the format `{collection}:{icon-name}`:

```yaml
iconName: "lucide:award"
iconName: "lucide:video"
iconName: "lucide:users"
iconName: "lucide:package"
iconName: "lucide:shield-question"
```

Common Lucide icons:
- `lucide:award` - Certifications, achievements
- `lucide:video` - Video content, webinars
- `lucide:users` - Community, networking
- `lucide:package` - Resources, toolkits
- `lucide:shield-question` - Support, help
- `lucide:tag` - Discounts, pricing

### Lists and Nested Components

Use the `list` property for repeating elements:

```yaml
componentName: "Layout 3 Column Grid (Center)"
threeColumnGridTitle: "Section Title"
list:
  - sectionName: "uniqueId1"
    sectionSummary: "Description"
    componentName: "Content Card With Icon"
    # component properties
  - sectionName: "uniqueId2"
    # next item
```

## Naming Conventions

### Section Names
- Use camelCase: `heroSection`, `membershipBenefits`, `finalCta`
- Be descriptive and unique within the page
- Avoid generic names like `section1`, `section2`

### Component Property Names
- Property names must match the `fieldCombinations` defined for the component in `references/components.md`
- Each component has specific property names that must be used exactly as defined
- Examples for "Spilt Hero With Bg Color":
  - `splitHeroWithBgColorTitle`
  - `splitHeroWithBgColorSubTitle`
  - `splitHeroWithBgColorDescription`
  - `splitHeroWithBgColorActions`
  - `splitHeroWithBgColorImage`

### Section Summaries
- Write clear, purpose-driven descriptions
- Explain what the section achieves, not just what it contains
- Good: "Showcases the incredible value of membership in a fun, easy-to-scan grid"
- Avoid: "This is a grid of membership benefits"

## Markdown Support

Some text fields support basic markdown formatting:
- **Bold**: `**text**`
- Used in: `descriptionItemText`, potentially in descriptions

Example:
```yaml
descriptionItemText: "Master the **Six Dimensions of Wellness** to create holistic programs"
```

## Complete Example

```yaml
meta:
  title: "Features | Product Name"
  description: "Discover the powerful features that make Product Name the best choice"
  image: "mediakit://features-hero.jpg"
sections:
  - sectionName: "hero"
    sectionSummary: "Engaging hero section highlighting key value proposition"
    componentName: "Spilt Hero With Bg Color"
    splitHeroWithBgColorTitle: "Powerful Features"
    splitHeroWithBgColorSubTitle: "Everything You Need"
    splitHeroWithBgColorDescription: "Comprehensive tools designed for success"
    splitHeroWithBgColorActions:
      - text: "Get Started"
        link: "/signup"
      - text: "Watch Demo"
        link: "/demo"
    splitHeroWithBgColorImage: "mediakit://hero-features.jpg"

  - sectionName: "featureGrid"
    sectionSummary: "Grid showcasing core product features with icons"
    componentName: "Layout 3 Column Grid (Center)"
    threeColumnGridTitle: "Core Features"
    list:
      - sectionName: "feature1"
        sectionSummary: "First key feature"
        componentName: "Content Card With Icon"
        iconName: "lucide:award"
        cardTitle: "Feature One"
        cardDescription: "Description of feature one"
      - sectionName: "feature2"
        sectionSummary: "Second key feature"
        componentName: "Content Card With Icon"
        iconName: "lucide:video"
        cardTitle: "Feature Two"
        cardDescription: "Description of feature two"

  - sectionName: "cta"
    sectionSummary: "Final call-to-action encouraging signup"
    componentName: "CTA"
    ctaTitle: "Ready to Get Started?"
    ctaDescription: "Join thousands of satisfied users today"
    ctaActions:
      - text: "Sign Up Now"
        link: "/signup"
      - text: ""
        link: ""
```

## Validation Checklist

Before finalizing a YAML file, verify:

- [ ] `meta` object has `title` and `description`
- [ ] All sections have `sectionName`, `sectionSummary`, and `componentName`
- [ ] Section names are unique and use camelCase
- [ ] **Component properties match the `fieldCombinations` in `references/components.md`** (critical for deployment)
- [ ] All required fields for each component are included
- [ ] Media references use `mediakit://` protocol
- [ ] **All `mediakit://` file references point to existing files in the project** (verify file exists before using)
- [ ] Icon references use valid Iconify tokens
- [ ] Actions arrays have exactly 2 items (use empty strings if needed)
- [ ] Lists contain properly structured child components
- [ ] Text fields are properly quoted if they contain special characters
- [ ] YAML syntax is valid (indentation, colons, dashes)
