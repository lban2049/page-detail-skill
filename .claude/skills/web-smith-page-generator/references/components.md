# Available Components
This reference document lists all available components in the Web Smith system.

---

## Atomic Components

Atomic components are basic building blocks used within composite components.

### RichText

**Description:** A RichText component primarily displays the title and description, supporting customization of font color.

**Component ID:** `xoHu0J44322kDYc-`

### Action

**Description:** Action buttons component with alignment and customization support

**Component ID:** `a44r0SiGV9AFn2Fj`

### Media

**Description:** A universal media component

**Component ID:** `xoHu0JPjPs122kaaa-`

### Icon

**Description:** An Iconify-based icon component that accepts Iconify tokens. Supports `fontSize`, `iconName` and `color` properties. Wrapper by MUI Box.

**Component ID:** `YwuDiIbyyF5vfGpt`

### Terminal

**Description:** Simple terminal player component using @arcblock/terminal

**Component ID:** `AwkO9eKiUWeU7Z8u`

### ComparisonTable

**Component ID:** `-b71JoAi_lXSY8MP`

### FaqComponentV2

**Component ID:** `4MikfrDpecX9hUD6`

### Carousel

**Description:** A carousel component that displays a collection of items in a horizontally scrollable area

**Component ID:** `iMm13ixYkkUTG2o8`

### Discuss Kit Blog List

**Description:** A component to display blog posts from DiscussKit

**Component ID:** `bKJH63vdZlE8pQrX`

### ArcblockArchitect

**Component ID:** `xoHu0JPjPs1kDYc-`

---

## Composite Components

Composite components are pre-built sections that combine multiple atomic components.

---

### Hero Components

Hero sections are typically used at the top of pages to make a strong first impression.

#### Vertical Hero Align left

**ID:** `x7o5ns8ztc0r2vgn`

**Description:**
Structure (top → bottom) - Headline (1–2 lines, left-aligned) - Primary CTA (optional secondary) - Large product visual (screenshot/video) with soft corners/shadow - The image height should not exceed 740px

**Use When:**
- You want a fast “one message + one action (allowed two actions)” first screen (signup/try/download). - Credibility comes from showing the real UI, not long copy. - Content is light/medium—no complex segmentation or multi-card layout.

**Constraints:**
- Only used on the site homepage (path is /home) - The {{verticalHeroImage}} must be provided as a valid asset. - Copy length: - Title ≤ 80 characters - Description ≤ 160 characters

**Field Combinations:**
- `verticalHeroActions.0.link`
- `verticalHeroActions.0.text`
- `verticalHeroActions.1.link`
- `verticalHeroActions.1.text`
- `verticalHeroDescription`
- `verticalHeroImage`
- `verticalHeroTitle`

**Example YAML:**
```yaml
verticalHeroActions.0.link: value
verticalHeroActions.0.text: value
verticalHeroActions.1.link: value
# ... additional fields
```

#### Central Hero

**ID:** `zk6cb4ai8xymie49`

**Description:**
Structure (top → bottom) - Headline (1–2 lines, centered) - Primary CTA - Large product visual (screenshot) featuring a dashboard, enclosed in a soft-cornered/shadowed container.

**Use When:**
- You want to immediately introduce a **key, high-level concept** (like "Confidential AI"). - You want to give the user **two clear paths** right away: "Start" and "Learn More." - The **product's core value is best demonstrated** by showing its UI/dashboard in a clean, focused visual. - The content is **light and introductory**, focusing on the main promise ("Hardware-secured compute platform...").

**Constraints:**
- Only used on the site homepage (path is /home) - The visual **must be a high-fidelity representation** of the product UI to build credibility. - The **headline must be compelling and succinct** as it's the main hook. - The **headline must be restricted to 8 words or less**, ensuring simplicity and clarity. - The **two CTAs must clearly guide** the user to distinct next steps (action vs. information). - Copy length: - Title ≤ 80 characters - Description ≤ 160 characters

**Field Combinations:**
- `centralHeroActions.0.link`
- `centralHeroActions.0.text`
- `centralHeroActions.1.link`
- `centralHeroActions.1.text`
- `centralHeroDescription`
- `centralHeroImage`
- `centralHeroTitle`

**Example YAML:**
```yaml
centralHeroActions.0.link: value
centralHeroActions.0.text: value
centralHeroActions.1.link: value
# ... additional fields
```

#### Spilt Hero With Bg Color

**ID:** `hog0p598w0sgjwls`

