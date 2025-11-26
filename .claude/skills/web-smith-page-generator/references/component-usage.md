# Component Usage Guide

This guide provides practical examples and best practices for using web-smith components. For a complete list of available components and their field specifications, see `references/components.md`.

## Component Categories

### Hero Components
- **Vertical Hero Align left** - Homepage hero with left-aligned text
- **Central Hero** - Centered hero section
- **Spilt Hero With Bg Color** - Split layout with background color
- **Central Hero Without Image** - Text-only centered hero

### Grid Layouts
- **Layout 1 Column Grid (Center)** - Single column layout
- **Layout 2 Column Grid (Center)** - Two column grid
- **Layout 3 Column Grid (Center)** - Three column grid (most common for features)
- **Layout 4 Column Grid (Center)** - Four column grid
- **Bento Grids_5** - Asymmetric grid layout

### Feature Sections
- **Feature Left Image** - Content with image on left
- **Feature Right Image** - Content with image on right
- **Feature Left With ScreenShot** - Feature with screenshot on left
- **Feature Right With ScreenShot** - Feature with screenshot on right

### Card Components
- **Content Card With Icon** - Card with icon, title, and description
- **Content Card With Image** - Card with image and content
- **Content Card_Terminal Right** - Card with terminal on right
- **Content Card_Terminal Left** - Card with terminal on left
- **Metric Card** - Card for displaying metrics/statistics

### Call-to-Action
- **CTA** - Standard CTA section
- **CTA With Bg** - CTA with background styling

## Common Usage Patterns

### Homepage Structure

```yaml
sections:
  - sectionName: "hero"
    componentName: "Spilt Hero With Bg Color"
    # Hero content

  - sectionName: "features"
    componentName: "Layout 3 Column Grid (Center)"
    # Feature grid

  - sectionName: "detailedFeature1"
    componentName: "Feature Left Image"
    # Detailed feature with image

  - sectionName: "detailedFeature2"
    componentName: "Feature Right Image"
    # Alternate layout for visual interest

  - sectionName: "finalCta"
    componentName: "CTA"
    # Conversion CTA
```

### Feature Grid Pattern

Best for showcasing 3-6 key features or benefits:

```yaml
- sectionName: "featureGrid"
  sectionSummary: "Showcases key product features with icons"
  componentName: "Layout 3 Column Grid (Center)"
  threeColumnGridTitle: "Why Choose Us"
  list:
    - sectionName: "feature1"
      sectionSummary: "First key feature"
      componentName: "Content Card With Icon"
      iconName: "lucide:award"
      cardTitle: "Professional Certification"
      cardDescription: "Industry-recognized credentials that validate your expertise"

    - sectionName: "feature2"
      sectionSummary: "Second key feature"
      componentName: "Content Card With Icon"
      iconName: "lucide:video"
      cardTitle: "Expert Training"
      cardDescription: "Live and on-demand webinars from industry leaders"

    - sectionName: "feature3"
      sectionSummary: "Third key feature"
      componentName: "Content Card With Icon"
      iconName: "lucide:users"
      cardTitle: "Professional Network"
      cardDescription: "Connect with peers and grow your professional community"
```

### Alternating Feature Sections

Use alternating left/right layouts to create visual rhythm:

```yaml
- sectionName: "featureOne"
  sectionSummary: "First detailed feature explanation"
  componentName: "Feature Left Image"
  featureLeftImageTitle: "Comprehensive Resources"
  featureLeftImage: "mediakit://resources-library.jpg"
  list:
    - sectionName: "benefit1"
      componentName: "Description Item"
      descriptionItemText: "Access **100+ tools and templates** ready to use"
    - sectionName: "benefit2"
      componentName: "Description Item"
      descriptionItemText: "Evidence-based **frameworks and methodologies**"
  featureLeftImageActions:
    - text: "Browse Resources"
      link: "/resources"
    - text: ""
      link: ""

- sectionName: "featureTwo"
  sectionSummary: "Second detailed feature with alternate layout"
  componentName: "Feature Right Image"
  featureRightImageTitle: "Expert Community"
  featureRightImage: "mediakit://community-networking.jpg"
  list:
    - sectionName: "benefit1"
      componentName: "Description Item"
      descriptionItemText: "Connect with **5,000+ professionals** worldwide"
    - sectionName: "benefit2"
      componentName: "Description Item"
      descriptionItemText: "Monthly meetups and **networking events**"
  featureRightImageActions:
    - text: "Join Community"
      link: "/community"
    - text: ""
      link: ""
```