**Description:**
Structure (L ↔ R) - Left column (content): - Headline (`{{splitHeroWithBgColorTitle}}`, 1 lines, highest visual weight) - Sub Title (`{{splitHeroWithBgColorSubTitle}}`, 1 line, secondary emphasis) - Description (`{{splitHeroWithBgColorDescription}}`, 1 short paragraphs, adds context/value) - Actions (`{{splitHeroWithBgColorActions.N.text}}` + `{{splitHeroWithBgColorActions.N.link}}`; one primary required, one secondary optional; arranged horizontally) - Right column (media): - Hero Image (`{{splitHeroWithBgColorImage}}`, product screenshot/context image; keep low-noise with comfortable whitespace)

**Use When:**
- Used in Hero Sections

**Constraints:**
s - Buttons: at least one primary (`splitHeroWithBgColorActions.0.*` recommended), total ≤ 2; verb-first, 2–4 words. - Copy length: - `splitHeroWithBgColorBigTitle` ≤ 80 characters - `splitHeroWithBgColorSubTitle` ≤ 80 characters - `splitHeroWithBgColorDescription` ≤ 160 characters

**Field Combinations:**
- `splitHeroWithBgColorActions.0.link`
- `splitHeroWithBgColorActions.0.text`
- `splitHeroWithBgColorActions.1.link`
- `splitHeroWithBgColorActions.1.text`
- `splitHeroWithBgColorDescription`
- `splitHeroWithBgColorImage`
- `splitHeroWithBgColorSubTitle`
- `splitHeroWithBgColorTitle`

**Example YAML:**
```yaml
splitHeroWithBgColorActions.0.link: value
splitHeroWithBgColorActions.0.text: value
splitHeroWithBgColorActions.1.link: value
# ... additional fields
```

#### Central Hero Without Image

**ID:** `a4zqy14zvpa1bzl7`

**Description:**
Structure (top → bottom) - Headline (1 lines, centered) - Subtitle (1 line, centered) - Description (1–2 lines, centered) - Primary CTA (with solid background) and Secondary CTA (with outline, optional) (stacked or side-by-side, centered) - Background with a gradient or solid color

**Use When:**
- You want a fast “one message + one or two actions” component. - The content is a core message, such as a product announcement, feature highlight, or call to sign up/download. - You need a simple, centered layout that works well across different screen sizes. - You want to draw attention to the action buttons immediately following the text.

**Constraints:**
- Text content for the Headline, Subtitle, and Description must be concise to maintain the component's clean and centered aesthetic. - Ensure the Primary and Secondary CTAs have sufficient contrast, and the Secondary CTA should visually be less prominent than the Primary CTA. Copy length: - `centralHeroWithoutImageTitle` ≤ 80 characters - `centralHeroWithoutImageSubTitle` ≤ 80 characters - `centralHeroWithoutImageDescription` ≤ 160 characters

**Field Combinations:**
- `centralHeroWithoutImageActions.0.link`
- `centralHeroWithoutImageActions.0.text`
- `centralHeroWithoutImageActions.1.link`
- `centralHeroWithoutImageActions.1.text`
- `centralHeroWithoutImageDescription`
- `centralHeroWithoutImageSubTitle`
- `centralHeroWithoutImageTitle`

**Example YAML:**
```yaml
centralHeroWithoutImageActions.0.link: value
centralHeroWithoutImageActions.0.text: value
centralHeroWithoutImageActions.1.link: value
# ... additional fields
```

#### ArcBlock Architect Hero

**ID:** `2rral3c9u5hg1r56`

**Description:**
Structure (top → bottom) - Background image with gradient overlay - Main title (`architectTitle`) and short description (`architectDescription`) - Stacked architecture groups (`architectList` and `architectItemDetail`)

**Use When:**
- The site’s structure explicitly defines an **ArcBlock Architect Hero** component. - Only use when both `architectTitle` and `architectList` are present and non-empty.

**Constraints:**
s - Component scope: strictly limited to **ArcBlock Architect Hero**; do not use for generic product grids or unrelated architectures.

**Field Combinations:**
- `architectDescription`
- `architectList`
- `architectTitle`

**Example YAML:**
```yaml
architectDescription: value
architectList: value
architectTitle: value
```

---

### Grid Layout Components

Grid layouts organize content in structured column-based layouts.

#### Layout 1 Column Grid (Center)

**ID:** `2d3dmx7f4b4obr8q`

**Description:**
Structure (top → bottom) - Section title (optional subtitle) - Single-column stack of cards (full-width in the section)

**Use When:**
- only be used in the terminal component. - Ideal for long copy, mixed media, or items that need richer per-item structure. - Recommended total items: **3–4** (supports 1–6; prefer ≤6 for readability).

**Constraints:**
- **Layout:** Single-column section only; cards stack vertically with consistent spacing. - **Complex content allowed:** A card may include richer blocks (media, rich text, code, CTAs, sublists, small inline components). Keep layout **vertical** inside the card; if you must split, use at most a **1×2 inline sub-layout**—avoid deeper or multi-row grids. - **Validation:** If any card uses a complex slot, the section still renders as **one column**; do not auto-upgrade to multi-column/grid.

**Field Combinations:**
- `list.*` - List items
- `oneColumnGridTitle.*` - List items

#### Layout 2 Column Grid (Center)

**ID:** `3l57j5saa9958a9u`

**Description:**
Structure (top → bottom) - Section title (optional subtitle) - Responsive 2-column grid of cards

**Use When:**
- You’re listing peer items of equal weight (features/templates/resources). - Scannability matters more than detailed copy. - Ideal total items: 2–6.

**Constraints:**
- Use only when total items are 2, 4 or 6 to prevent layout glitches.

**Field Combinations:**
- `list.*` - List items
- `twoColumnGridTitle.*` - List items

#### Layout 3 Column Grid (Center)

**ID:** `g2n6ko8p3uq2lecg`

**Description:**
Structure (top → bottom) - Section title (optional subtitle) - Responsive 3-column grid of cards

**Use When:**
- You’re listing peer items of equal weight (features/templates/resources). - Scannability matters more than detailed copy. - Ideal total items: 3–9.

**Constraints:**
- Use only when total items are 3, 6, or 9 to prevent layout glitches.

**Field Combinations:**
- `list.*` - List items
- `threeColumnGridTitle.*` - List items

#### Layout 4 Column Grid (Center)

**ID:** `ic6h93ch3kvjb78e`

**Description:**
Structure (top → bottom) - Section title (optional subtitle) - Responsive 4-column grid of cards

**Use When:**
- You’re listing peer items of equal weight (features/templates/resources). - Scannability matters more than detailed copy. - Ideal total items: 4–8.

**Constraints:**
- Use only when total items are 4 or 8 to prevent layout glitches.

**Field Combinations:**
- `fourColumnGridTitle.*` - List items
- `list.*` - List items

#### Bento Grids_5

**ID:** `563ybi34ndt9p74o`

**Description:**
Structure - Section title (optional subtitle). - Two-row bento grid: **top row 2 cells**, **bottom row 3 cells** (total **5 items**). - Each cell hosts a child section/card/media block; consistent radius and gaps; visuals use object-fit: cover.

**Use When:**
- You want a quick-scanning overview of five peer items (features, templates, resources, case cards). - Items are short and comparable; emphasis is on rhythm and parity, not long narrative. - When displaying five items of information, prioritize using the `Layout Bento Grid 2+3` component

**Constraints:**
- Must have **exactly 5 items** (2+3). - If images need to be displayed in the list, they must be located below the text.

**Field Combinations:**
- `fiveBentoGridsTitle.*` - List items
- `list.*` - List items

---

### Feature Components

Feature components highlight product features with text and visuals.

#### Feature Right Image

**ID:** `ub3j4sk56pptrl1n`

**Description:**
Structure - Left: title (1 line) → descriptionList). - Right: media area rendered from `featureRightImage` (rounded corners; object-fit: cover). A thin top rule or accent bar is optional.

**Use When:**
- You want copy-first messaging with a supporting visual on the right. - Works well for feature highlights, updates, or compact promo cards where text leads and image reinforces.

**Constraints:**
- When displaying application screenshots, you must use components that include `With ScreenShot` in their names. - When using multiple Feature Sections consecutively, the `Feature Right Image` and `Feature Left Image` components must be used alternately. - `featureRightImage` must be a valid image - Keep copy concise: title ≤ 80 chars; description ≤ 120–160 chars; avoid lists inside the card. - The 'descriptionList' is displayed in the list, and only the `Description Item` component can be used.

**Key Fields:**
- `featureRightImage`
- `featureRightImageActions.0.link`
- `featureRightImageActions.0.text`
- `featureRightImageActions.1.link`
- `featureRightImageActions.1.text`
- `featureRightImageTitle`
- `list.*` - Description items

#### Feature Left Image

**ID:** `o7e2pqrfjfeoemkp`