## Component Selection Guide

### When to Use Each Component

#### Spilt Hero With Bg Color
**Use when:**
- Opening a page with a strong value proposition
- Need both visual and textual impact
- Want to present primary and secondary CTAs
- Have a compelling hero image

**Properties:**
- `splitHeroWithBgColorTitle` - Main headline
- `splitHeroWithBgColorSubTitle` - Supporting tagline
- `splitHeroWithBgColorDescription` - Brief explanation
- `splitHeroWithBgColorActions` - Up to 2 CTAs
- `splitHeroWithBgColorImage` - Hero image

#### Layout 3 Column Grid (Center)
**Use when:**
- Showcasing 3-6 features/benefits
- Need a scannable overview
- Each item has roughly equal importance
- Visual consistency is important

**Best practices:**
- Limit to 3-6 items for optimal scanning
- Use consistent icon style (e.g., all from lucide)
- Keep descriptions concise (1-2 sentences)
- Maintain parallel structure in titles

#### Feature Left/Right Image
**Use when:**
- Explaining a feature in depth
- Have supporting visuals (screenshots, diagrams)
- Need to present multiple sub-points
- Want to alternate layouts for visual interest

**Best practices:**
- Alternate left/right for multiple sections
- Use 2-4 description items per section
- Include meaningful images that demonstrate the feature
- Always provide at least one CTA

#### Content Card With Icon
**Use when:**
- Creating feature grids
- Icons can meaningfully represent concepts
- Need consistent, scannable cards
- Content is brief and focused

**Icon selection:**
- Choose icons that are immediately recognizable
- Use consistent icon collection (lucide recommended)
- Ensure icon metaphorically matches content

#### CTA Component
**Use when:**
- Ending a page or section
- Driving a specific conversion action
- Summarizing value before asking for action
- Need prominent, focused call-to-action

**Best practices:**
- Use action-oriented language ("Start", "Join", "Get")
- Keep it simple - focus on one primary action
- Make the value proposition clear
- Place strategically (mid-page, end of page)

## Icon Selection

### Recommended Lucide Icons

**Certification & Achievement**
- `lucide:award` - Certifications, recognition, achievements
- `lucide:badge-check` - Verified, approved, quality
- `lucide:trophy` - Success, winning, excellence

**Learning & Education**
- `lucide:video` - Video content, webinars, tutorials
- `lucide:book-open` - Education, learning, knowledge
- `lucide:graduation-cap` - Academic, courses, training

**Community & People**
- `lucide:users` - Community, networking, collaboration
- `lucide:user-plus` - Join, membership, signup
- `lucide:heart-handshake` - Partnership, support, care

**Resources & Tools**
- `lucide:package` - Resources, toolkits, bundles
- `lucide:folder-open` - Library, collection, archive
- `lucide:file-text` - Documents, guides, templates

**Support & Security**
- `lucide:shield-question` - Help, support, questions
- `lucide:shield-check` - Security, protection, trust
- `lucide:life-buoy` - Support, assistance, rescue

**Business & Features**
- `lucide:tag` - Discounts, pricing, offers
- `lucide:zap` - Speed, power, energy
- `lucide:target` - Goals, focus, precision
- `lucide:trending-up` - Growth, improvement, success

**Communication**
- `lucide:message-circle` - Communication, chat, feedback
- `lucide:mail` - Email, contact, newsletter
- `lucide:phone` - Contact, call, support

## Content Writing Guidelines

### Section Names
- Use descriptive camelCase: `membershipBenefits`, not `section2`
- Be specific: `cwpCertification`, not `certification`
- Indicate purpose: `finalCta`, `heroSection`, `resourcesAndTools`

### Section Summaries
Write summaries that explain the section's purpose and impact:

**Good:**
```yaml
sectionSummary: "Showcases membership value in an easy-to-scan grid, making advantages feel tangible and encouraging visitors to join"
```

**Avoid:**
```yaml
sectionSummary: "Grid of membership benefits"
```

### Titles and Headlines
- **Hero titles**: 5-10 words, punchy, value-focused
- **Section titles**: 3-7 words, clear benefit or topic
- **Card titles**: 2-5 words, specific feature or benefit