**Description:**
Structure - Right: title (1 line) → descriptionList. - Left: media area rendered from `featureLeftImage` (rounded corners; object-fit: cover). A thin top rule or accent bar is optional.

**Use When:**
- You want copy-first messaging with a supporting visual on the right. - Works well for feature highlights, updates, or compact promo cards where text leads and image reinforces.

**Constraints:**
- When displaying application screenshots, you must use components that include `With ScreenShot` in their names. - When using multiple Feature Sections consecutively, the `Feature Right Image` and `Feature Left Image` components must be used alternately. - `featureLeftImage` must be a valid image - Keep copy concise: title ≤ 80 chars; - The 'descriptionList' is displayed in the list, and only the `Description Item` component can be used.

**Key Fields:**
- `featureLeftImage`
- `featureLeftImageActions.0.link`
- `featureLeftImageActions.0.text`
- `featureLeftImageActions.1.link`
- `featureLeftImageActions.1.text`
- `featureLeftImageTitle`
- `list.*` - Description items

#### Feature Right With ScreenShot

**ID:** `lenvbk7w4t5bypyr`

**Description:**
Structure - Left: title (1 line) → descriptionList. - Right: media area rendered from `featureRightScreenShot` (rounded corners; object-fit: cover). A thin top rule or accent bar is optional.

**Use When:**
- You want copy-first messaging with a supporting visual on the right. - Prioritize using this component to display application screenshots; the component will show a beautified background for the screenshot

**Constraints:**
- When displaying application screenshots, you must use components that include `With ScreenShot` in their names. - When using multiple Feature Sections consecutively, the `Feature Right ScreenShot` and `Feature Left ScreenShot` components must be used alternately. - For application screenshots without backgrounds, must use components with 'With ScreenShot' in their name for display - `featureRightScreenShot` must be a valid image, more suitable for displaying application screenshots. - Keep copy concise: title ≤ 80 chars; - The 'descriptionList' is displayed in the list, and only the `Description Item` component can be used. - The value of `screenShotBackground` must be chosen from the list below, selecting a matching background color based on the description of the application screenshot - linear-gradient(120deg, rgba(96,89,171,1) 0%, rgba(130,125,190,1) 100%); - linear-gradient(120deg, rgba(95,116,118,1) 0%, rgba(131,158,153,1) 100%); - linear-gradient(120deg, rgba(165,165,165,1) 0%, rgba(198,192,192,1) 100%); - linear-gradient(120deg, rgba(168,166,194,1) 0%, rgba(203,202,219,1) 100%); - linear-gradient(120deg, rgba(89,98,74,1) 0%, rgba(114,121,106,1) 100%); - linear-gradient(120deg, rgba(196,102,135,1) 0%, rgba(239,134,171,1) 100%); - linear-gradient(120deg, rgba(153,73,74,1) 0%, rgba(160,116,117,1) 100%); - linear-gradient(120deg, rgba(209,171,174,1) 0%, rgba(235,206,207,1) 100%); - linear-gradient(120deg, rgba(77,123,126,1) 0%, rgba(107,139,143,1) 100%);

**Key Fields:**
- `featureRightScreenShot`
- `featureRightScreenShotActions.0.link`
- `featureRightScreenShotActions.0.text`
- `featureRightScreenShotActions.1.link`
- `featureRightScreenShotActions.1.text`
- `featureRightScreenShotTitle`
- `screenShotBackground`
- `list.*` - Description items

#### Feature Left With ScreenShot

**ID:** `btwto93p8zq491om`

**Description:**
Structure - Left: media area rendered from `featureLeftScreenShot`. A thin top rule or accent bar is optional. - Right: title (1 line) → descriptionList.

**Use When:**
- You want copy-first messaging with a supporting visual on the left. - Prioritize using this component to display application screenshots; the component will show a beautified background for the screenshot