### Descriptions
- **Hero descriptions**: 1-2 sentences, expand on value proposition
- **Card descriptions**: 1-2 sentences, specific benefit or feature
- **CTA descriptions**: 1 sentence, reinforce value before action

### Action Text
Use action verbs and be specific:
- "Become a Member" > "Sign Up"
- "Explore CWP Certification" > "Learn More"
- "Browse Resource Library" > "View Resources"
- "Join the Community" > "Get Started"

## Media Guidelines

### Image Selection
- **Hero images**: Show people in action, collaboration, success
- **Feature images**: Screenshots, product views, demonstrations
- **Background images**: Subtle, not distracting from content

### Image Naming
Use descriptive names with context:
- `wellness-alliance-hero-professionals.jpg`
- `cwp-certification-gold-standard.jpg`
- `service-provider-directory-network.jpg`

Avoid generic names:
- `hero.jpg`
- `image1.jpg`
- `photo.jpg`

### Media Protocol
Always use `mediakit://` protocol:
```yaml
image: "mediakit://descriptive-name.jpg"
```

## Accessibility Considerations

### Text Alternatives
- Card titles and descriptions serve as context for icons
- Images should be meaningful, not decorative
- Ensure action links have descriptive text

### Hierarchy
- Use proper heading levels (hero title → section title → card title)
- Maintain logical flow from top to bottom
- Group related content in sections

### Actions
- Provide clear, descriptive action text
- Avoid "Click here" or generic labels
- Make the outcome of clicking obvious

## Quality Checklist

Before finalizing a page configuration:

**Structure**
- [ ] Logical flow from hero → features → details → CTA
- [ ] Appropriate component selection for each section
- [ ] Alternating layouts for visual interest
- [ ] Balanced content distribution

**Content**
- [ ] Clear, benefit-focused headlines
- [ ] Consistent voice and tone
- [ ] Action-oriented CTAs
- [ ] Meaningful section summaries

**Technical**
- [ ] Valid YAML syntax
- [ ] Correct component property names
- [ ] Proper mediakit:// references
- [ ] Valid Iconify icon tokens
- [ ] Exactly 2 items in action arrays

**Visual**
- [ ] Appropriate icons for concepts
- [ ] Meaningful images selected
- [ ] Consistent icon collection
- [ ] Visual rhythm through alternating layouts

## Example: Complete Features Page

```yaml
meta:
  title: "Membership Benefits | The Wellness Alliance"
  description: "Discover exclusive tools, certification, and community resources available to Wellness Alliance members"
  image: "mediakit://membership-benefits-hero.jpg"

sections:
  - sectionName: "hero"
    sectionSummary: "Engaging hero that immediately communicates membership value and encourages signup"
    componentName: "Spilt Hero With Bg Color"
    splitHeroWithBgColorTitle: "Unlock Your Professional Potential"
    splitHeroWithBgColorSubTitle: "Wellness Alliance Membership"
    splitHeroWithBgColorDescription: "Access industry-leading resources, gold-standard certification, and a thriving professional community. Everything you need to excel in your wellness career."
    splitHeroWithBgColorActions:
      - text: "Become a Member"
        link: "/signup"
      - text: "Compare Plans"
        link: "/membership/plans"
    splitHeroWithBgColorImage: "mediakit://membership-benefits-hero.jpg"

  - sectionName: "coreBenefits"
    sectionSummary: "Scannable grid highlighting the top six membership benefits with recognizable icons"
    componentName: "Layout 3 Column Grid (Center)"
    threeColumnGridTitle: "What You Get as a Member"
    list:
      - sectionName: "frameworks"
        sectionSummary: "Access to evidence-based wellness frameworks"
        componentName: "Content Card With Icon"
        iconName: "lucide:award"
        cardTitle: "Evidence-Based Frameworks"
        cardDescription: "Exclusive access to proven methodologies including our 7 Benchmarks Framework and Six Dimensions of Wellness"

      - sectionName: "education"
        sectionSummary: "Continuous learning through webinars and courses"
        componentName: "Content Card With Icon"
        iconName: "lucide:video"
        cardTitle: "Expert-Led Education"
        cardDescription: "Live webinars, on-demand courses, and CEU opportunities from leading wellness professionals"

      - sectionName: "community"
        sectionSummary: "Professional networking and peer connections"
        componentName: "Content Card With Icon"
        iconName: "lucide:users"
        cardTitle: "Professional Network"
        cardDescription: "Connect with 5,000+ wellness professionals, share insights, and build lasting partnerships"

      - sectionName: "resources"
        sectionSummary: "Ready-to-use tools and templates"
        componentName: "Content Card With Icon"
        iconName: "lucide:package"
        cardTitle: "Comprehensive Toolkits"
        cardDescription: "Download ready-to-use resources including program templates, assessment tools, and implementation guides"

      - sectionName: "discounts"
        sectionSummary: "Exclusive member discounts on services"
        componentName: "Content Card With Icon"
        iconName: "lucide:tag"
        cardTitle: "Member Savings"
        cardDescription: "Enjoy special pricing on certifications, conferences, and partner services—your membership pays for itself"

      - sectionName: "support"
        sectionSummary: "Expert support for complex compliance issues"
        componentName: "Content Card With Icon"
        iconName: "lucide:shield-question"
        cardTitle: "Legal Helpdesk"
        cardDescription: "Get expert guidance on HIPAA, ADA, and wellness program compliance from our legal specialists"

  - sectionName: "certificationDetail"
    sectionSummary: "Detailed explanation of CWP certification benefit with visual credibility and clear CTA"
    componentName: "Feature Left Image"
    featureLeftImageTitle: "Advance Your Career with CWP Certification"
    featureLeftImage: "mediakit://cwp-certification-credentials.jpg"
    list:
      - sectionName: "credential"
        sectionSummary: "Industry recognition through certification"
        componentName: "Description Item"
        descriptionItemText: "Earn the **Certified Wellness Practitioner (CWP)** credential, the industry's gold standard for wellness professionals"

      - sectionName: "expertise"
        sectionSummary: "Comprehensive competency validation"
        componentName: "Description Item"
        descriptionItemText: "Validate your expertise across **27 core competencies** in health promotion, program design, and professional practice"

      - sectionName: "memberBenefit"
        sectionSummary: "Discounted certification for members"
        componentName: "Description Item"
        descriptionItemText: "Members receive **exclusive pricing** on CWP exam registration and prep courses—save hundreds on your certification journey"
    featureLeftImageActions:
      - text: "Explore CWP Certification"
        link: "/cwp-certification"
      - text: ""
        link: ""

  - sectionName: "resourcesDetail"
    sectionSummary: "Alternate layout showcasing the comprehensive resource library available to members"
    componentName: "Feature Right Image"
    featureRightImageTitle: "Your Complete Wellness Resource Library"
    featureRightImage: "mediakit://resource-library-preview.jpg"
    list:
      - sectionName: "toolkits"
        sectionSummary: "Ready-to-implement program toolkits"
        componentName: "Description Item"
        descriptionItemText: "Download **Well Balanced Toolkits** with everything you need to launch initiatives in stress management, nutrition, movement, and more"

      - sectionName: "templates"
        sectionSummary: "Professional templates and assessments"
        componentName: "Description Item"
        descriptionItemText: "Access **customizable templates** for needs assessments, program proposals, wellness policies, and evaluation reports"

      - sectionName: "research"
        sectionSummary: "Evidence-based research and data"
        componentName: "Description Item"
        descriptionItemText: "Stay current with **latest research summaries** and industry benchmarking data to support your program decisions"
    featureRightImageActions:
      - text: "Browse Resource Library"
        link: "/resources"
      - text: ""
        link: ""

  - sectionName: "membershipCta"
    sectionSummary: "Final conversion-focused CTA summarizing value and encouraging immediate action"
    componentName: "CTA"
    ctaTitle: "Ready to Transform Your Wellness Career?"
    ctaDescription: "Join thousands of wellness professionals who trust The Wellness Alliance for their professional development. Start accessing exclusive benefits today."
    ctaActions:
      - text: "Become a Member Now"
        link: "/signup"
      - text: ""
        link: ""
```

This example demonstrates:
- Clear progression from hero → features → details → CTA
- Alternating left/right layouts for visual interest
- Consistent icon usage from lucide collection
- Benefit-focused, action-oriented language
- Proper use of mediakit:// protocol
- Strategic CTA placement
- Complete section summaries for context