**Constraints:**
- When displaying application screenshots, you must use components that include `With ScreenShot` in their names. - When using multiple Feature Sections consecutively, the `Feature Right ScreenShot` and `Feature Left ScreenShot` components must be used alternately. - For application screenshots without backgrounds, must use components with 'With ScreenShot' in their name for display - `featureLeftScreenShot` must be a valid image, more suitable for displaying application screenshots. - Keep copy concise: title ≤ 80 chars; - The 'descriptionList' is displayed in the list, and only the `Description Item` component can be used. - The value of `screenShotBackground` must be chosen from the list below, selecting a matching background color based on the description of the application screenshot - linear-gradient(120deg, rgba(96,89,171,1) 0%, rgba(130,125,190,1) 100%); - linear-gradient(120deg, rgba(95,116,118,1) 0%, rgba(131,158,153,1) 100%); - linear-gradient(120deg, rgba(165,165,165,1) 0%, rgba(198,192,192,1) 100%); - linear-gradient(120deg, rgba(168,166,194,1) 0%, rgba(203,202,219,1) 100%); - linear-gradient(120deg, rgba(89,98,74,1) 0%, rgba(114,121,106,1) 100%); - linear-gradient(120deg, rgba(196,102,135,1) 0%, rgba(239,134,171,1) 100%); - linear-gradient(120deg, rgba(153,73,74,1) 0%, rgba(160,116,117,1) 100%); - linear-gradient(120deg, rgba(209,171,174,1) 0%, rgba(235,206,207,1) 100%); - linear-gradient(120deg, rgba(77,123,126,1) 0%, rgba(107,139,143,1) 100%);

**Key Fields:**
- `featureLeftScreenShot`
- `featureLeftScreenShotActions.0.link`
- `featureLeftScreenShotActions.0.text`
- `featureLeftScreenShotActions.1.link`
- `featureLeftScreenShotActions.1.text`
- `featureLeftScreenShotTitle`
- `screenShotBackground`
- `list.*` - Description items

---

### Card Components

Card components display content in contained, visually distinct boxes.

#### Content Card With Icon

**ID:** `4m9qxn0c9lhmn3dd`

**Description:**
Structure (L→R / T→B) - Small linear icon → bold title (1 line) → short description (1–2 lines). Card supports rounded corners and a subtle shadow.

**Use When:**
- Highlighting a single benefit/capability inside a grid of peer cards (e.g., “Lightning Fast”).

**Constraints:**
s (Linear icons only) - `{{iconName}}` must be a **linear-style Iconify icon**, prioritize the use of `lucide` Icon Library - Only allow **linear-style families or naming patterns**: - Allowed suffix/patterns: `*-line`, `*-outline`, `*-stroke`, `*-linear`. - **Do not** use filled/solid icons (e.g., `*-fill`, `*-solid`, regular `mdi:*`, or `material-symbols:*` variants like `-rounded`/`-filled`). - Tokens must be lowercase `prefix:name` (e.g., `lucide:bolt`), with no spaces, extra colons, file extensions, or query strings. - **Do not** guess or synthesize tokens. If no valid linear icon is available, **omit the icon** and use the iconless variant (retain title/description). - Icons are not media: **do not** use image placeholders when an icon is missing. - Copy length: - Title ≤ 80 characters - Description ≤ 160 characters

**Field Combinations:**
- `cardDescription`
- `cardTitle`
- `iconName`

#### Content Card_Terminal Right

**ID:** `83fkar8noktdt74g`

**Description:**
Structure (left → right, then top → bottom within each column) - Left Column: Instruction/Action Block - Command/Action Header: Command to execute (e.g., "aigne web generate") - Command Description - Primary CTA (optional) - Right Column: Product Visual (Terminal Execution Playback) - Terminal Content/Log Playback - Playback Controls ---

**Use When:**
- You need to visually demonstrate a technical feature or complex workflow (e.g., API calls, code execution, console logs) by showing a perfect, recording of a terminal session. - The feature's value is best communicated through showing the process exactly as it appears in a terminal - The component serves as a highly engaging section on a feature landing page or documentation site to convince technical users. - The `terminalPlaybackData` field of this component requires JSON data in a specific format. Only use this component when terminal playback data is explicitly provided by the user. - The `terminalPlaybackData` field value must specify the JSON data file name ---

**Constraints:**
- The current component is only used when there is clearly available JSON data for the Terminal component in the data source. - The visual should clearly correlate with the text in the left column (e.g., the playback must show the execution of the "aigne doc translate" command). - When displaying multiple execution steps - you can display multiple `TerminalPlayer` components in the `Layout 1 Column Grid (Center)` component. - In the list, alternate with the `Terminal Player (Left)` component to achieve a more balanced visual presentation - You must pair the functional metadata (command, title) with the live execution replay for a complete context. - `title` should only contain the executed command - Copy length: - Description ≤ 160 characters

**Field Combinations:**
- `terminalPlaybackData`
- `terminalRight.actionLink`
- `terminalRight.actionTitle`
- `terminalRight.description`
- `terminalRight.title`

#### Content Card_Terminal Left

**ID:** `wg2x73xdk8wbi0xk`

**Description:**
Structure (left → right, then top → bottom within each column) - Left Column: Product Visual (Terminal Execution Playback) - Terminal Content/Log Playback - Playback Controls - Right Column: Instruction/Action Block - Command/Action Header: Command to execute (e.g., "aigne web generate") - Command Description - Primary CTA (optional) ---

**Use When:**
- You need to visually demonstrate a technical feature or complex workflow (e.g., API calls, code execution, console logs) by showing a perfect, recording of a terminal session. - The feature's value is best communicated through showing the process exactly as it appears in a terminal - The component serves as a highly engaging section on a feature landing page or documentation site to convince technical users. - The `terminalPlaybackData` field of this component requires JSON data in a specific format. Only use this component when terminal playback data is explicitly provided by the user. - The `terminalPlaybackData` field value must specify the JSON data file name, ---

**Constraints:**
- The current component is only used when there is clearly available JSON data for the Terminal component in the data source. - The visual should clearly correlate with the text in the right column (e.g., the playback must show the execution of the "aigne doc translate" command). - When displaying multiple execution steps - you can display multiple `TerminalPlayer` components in the `Layout 1 Column Grid (Center)` component. - In the list, alternate with the `Terminal Player (Right)` component to achieve a more balanced visual presentation - You must pair the functional metadata (command, title) with the live execution replay for a complete context. - `title` should only contain the executed command - Copy length: - Description ≤ 160 characters

**Field Combinations:**
- `terminalLeft.actionLink`
- `terminalLeft.actionTitle`
- `terminalLeft.description`
- `terminalLeft.title`
- `terminalPlaybackData`

#### Content Card With Image

**ID:** `0mrahtiirxhk3stk`

**Description:**
Structure (top → bottom) - Title (Single line, left-aligned, prominent font size) - Description (2 lines of body text) - Primary CTA (Text link with arrow, e.g., "Get Started") - Visual (Conceptual diagram/illustration, centrally placed, with soft corners/shadow)

**Use When:**
- You want to **focus the user's attention on a single, core feature or benefit** (e.g., "Lightning Fast"). - You need a **simple, sequential layout** that guides the user from the key message to a specific action, followed by a relevant visual. - The content is **light and punchy**, relying on the Title and the Visual to convey the main value proposition. - You are highlighting a specific **technical detail or workflow** that can be easily represented by a diagram.

**Constraints:**
- The **description copy should be concise** and directly support the main Title. - The **Visual must clearly and abstractly represent the feature** being described (e.g., the payment/cart flow for speed). - The **CTA must be clear and action-oriented** ("Get Started" or "Learn More"). - All cards must uniformly include a text action or uniformly exclude a text action. - The **visual should be vertically oriented** to avoid breaking the top-to-bottom flow. - Copy length: - Title ≤ 80 characters - Description ≤ 160 characters

**Field Combinations:**
- `contentCardActionLink`
- `contentCardActionTitle`
- `contentCardDescription`
- `contentCardRightImage`
- `contentCardTitle`

#### Metric Card

**ID:** `zs27yroulnj5hadr`

**Description:**
Structure (top → bottom) - Metric Value ({{metricCardData}}, Large, prominent text, always centered and emphasized as the main figure). - Title/Label ({{metricCardTitle}}, Smaller text, centered, providing concise context for the value). - Description/Subtext ({{metricCardDescription}}, Smallest text, centered, offering secondary information such as timeframe or comparison). - The entire content is wrapped in a softly bordered or shadowed rectangular card, maintaining equal padding and balanced alignment. ---

**Use When:**
- You need to highlight a **single, quantifiable KPI** (Key Performance Indicator) such as total users, revenue, uptime, or conversion rate. - The data should be **instantly legible and comparable** at a glance, especially in dashboard summaries or performance overviews. - The **numerical value** is the visual and semantic priority, while context remains secondary. - Typically used as part of a **multi-card grid (3–6 cards)** representing key system or business metrics. ---

**Constraints:**
- `{{metricCardData}}` must be a **quantitative value** — strictly numerical or containing numeric units (e.g., "298k", "$45.6M", "85%", "3.2x"). - **Do not** use pure text labels or project names here (e.g., “Primary UI”, “Jetstream2”). - If textual content is needed, use `impactCard` or `infoCard` instead. - `{{metricCardTitle}}` should be **short, factual, and context-specific** (1–2 words preferred), labeling what the metric measures. - `{{metricCardDescription}}` provides **supporting context**, like timeframe (“Last 30 Days”) or directional comparison (“Up 12% vs Q2”). - Maintain a clear **visual hierarchy**: - `metricCardData` > `metricCardTitle` > `metricCardDescription`. - Metric value font size must remain the largest element on the card. - Do not include rich text, icons, or images within this component; it is intended for **pure data visualization**.

**Field Combinations:**
- `metricCardData`
- `metricCardDescription`
- `metricCardTitle`

---

### Call-to-Action (CTA) Components

CTA components encourage users to take specific actions.

#### CTA With Bg

**ID:** `errm14g2dbwnfbpw`

**Description:**
Structure - Centered vertical stack inside a contained panel: title (1–2 lines) → short description (1–3 lines) → CTAs (primary + optional secondary). - Panel uses subtle background, rounded corners, and generous vertical padding.

**Use When:**
- You want a focused call-to-action at the end of a page. - Ideal for signup/try/demo prompts, upgrades, or newsletter joins where a single decision is the goal.

**Constraints:**
- Actions: **min 1, max 2** buttons; each requires `text` and `link`. Primary first; secondary optional. - Copy: title ≤ 80 chars; description ≤ 120–160 chars; avoid lists or extra elements.

**Field Combinations:**
- `ctaActions.0.link`
- `ctaActions.0.text`
- `ctaActions.1.link`
- `ctaActions.1.text`
- `ctaDescription`
- `ctaWithBgTitle`

#### CTA

**ID:** `7fu0m2oim8r6z8h5`

**Description:**
Structure - Centered vertical stack inside a contained panel: title (1–2 lines) → short description (1–3 lines) → CTAs (primary + optional secondary).

**Use When:**
- You want a focused call-to-action at the end of a page. - Ideal for signup/try/demo prompts, upgrades, or newsletter joins where a single decision is the goal.

**Constraints:**
- Actions: **min 1, max 2** buttons; each requires `text` and `link`. Primary first; secondary optional. - Copy: title ≤ 80 chars; description ≤ 120–160 chars; avoid lists or extra elements.

**Field Combinations:**
- `ctaActions.0.link`
- `ctaActions.0.text`
- `ctaActions.1.link`
- `ctaActions.1.text`
- `ctaDescription`
- `ctaTitle`

---

### Other Components

Additional specialized components for specific use cases.

#### Description Item

**ID:** `qzm2hja7n4ibuy4v`

**Description:**
## Icon Description Item Component Description --- Structure (left → right) - Description Text ---

**Use When:**
- To present a **single, brief feature, benefit, or item** within a list (e.g., feature breakdowns). - The component is used as a sub-item to populate a larger **descriptionList**. ---

**Constraints:**
- The `Description Item` component is used to display in a list, ensuring at least 2 descriptions. - **The description text ({{description}}) must not exceed 80 characters.** - **This component must only be used as a child item within a descriptionList container component.** - The description text should be a concise, single phrase or sentence.

**Field Combinations:**
- `descriptionItemText`

#### Changelog

**ID:** `9zo9dt3ki8yuidu1`

**Description:**
Structure (top → bottom) - Headline ({{changelogTitle}}, 1 line, centered or left-aligned implicitly by the structure). - Changelog Item Cards (A horizontal row of four cards, with more possible on overflow/scroll). - Each card contains a **Date** ({{changelogList.N.date}}) and a **Description** ({{changelogList.N.description}}). - Primary CTA/Action ({{changelogAction.text}}, 1 line, left-aligned, usually a button or link) ---

**Use When:**
- You need to present a **recent history of updates, features, or fixes** in a highly scannable, visually digestible format. - The updates are **distinct, brief, and equally important**, making a card-based layout more appropriate than a simple bulleted list. - You want users to have a **quick overview of "What's New"** without navigating to a separate documentation page. - The component acts as a **secondary information source** on a main dashboard or settings page, complementing primary content. ---

**Constraints:**
- Each card's content (**date and description**) should be **concise** to prevent text overflow and maintain the card's uniform height. Ideally, the description is limited to 1-3 lines. - The {{changelogTitle}} and {{changelogAction.text}} must be provided to give the list context and a clear next step. - Avoid using this layout for information that requires complex, multi-paragraph explanations or highly detailed release notes.

**Field Combinations:**
- `changelogAction.link`
- `changelogAction.text`
- `changelogList.0.date`
- `changelogList.0.description`
- `changelogList.1.date`
- `changelogList.1.description`
- `changelogList.2.date`
- `changelogList.2.description`
- `changelogList.3.date`
- `changelogList.3.description`
- `changelogTitle`

#### User Review

**ID:** `z0eoe7384zturc07`

**Description:**
Structure (top → bottom) - Review Content (Primary text, left-aligned, can span multiple lines, written naturally without quotation marks). - User/Source Block (A horizontal block containing user identification details). - Avatar/Profile Picture (small square or circular image, left-aligned). - User Name (text, usually bold, below the avatar). - User Description/Title (smaller text below the username, e.g., "Verified Buyer," "CEO of Company X"). ---

**Use When:**
- You need to display **social proof or testimonials** to build trust and credibility for a product, service, or feature. - The component is used in a **group (carousel or grid)** to showcase diverse user experiences. - You want to provide **clear attribution** (name, title, and picture) to make the review feel authentic. ---

**Constraints:**
- The `User Review` component should only be used when real user feedback is provided in the data source; **it must use genuine feedback**.

**Field Combinations:**
- `userReview.avatarImage`
- `userReview.content`
- `userReview.description`
- `userReview.userName`

#### Comparison Table

**ID:** `r9yn43z3hxb0cmhj`

**Description:** urpose: fill placeholders only for a side-by-side table. **Do NOT** change structure, keys, or IDs. SCOPE - Entities ≤4: e0–e3; Features ≤10: f0–f9. - Full matrix: every fM has values for every eN. - Required: {{comparisonTableTitle}}, {{featureTitle}}. IDs & ORDER (immutable) - Do not edit IDs; do ...

**Field Combinations:**
- 183 fields total (see YAML source for details)

#### FAQs

**ID:** `njwksivo9gf5ex2c`

**Description:**
FAQ — Summary (Concise) Structure (top → bottom) - Title: `{{faqTitle}}` (centered, 1 line) - List: accordion items `faqList.N` - Question: `{{faqList.N.question}}` (left-aligned with toggle icon) - Answer: `{{faqList.N.answer}}` (hidden by default, expands on click)

**Use When:**
- You need to answer common questions on the same page while saving space.

**Constraints:**
s - Title must be clear and direct (e.g., “FAQ”, “Help Center”). - Recommend **4–10** items; keep answers short. Link to docs for more detail. Item rules - **Required:** both `question` and `answer` must be present. - **Unique questions:** no duplicates across items. - **Not identical:** within an item, the answer must not repeat or trivially restate the question. - **Concise:** questions ≤ ~90 chars; answers 1–4 short sentences.

**Field Combinations:**
- `faqList.0.answer`
- `faqList.0.question`
- `faqList.1.answer`
- `faqList.1.question`
- `faqList.2.answer`
- `faqList.2.question`
- `faqList.3.answer`
- `faqList.3.question`
- `faqList.4.answer`
- `faqList.4.question`
- `faqTitle`

#### Carousel Section

**ID:** `xq4x3ag4hdpt5z4e`

**Field Combinations:**
- 31 fields total (see YAML source for details)

#### Blog List

**ID:** `n2pwv4sm1exp2rjh`

**Description:**
Structure (top → bottom) - Title (`{{blogTitle}}`) and optional subtitle (`{{blogDescription}}`). - CTA (`{{blogMoreButtonText}}`) - Dynamic list of blog cards fetched from `{{blogUrl}}`. -  Optional blog badge (`{{blogLabel}}`).

**Use When:**
- The site’s rules/design system explicitly define a “Blog List/Feed” component or section type. - Both `{{blogTitle}}` and `{{blogUrl}}` are present and non-empty. - The page needs a dynamic or regularly updated list of posts, displayed as cards or rows.

**Constraints:**
s - Component scope: use only for a Blog List/Feed component as defined by the site; do not apply to generic card lists or non-blog feeds. - Data source: `blogUrl` is required and must resolve to a valid feed or list endpoint; on failure, render a visible error state (no blank areas). - Copy length: - Title ≤ 40 characters - Description ≤ 140 characters per paragraph, max 2 paragraphs

**Field Combinations:**
- `blogDescription`
- `blogLabel`
- `blogMoreButtonText`
- `blogTitle`
- `blogUrl`

---

## Usage Notes

- Field combinations show the YAML property names needed for each component
- Properties like `*.0.text`, `*.1.text` indicate array items (0, 1, etc.)
- Image fields require valid asset URLs
- Character limits should be strictly followed to maintain design integrity
- Always consult constraints before using a component
