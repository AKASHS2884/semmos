# 12. Design System and Guides

This chapter covers Bastion's visual design sources and its one end-user guide. The design sources are the style guide (`style-guide.md`), the palette file (`gradients.css`) and the Thoriva Design System PDF. The guide is *Vibe Coding with Bastion*, an HTML page that teaches people to build, publish and host apps with the App Building Agent. For each document, the chapter explains what it says, how it relates to the others and to the client code, and how support should use it.

| File | Size | Front matter | Author and history |
|---|---|---|---|
| `docs/reference/design-system/style-guide.md` | 10,228 bytes, 142 lines | `status: proposed`, `precision: medium` (`docs/reference/design-system/style-guide.md:1-5`) | Added with the design system on 2026-09-22 (`cbe6217`, Matt Keating) |
| `docs/reference/design-system/gradients.css` | 1,576 bytes, 65 lines | none (CSS) | Same commit |
| `docs/reference/design-system/Thoriva-Design-System-v4.pdf` | 69,128,864 bytes, 43 pages | none (PDF) | Same commit |
| `docs/guides/vibe-coding-with-bastion.html` | 815 lines | `<meta name="agent_readable" content="true">`, `<meta name="precision" content="medium">`, no `status` (`docs/guides/vibe-coding-with-bastion.html:9-11`) | Ragesh Kizhakeyil. Added 2026-11-12 (`95cbc63`), extended five times on 2026-11-18 (`a63d37d` to `1cd1419`) |

`proposed` means "ready for review and approval" (`docs/reference/DOCUMENT_METADATA.md:40`). The style guide is on the all-staff required-reading list (`docs/README.md:23`). The guide is the only entry under "Guides" (`docs/README.md:37-39`).

## 12.1 How the design sources relate

The style guide says Bastion "follows Thoriva's Design System" (`docs/reference/design-system/style-guide.md:9`). Its colour tokens name the custom properties in `gradients.css` (`docs/reference/design-system/style-guide.md:38`). `gradients.css` in turn holds the "Palette tokens (from the Thoriva Design System)" (`docs/reference/design-system/gradients.css:1`). The Vibe Coding guide takes its palette from `gradients.css` (`docs/guides/vibe-coding-with-bastion.html:17`).

The client has its own copy of the design rules. `bastion-client/DESIGN.md` calls itself "the sole repo-wide authority for Bastion's adopted visual design and accessibility rules and values". It treats the Thoriva system as "reference material" (`bastion-client/DESIGN.md:280`). It keeps its own copy of the palette at `bastion-client/docs/product/design-system/gradients.css` (`bastion-client/DESIGN.md:286`). That copy differs from bastion-support's: it adds `--grey-45: #8E8B85`. The client's live tokens in `bastion-client/libs/ui/src/styles/globals.css` say "Colors follow DESIGN.md" (`bastion-client/libs/ui/src/styles/globals.css:242`), and several of their values differ from the style guide (section 12.3.3). When the two disagree about what ships, trust the client.

```mermaid
flowchart LR
    PDF["Thoriva-Design-System-v4.pdf: brand system, 43 pages"] --> CSS["gradients.css: palette tokens"]
    CSS --> SG["style-guide.md: semantic tokens and rules, proposed"]
    CSS --> VC["vibe-coding-with-bastion.html: page palette"]
    PDF -.->|"reference material"| DM["bastion-client DESIGN.md: claims sole authority"]
    DM --> GC["bastion-client globals.css: shipped tokens"]
    SG -.->|"drifted, see 12.3.3"| GC
    CSS -.->|"copy plus grey-45"| DM
```

## 12.2 The style guide, section by section

### 12.2.1 Character (introduction)

The product is "modern, clear, sharp, clean, visually quiet, and moderately dense". It uses a monochrome foundation, with neutrals for depth, structure and separation, and sharp lines and clean curves "to show accuracy". It focuses "on structure, not decoration". Highlights and accents stay purposeful and high-impact (`docs/reference/design-system/style-guide.md:9-16`). The PDF's wording is close: neutrals "carry the hierarchy … so highlights and accents stay purposeful and high-impact" (PDF p. 17), and infographics focus "on structure, not decoration" (PDF p. 35).

### 12.2.2 Agent rules

These rules are written for coding agents, and they apply equally to people (`docs/reference/design-system/style-guide.md:18-25`):

| Rule | What it means in review |
|---|---|
| Reuse existing components and semantic tokens before creating new ones | Reject a new button or colour where one already exists |
| Product code uses semantic tokens, never literal colours or reference palette values | `bg-primary`, not `#265CDE` or `--blue-600` |
| Add a token or variant only for a demonstrated requirement | Ask for the use case |
| Review every change in light and dark themes, including hover, pressed, focus, selected and disabled states | Screenshots of both themes and all states |
| Preserve keyboard focus, WCAG 2.2 AA contrast and reduced-motion behaviour | Accessibility is a merge criterion |
| Don't invent an unresolved design value. Surface the decision instead. | Open a question rather than guess |

### 12.2.3 Foundations

Light and dark themes are first-class, and neutral surfaces and text dominate both. Use native system sans-serif and monospace font stacks, and the existing Tailwind spacing scale; exceptions need a documented reason. Status and selection never rely on colour alone (`docs/reference/design-system/style-guide.md:27-32`).

### 12.2.4 Colour: core tokens

Values are `gradients.css` custom properties (`docs/reference/design-system/style-guide.md:36-61`).

| Token | Light | Dark | Role |
|---|---|---|---|
| `background` | `--protocol-white` | `--grey-100` | Main canvas |
| `foreground` | `--sentinel-black` | `--grey-30` | Default text and icons |
| `card` / `card-foreground` | `--protocol-white` / `--sentinel-black` | `--grey-90` / `--grey-30` | Bounded content surface |
| `popover` / `popover-foreground` | `--protocol-white` / `--sentinel-black` | `--grey-100` / `--grey-30` | Menus, popovers, tooltips |
| `primary` / `primary-foreground` | `--blue-600` / `--protocol-white` | `--blue-600` / `--protocol-white` | Filled primary controls |
| `secondary` / `secondary-foreground` | `--grey-10` / `--sentinel-black` | `--grey-70` / `--grey-30` | Secondary controls |
| `muted` / `muted-foreground` | `--grey-10` / `--grey-50` | `--grey-80` / `--grey-40` | Subdued surfaces, helper text |
| `accent` / `accent-foreground` | `--grey-10` / `--sentinel-black` | `--grey-70` / `--grey-30` | Neutral hover and active surface |
| `border` | `--grey-20` | `--grey-70` | Passive boundaries and dividers |
| `input` | `--grey-50` | `--grey-50` | Form-control boundary |
| `ring` | `--blue-400` | `--blue-300` | Keyboard focus indicator |
| `sidebar` / `sidebar-foreground` | `--protocol-white` / `--sentinel-black` | `--grey-80` / `--grey-30` | Navigation and Tools sidebars |
| `activity-bar` | `--protocol-white` | `--grey-90` | Perspective rail |

The `sidebar-*` variants reuse `primary`, `primary-foreground`, `accent`, `sidebar-foreground`, `border` and `ring`. Editor and tab-bar surfaces use `background`, menus and tooltips use `popover`, hover surfaces use `accent`, and splitters use `border` (`docs/reference/design-system/style-guide.md:63`).

### 12.2.5 Colour: interaction and status tokens

| Token | Light | Dark | Role |
|---|---|---|---|
| `primary-hover` | `--blue-700` | `--blue-700` | Hovered and pressed primary controls |
| `interactive-foreground` | `--blue-600` | `--blue-200` | Links and standalone interactive icons |
| `selected` | `--blue-500` at 12% | `--blue-400` at 18% | Persistent content or data selection |
| `field` | `--protocol-white` | `--grey-80` | Rectangular data-entry wells |
| `destructive` / `-foreground` | `--crimson-500` / `--protocol-white` | `#DF90AA` (off-palette) / `--grey-100` | Error and destructive emphasis |
| `destructive-subtle` / `-border` | 8% / 30% | 12% / 35% | Restrained destructive surface and boundary |
| `success` | `--emerald-600` | `--emerald-100` | Success emphasis, with `-subtle` 8%/12% and `-border` 30%/35% |
| `warning` | `--tangerine-800` | `--tangerine-400` | Warning emphasis, with `-subtle` 8%/12% and `-border` 30%/35% |

Source: `docs/reference/design-system/style-guide.md:67-84`. Dark `destructive` is off-palette because `--crimson-100` falls below 4.5:1 on several dark surfaces, while `#DF90AA` passes (`docs/reference/design-system/style-guide.md:84`).

The prose rules (`docs/reference/design-system/style-guide.md:86-88`):

- Prose links use weight 600 and gain a thin dotted underline on hover and keyboard focus.
- Bold prose uses neutral `foreground` at weight 700.
- Active tabs and current navigation use neutral treatments, not `selected`.
- Disabled states compose existing surface, `muted-foreground` and boundary tokens, and suppress hover and pressed feedback.
- Solid status fills are only for destructive actions. Success and warning use neutral text with status icons, subtle surfaces or borders.
- Focus rings use a 2px gap filled with the surrounding surface colour.
- `field` is for rectangular data-entry wells. `input` is their boundary and also outlines checkboxes, radios and switches.

### 12.2.6 Tokens under review

These assignments pass WCAG 2.2 AA but are candidates for change (`docs/reference/design-system/style-guide.md:90-100`):

| Item | Problem |
|---|---|
| Light `accent` and `secondary` | `--grey-10` on `--protocol-white` is 1.04:1, so hover and secondary fills are barely visible |
| Light `sidebar` and `activity-bar` | They match `background`, so only `border` separates them |
| Dark `destructive` | The only off-palette value |
| Dark `popover` | Matches `background`, so overlays rely on border and shadow |
| Dark `sidebar`, `muted`, `field` | All `--grey-80`, only 1.04:1 from `card` (`--grey-90`) |
| Dark `border` | Matches `secondary` and `accent` (`--grey-70`) |
| Thin margins | Dark `muted-foreground` on `accent`/`secondary` is 4.57:1, `interactive-foreground` 4.54:1, and `input` against `field`/`sidebar` 3.13:1 |

### 12.2.7 Typography

Pairs are `font size/line height` in pixels (`docs/reference/design-system/style-guide.md:102-118`).

| Token | Value | Weight | Role |
|---|---|---|---|
| `text-h1` | 30/36 | 600 | Page heading |
| `text-h2` | 24/32 | 600 | Major section heading |
| `text-h3` | 20/28 | 600 | Subsection heading |
| `text-h4` | 16/24 | 600 | Compact heading |
| `text-body-lg` | 16/24 | 400 | Longer reading |
| `text-body` | 14/20 | 400 | Standard UI text |
| `text-label` | 14/20 | 500 | Labels, emphasised controls |
| `text-supporting` | 12/16 | 400 or 500 | Metadata, compact secondary labels |
| `text-code` | 13/20 | 400 | Inline and interface code |

Weight 700 is reserved for exceptional emphasis.

### 12.2.8 Shape and spacing

Radii are 4px for compact controls and menu items, 6px for standard controls and popovers, and 8px for cards and dialogs. Control heights are 32, 36 and 40px. Group, section and major-section spacing is 8, 16 and 24px. Only avatars, status dots, badges, switch tracks and intentionally circular icon controls are fully rounded. Routine buttons, fields, tabs, cards and overlays are not pills (`docs/reference/design-system/style-guide.md:120-130`).

### 12.2.9 Elevation and motion

Cards and inline surfaces have no shadow. Menus, popovers, tooltips and floating controls use a border with `shadow-sm`. Dialogs use a backdrop, border and `shadow-md`. Dark-theme elevation relies on surface and border contrast. Timings are 100ms for hover and press, 150ms for menus, tooltips and popovers, and 200ms for dialogs, sheets and expansion, and routine transitions never exceed 250ms. Prefer opacity and small moves over bounce, parallax, large zoom or ambient animation. Honour `prefers-reduced-motion`, and give loading animation an accessible status (`docs/reference/design-system/style-guide.md:132-138`).

### 12.2.10 Accessibility

The target is WCAG 2.2 AA. Text needs at least 4.5:1 contrast (3:1 for large text), and meaningful non-text indicators need 3:1 against adjacent colours. Validate each foreground token on every surface it is used on, not only on `background` (`docs/reference/design-system/style-guide.md:140-142`).

## 12.3 `gradients.css` tokens

### 12.3.1 What the file is

Despite its name, `gradients.css` defines no gradients. It is a single `:root` block of 50 flat colour custom properties. The header comment says the tokens come from the Thoriva Design System and that "500 = primary" (`docs/reference/design-system/gradients.css:1-65`). That convention holds for the four colour ramps, where Pulse Blue 500 is `#2D6BFF` and matches the PDF's Pulse Blue (PDF p. 16). The neutrals run 10 to 100 instead.

### 12.3.2 Token table

| Group | Token | Hex | PDF name or note | Used in `style-guide.md` as |
|---|---|---|---|---|
| Base (`:4-6`) | `--protocol-white` | `#FFFBF4` | Protocol White, primary (p. 15) | light `background`, `card`, `popover`, `sidebar`, `field`; `primary-foreground` |
| Base | `--sentinel-black` | `#11120D` | Sentinel Black, primary (p. 15) | light `foreground` and most light `*-foreground` |
| Neutrals (`:8-20`) | `--white` | `#FFFFFF` | White (p. 17) | — |
| | `--grey-10` | `#F7F7F7` | Grey 10 | light `secondary`, `muted`, `accent` |
| | `--grey-20` | `#DDDDDD` | Grey 20 | light `border` |
| | `--grey-30` | `#D4D4D4` | Grey 30 | dark `foreground` |
| | `--grey-40` | `#ACACAC` | Grey 40 | dark `muted-foreground` |
| | `--grey-50` | `#717171` | Grey 50 | `input`, light `muted-foreground` |
| | `--grey-60` | `#525252` | Grey 60 | — |
| | `--grey-70` | `#404040` | Grey 70 | dark `secondary`, `accent`, `border` |
| | `--grey-80` | `#252527` | Grey 80 | dark `muted`, `sidebar`, `field` |
| | `--grey-90` | `#222222` | Grey 90 | dark `card`, `activity-bar` |
| | `--grey-100` | `#171717` | Grey 100 | dark `background`, `popover`, `destructive-foreground` |
| | `--black` | `#000000` | Black | — |
| Pulse Blue (`:22-31`) | `--blue-100` … `--blue-900` | `#94BAFF`, `#80ABFF`, `#578DFF`, `#427CFF`, `#2D6BFF`, `#265CDE`, `#1F4EBE`, `#113280`, `#061848` | Tints and shades (p. 19) | `primary` 600, `primary-hover` 700, `ring` 400/300, `interactive-foreground` 600/200, `selected` 500/400 |
| Federal Emerald (`:33-42`) | `--emerald-100` … `--emerald-900` | `#80B89A`, `#69AD8A`, `#52A17B`, `#37966B`, `#0A8A5C`, `#07774F`, `#056542`, `#035336`, `#02422A` | p. 18–19. Green is "reserved for verified, secure, approved states". | `success` 600 light, 100 dark |
| Crimson Protocol (`:44-53`) | `--crimson-100` … `--crimson-900` | `#BA768A`, `#AD5F78`, `#A04967`, `#923156`, `#831345`, `#710F3B`, `#600B31`, `#4F0727`, `#3F051E` | p. 18–19. Marks "high-importance information where attention and accountability matter". | `destructive` 500 light |
| Atomic Tangerine (`:55-64`) | `--tangerine-100` … `--tangerine-900` | `#F5AF8E`, `#F4A27C`, `#F39468`, `#F18755`, `#EF7B45`, `#ED6C31`, `#EB5F1E`, `#A9400F`, `#96380D` | p. 18–19 | `warning` 800 light, 400 dark |

Every value in `gradients.css` matches the hex codes printed on PDF pages 15–19, as far as the extracted text shows. The PDF also gives print values for Pulse Blue: PANTONE 2727 C, HEX `327FEF` and CMYK 75 45 0 0 (p. 16). `327FEF` isn't in `gradients.css`.

### 12.3.3 Where the shipped client differs

| Item | `style-guide.md` | `bastion-client/libs/ui/src/styles/globals.css` |
|---|---|---|
| Light `background` | `--protocol-white` `#FFFBF4` | `#FFFFFF` (`:245`) |
| Light `foreground` | `--sentinel-black` `#11120D` | `#1A1C1F` (`:246`) |
| Light `secondary`/`accent` | `--grey-10` `#F7F7F7` | `#EDEEEE` (`:253`, `:258`). This answers the "barely visible" concern in 12.2.6. |
| Dark `background` | `--grey-100` `#171717` | `#181818` (`:331`) |
| Dark `card` | `--grey-90` `#222222` | `#232323` (`:337`) |
| Dark `primary` / `primary-foreground` | `--blue-600` / `--protocol-white` | `#578DFF` / `#11120D` (`:341-342`) |
| Dark `ring` | `--blue-300` `#578DFF` | `#94BAFF` (`:352`) |
| Font stack | native system sans-serif | system stack starting `system-ui` (`:232-234`), which agrees |

The style guide is `proposed`, and the client changed after it. Treat the style guide as intent and `bastion-client/DESIGN.md` plus `globals.css` as what ships.

## 12.4 The Thoriva Design System PDF

### 12.4.1 How it was examined

The Read tool couldn't render pages, because `pdftoppm` isn't installed on the workstation. Page text was extracted read-only with `pdftotext -layout` instead. That gives 43 pages. Pages with no extractable text are probably full-bleed images or section dividers, but they couldn't be viewed. Logo artwork, icon shapes and imagery were therefore not inspected visually.

### 12.4.2 Structure

| Pages | Section | Key content (from page text) |
|---|---|---|
| 1 | Cover | "DESIGN SYSTEM" |
| 2 | (no text) | Probably a divider or image |
| 3–4 | Logo concept | A Rubik's Cube stands for fragmented data, layered systems and complex government operations. A structured grid with an upward-right arrow stands for AI-driven alignment. The logo "represents resolution and transformation", for federal and state agencies. |
| 5–8 | Logo variants | Primary horizontal (black), secondary horizontal (white), primary vertical (black), secondary vertical (white). Font: "Stylised Red Hat Display". |
| 9 | (no text) | Divider |
| 10–12 | Typeface | **Space Grotesk**: "modern, geometric, tech-forward", strong readability on dark UI, flat terminals and straight cuts. The hierarchy is Display 1, Heading 1–6, Paragraph 1–2 and CTA, with sample marketing copy ("BOOK A DEMO"). |
| 13 | System font | **Arial**, chosen as a neutral, highly readable substitute for Space Grotesk that comes with Microsoft Office and Windows |
| 14 | (no text) | Divider |
| 15 | Primary colours | Monochrome foundation: Sentinel Black `11120D` and Protocol White `FFFBF4`, for backgrounds, text and surfaces |
| 16 | Secondary colour | Pulse Blue `2D6BFF`, "a controlled accent to signal trust, clarity, and active intent". Used for stroke accents and button surfaces. Print values PANTONE 2727 C, HEX `327FEF`, CMYK 75 45 0 0. |
| 17 | Neutrals | White, Grey 10–100 and Black, with hex values matching `gradients.css` |
| 18 | Accents | Crimson Protocol `831345`, Federal Emerald `0A8A5C`, Atomic Tangerine `EF7B45`. Accents are "semantic, not decorative". Listed uses: thumbnails, blog images, illustrations, social media. |
| 19 | Tints and shades | Nine-step ramps for Pulse Blue, Federal Emerald, Crimson Protocol and Atomic Tangerine |
| 20 | (no text) | Divider |
| 21–23 | Iconography | A symbolic, geometric icon system on a 48×48px grid with a 1px stroke. The same angled cuts as the logo, breaks showing "parts coming together", and sharp edges for "a sense of accuracy". Construction rules cover straight lines, inclinations, circles and curves. Then an icon set. |
| 24 | (no text) | Divider |
| 25–29 | Imagery | Four styles: 01 Infrastructure (government buildings, data centres, grids, subtle blue accents), 02 People (professionals at work, calm and not posed, custom LUT filter), 03 Abstract concepts (3D layered geometries, controlled chaos resolving into structure), 04 ASCII renders (system-level, encoded look that suggests encryption and controlled disclosure) |
| 30–33 | Illustration | Simple illustrations and detailed infographics. Style: system feel, clear line art, precision, data-like forms. Applied to blog thumbnails and case studies. |
| 34–36 | Infographics | Blueprint and schematic inspired, "focuses on structure, not decoration". Examples: a microprocessor unit and a fighter jet. |
| 37 | (no text) | Divider |
| 38–39 | Layouts and grid | A base grid of 40 rows × 40 columns, adaptable to 9×16, 1×1 and 16×9 |
| 40–42 | Layout features and examples | A 45° angled cut inspired by the logo and a HUD interface. Named devices "Alt Text Marker™" and "IntelliMesh™" (how Thoriva triangulates data, policy and context). Example cards ("Designed for accountability", "Zero room for error"). |
| 43 | Close | "Thank You!" |

The PDF is a **brand and marketing** system. It covers logo, type, palette, icons, imagery, illustration and layout. It doesn't define product UI tokens, components or interaction states. Those come only from the style guide and the client's `DESIGN.md`. The 45° corner cut appears in the Vibe Coding guide's masthead (`docs/guides/vibe-coding-with-bastion.html:65-66`).

```mermaid
flowchart TD
    P["Thoriva Design System v4, 43 pages"] --> L["Logo: concept p3-4, variants p5-8"]
    P --> T["Type: Space Grotesk p10-12, Arial fallback p13"]
    P --> C["Colour: primary p15, Pulse Blue p16, neutrals p17, accents p18, ramps p19"]
    P --> I["Iconography: 48px grid, 1px stroke p21-23"]
    P --> M["Imagery: four styles p25-29"]
    P --> D["Illustration and infographics p30-36"]
    P --> G["Layout: 40 by 40 grid, 45 degree cut p38-42"]
    C --> CSS["gradients.css"]
    T -.->|"product UI uses system fonts instead"| SG["style-guide.md Foundations"]
```

## 12.5 The Vibe Coding guide

### 12.5.1 What it is and who it is for

*Vibe Coding with Bastion* is a stand-alone HTML user guide, eyebrow "Bastion · User guide", dated 12 November 2026, by Ragesh Kizhakeyil (`docs/guides/vibe-coding-with-bastion.html:131-138`). Its lead: "Describe an app in plain words and Bastion's App Building Agent writes, builds and versions it for you, in a browser or in Bastion Desktop. Then publish it inside Bastion or take the code out." (`docs/guides/vibe-coding-with-bastion.html:137`). Open it in a browser (`docs/README.md:39`). It loads Space Grotesk from Google Fonts (`docs/guides/vibe-coding-with-bastion.html:13-15`), follows the system light/dark preference, and honours reduced motion (`docs/guides/vibe-coding-with-bastion.html:35-54`). The footer is marked "©Thoriva.ai | All Rights Reserved | Confidential" (`docs/guides/vibe-coding-with-bastion.html:809`).

It has four audiences, and the Quick start sends each one to its own path (`docs/guides/vibe-coding-with-bastion.html:224-250`):

| Audience | Starts at |
|---|---|
| App builders in any browser | Quick start: "Build an app, in any browser", then *Vibe coding on the web* |
| Mac users with their own Claude or ChatGPT subscription | "Build with your own Claude or ChatGPT subscription, on a Mac", then *Vibe coding in Bastion Desktop* |
| App owners who publish and share | "Publish and share an app, as its owner", then *How Bastion stores an app's files* and *Hosting inside Bastion* |
| Administrators | *Admin setup* |

Its closing note says it was "checked against bastion-client `main`, bastion-engine `dev` and bastion-server `dev` as of 2026-11-12", and that model setup and attachments were rechecked on 2026-11-18 (`docs/guides/vibe-coding-with-bastion.html:802`). Spot checks for this chapter found the identifiers it names in the sibling repositories: `ADMIN_ONLY_PROJECT_ADD`, `PORTAL_ORIGIN`, `APP_STUDIO_RESOURCE_ENFORCEMENT`, `DesktopTurnModelEngine`, `DesktopTurnRegistry`, `AnswerDesktopTurn`, `BuildApp`, `waitForEmbedAuth`, `DESKTOP_SUBSCRIPTION` and the `app-bootstrap` skill. The skill count ("19 skills") wasn't verified.

### 12.5.2 Sections

The table of contents lists 13 sections (`docs/guides/vibe-coding-with-bastion.html:142-161`):

| # | Section (anchor) | Lines | What it teaches |
|---|---|---|---|
| 1 | At a glance (`#at-a-glance`) | 164–222 | An overview diagram. The web browser (any server model, Bastion pays) and Bastion Desktop (Mac only, your Claude or Codex) both drive the App Building Agent on the server, which writes code, runs `BuildApp` and commits into a private preview. From the preview you publish or download a zip. "Web or Desktop only changes which model does the thinking." |
| 2 | Quick start (`#quick-start`) | 224–251 | Three four-step paths (build in a browser, build with your own subscription on a Mac, publish as owner) |
| 3 | The App Building Agent (`#agent`) | 253–275 | Shown as **App Builder (default)**. It plans with `TodoWrite`, loads platform skills (always `app-bootstrap` before app code), edits files with `ReadFile`/`EditFile`/`MultiEdit`/`WriteFile`/`MoveFile`/`DeleteFile`, calls the MCP servers `database-maker`, `node-builder` and `reactor-help`, runs `BuildApp`, and commits once per run. It never publishes, can't run `node`/`npm`/`pnpm`, and runs with your permissions, asking approval for tools that change data or run code. |
| 4 | Vibe coding on the web (`#web`) | 277–308 | Prerequisites (create rights via `ADMIN_ONLY_PROJECT_ADD`, at least one text-generation model). Six build steps. Restrict to selected resources. The roles table (Owner, Edit, Read only). |
| 5 | Vibe coding in Bastion Desktop (`#desktop`) | 310–487 | One-time setup, building with a subscription, what runs where, when a desktop model shows up (seven checks), how the subscription is used, and the six-step round |
| 6 | Web vs desktop (`#web-vs-desktop`) | 489–511 | An 11-row comparison: platform, model, who pays, where things run, guardrails, attachments, parallelism, subscription inside apps, sign-in, updates, offline |
| 7 | How Bastion stores an app's files (`#app-files`) | 513–638 | The folder layout, what each action writes and the role it needs, Run app versus Compile and publish, and the lifecycle diagram |
| 8 | Hosting inside Bastion (`#hosting-inside`) | 641–670 | Five publish steps, visibility levels, and what a running app can do (app isolation, resource enforcement) |
| 9 | Hosting outside Bastion (`#hosting-outside`) | 672–704 | Getting the code out, what the app still needs from Bastion, and three options |
| 10 | Admin setup (`#admin-setup`) | 706–718 | Seven one-time server settings |
| 11 | Troubleshooting (`#troubleshooting`) | 720–751 | 21 messages or symptoms, each with cause and fix |
| 12 | Glossary (`#glossary`) | 753–783 | 21 terms |
| 13 | Limits and open questions (`#limits`) | 785–803 | Seven items, one flagged "Can break apps" |

### 12.5.3 Building on the web

The six steps (`docs/guides/vibe-coding-with-bastion.html:287-295`):

1. Open **Apps** and choose **Create app** (the **+**, or Alt+N).
2. Enter a name that starts with a letter and uses only letters, numbers and spaces. Optionally pick Resources, then **Create**, or **Upload** an app zip. Every new app is a React code app, and there is no template picker.
3. In the **Assistant** tab, check the model and the agent (**App Builder (default)**), then describe the app.
4. The agent writes code in `client/` and builds it with `BuildApp`. The **App** tab reloads the preview, and **Output** and **Problems** show the build log and errors.
5. Keep asking for changes, or edit in **Code**, **Files** or **Terminal**, then choose **Run app** (⌘/Ctrl+Shift+B).
6. Every change is committed. **Version History**, then **Restore this version**, rebuilds the preview without publishing.

New apps start with **Restrict to selected resources** on, so the model picker lists only the app's Resources, or shows "No models in this app" (`docs/guides/vibe-coding-with-bastion.html:296`). Owners can do everything, including publish, unpublish, settings, GitHub and the SMSS. Editors can use the Assistant, code, build, history and Resources. Read-only users can open the published app (`docs/guides/vibe-coding-with-bastion.html:298-307`).

### 12.5.4 Bastion Desktop: setup and the round

**Set up once** (`docs/guides/vibe-coding-with-bastion.html:314-320`):

1. Install and sign in to `claude` or `codex`. Bastion checks with `claude auth status` or `codex login status`.
2. On the web, go to the account menu, **About Bastion**, then **Download for Mac**, and install `Bastion.dmg`. It is a universal build for Apple silicon and Intel.
3. Sign in with your Bastion username and password. The app connects to bastion-dev by default. To change that, set `"server"` in `~/Library/Application Support/Bastion/config.json`.
4. Check that an admin has added a model whose **Access method** is **Desktop subscription** (OpenAI or Anthropic host).

**Building** (`docs/guides/vibe-coding-with-bastion.html:322-328`): open an editable app in **Apps**, pick the desktop model, and accept the consent dialog ("Use Claude Code" or Codex), which asks once per app per session.

A **round** is one model answer: the model replies with the changes it wants, and the server makes them. One message usually takes several rounds (`docs/guides/vibe-coding-with-bastion.html:374`, `:775`). Only text crosses between the Mac and the server (`docs/guides/vibe-coding-with-bastion.html:461`). The six steps (`docs/guides/vibe-coding-with-bastion.html:463-470`):

```mermaid
sequenceDiagram
    autonumber
    participant Agent as App Building Agent on server
    participant Turn as Desktop turn engine and run API
    participant Win as Bastion window Assistant
    participant Desk as Bastion Desktop app
    participant CLI as claude or codex CLI
    participant AI as Anthropic or OpenAI
    Agent->>Turn: needs next move
    Turn->>Turn: guardrails on input, build one text prompt, hold it up to 12 minutes
    loop every 300 ms
        Win->>Turn: check the run for a waiting round
    end
    Win->>Turn: fetch waiting prompt
    Win->>Desk: runCli with the prompt
    Desk->>CLI: start in empty temp folder, prompt on stdin
    CLI->>AI: model call billed to your plan
    AI-->>CLI: reply
    CLI-->>Desk: one JSON object with message and tool calls
    Desk-->>Win: answer, temp folder deleted
    Win->>Turn: AnswerDesktopTurn, once, by the run owner only
    Turn->>Turn: guardrails and inference log
    Turn->>Agent: tool calls
    Agent->>Agent: WriteFile, EditFile, BuildApp in the app folder
    Note over Agent: when a reply has no tool calls, commit once to Version History
```

How the subscription is used (`docs/guides/vibe-coding-with-bastion.html:362-371`):

- There is one `claude -p` or `codex exec` per round, with the admin's model id as `--model`, and up to 10 minutes per round.
- Claude Code runs with no tools, settings, hooks, plugins, MCP servers or saved session. Codex runs read-only, with your config ignored.
- `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, `OPENAI_API_KEY` and `CODEX_API_KEY` are removed from the CLI environment, so your plan pays and no API key is billed.
- There is one CLI slot shared by Cowork, apps and the Assistant. The Assistant retries every 3 s while the slot is busy.
- Token counts are estimates, at about 3 characters per token.

If the window closes during a round, the server keeps waiting. After 12 minutes the run fails with "Bastion Desktop stopped answering." (`docs/guides/vibe-coding-with-bastion.html:486`).

### 12.5.5 App files and the lifecycle

Each app is a folder on the server, and that folder is its own git repository (`docs/guides/vibe-coding-with-bastion.html:515-527`):

```
<SEMOSS home>/project/
  <App Name>__<app id>.smss            settings file
  <App Name>__<app id>/app_root/version/   git repository = Version History
    assets/client/    React source
    assets/preview/   latest build, editors only
    assets/portals/   published build
    assets/java/      app reactors, if any
<SEMOSS home>/user/Asset__<id>/app_root/version/assets/   each person's My Files
```

On bastion-dev the `project/` folder is a Docker volume, so it survives container rebuilds. In cluster mode, saves, builds and publishes are copied to shared storage (`docs/guides/vibe-coding-with-bastion.html:542-543`).

The guide's lifecycle diagram, headed "Only Publish changes what users see" (`docs/guides/vibe-coding-with-bastion.html:548-617`), shows the following:

```mermaid
flowchart LR
    SRC["Source: client/ and java/, edited in Files, Code or by the Assistant"]
    PRE["Preview: preview/, editors only, App tab"]
    PUB["Published copy: portals/, everyone with access"]
    VH["Version History: git in version/, one commit per save or Assistant run"]
    CLS["Compiled server code: classes/, used by preview and published app"]
    UNP["After Unpublish: portals/ removed, source and preview stay"]
    SRC -->|"Run app, editors"| PRE
    PRE -->|"Publish, owners"| PUB
    SRC -->|commit| VH
    VH -->|Restore| SRC
    SRC -->|Compile| CLS
    PUB -->|Unpublish| UNP
```

| | Run app | Compile | Compile and publish |
|---|---|---|---|
| Where | The Run app button or ⌘/Ctrl+Shift+B. The Assistant's `BuildApp` does the same. | Command palette only | App actions menu |
| Works on | `client/` | `java/` | `java/`, then `preview/` |
| Does | Sends `client/` to the build service (`pnpm install`, `pnpm run build`) and puts the result in `preview/` | Compiles `java/` into `classes/` | Compiles, copies `preview/` over `portals/`, and lists the app in Apps |
| Who | Editors | Anyone who can open the app | Owners |
| On failure | The last good preview stays | Errors go to `classes/compileerror.out` | "Nothing to publish — run the app first". A failed copy leaves the published app as it was. |

Source: `docs/guides/vibe-coding-with-bastion.html:619-632`. None of the three adds a version to Version History. Compile and publish **does not build** the web app, so run the app before you publish (`docs/guides/vibe-coding-with-bastion.html:547`). Publish copies the whole preview and swaps it in, so people never see a half-copied app (`docs/guides/vibe-coding-with-bastion.html:636`).

### 12.5.6 Publishing and hosting

**Inside Bastion** (`docs/guides/vibe-coding-with-bastion.html:644-650`):

1. Build at least once.
2. As the owner, choose **Compile and publish**. The app shows "Published — listed in Apps".
3. Set **Settings** → **Visibility** and grant access in **Access Control**.
4. **Share** gives a `#/s/<app id>` URL and an IFrame snippet.
5. **Unpublish** to take the app down.

Visibility can be Private (granted people only), Discoverable (everyone sees an overview and can request access) or Public (everyone with a Bastion account) (`docs/guides/vibe-coding-with-bastion.html:652-660`). A running app acts as its user. It can't start builds or automations or load other apps. With app isolation (`PORTAL_ORIGIN`, which is `apps.bastion-dev.thoriva.com` on bastion-dev) each app runs on that separate host with a token for one user and one app, valid for at most 12 hours. Resource enforcement needs `APP_STUDIO_RESOURCE_ENFORCEMENT=apps` and is off by default (`docs/guides/vibe-coding-with-bastion.html:663-669`).

**Outside Bastion** (`docs/guides/vibe-coding-with-bastion.html:674-703`): **Download** (owner only) gives `<name>__<id>_app.zip` without Version History. GitHub sync is one-way, from GitHub into Bastion. `client/` is a plain Vite and React app. The app still depends on `@semoss/sdk` and `/api/config` for sign-in, `runPixel` for data, `askModel` for models, and the `semoss-env` tag added at publish. There are three options: keep it in Bastion (the only option that keeps guardrails, audit, access control and isolation), self-host with a `/Monolith` proxy that holds an access key server-side (every visitor then acts as that one user), or go fully standalone. Bastion sends no CORS headers and refuses framing by other sites.

### 12.5.7 Admin setup

The seven settings (`docs/guides/vibe-coding-with-bastion.html:709-717`):

1. `ADMIN_ONLY_PROJECT_ADD` decides who can create apps.
2. Give builders a text-generation model, which must also be in the app's Resources if the app is restricted.
3. Add a desktop-subscription model if wanted, and set its model id. Without one, runs fail with "This model has no model id set."
4. Serve over HTTPS, which the Desktop bridge requires.
5. Turn on app isolation (`PORTAL_ORIGIN`).
6. Decide on `APP_STUDIO_RESOURCE_ENFORCEMENT`.
7. Point Bastion Desktop at your server (`config.json` `"server"`, `claudePath`, `codexPath`).

On bastion-dev, `PORTAL_ORIGIN=https://apps.bastion-dev.thoriva.com` is in the instance's `Dockerfile` since 2026-11-12 (`docs/reference/DEPLOYING_BASTION_DEV.md:31`).

### 12.5.8 Troubleshooting and limits

The 21 troubleshooting rows (`docs/guides/vibe-coding-with-bastion.html:727-747`) run from desktop-model messages, through building and publishing, to running apps. These are the ones support sees most:

| Message | Fix |
|---|---|
| "This model runs only in the Bastion desktop app with Claude Code signed in." | Open Bastion Desktop, sign in to the CLI, reload |
| "No models in this app" | Add a model in the Resources tab |
| "Restart Bastion to use this after opening an app." | Quit and reopen Desktop. Admins can turn on app isolation. |
| "Build completed but the preview was not updated: it produced absolute asset urls." | Set `base: "./"` in `client/vite.config.ts`, then Run app |
| "Nothing to publish — run the app first" | Run app, then publish |
| "This app's session has ended. Reopen it in Bastion." | Reopen. Builders must await `waitForEmbedAuth()` before `initialize()`. |

The limits table (`docs/guides/vibe-coding-with-bastion.html:787-801`) flags one item as **Can break apps**: the React template never calls `waitForEmbedAuth`. The build skill was updated on 2026-11-12 to tell the agent to add it, so check new apps on bastion-dev. The other limits:

- Bastion Desktop is signed with a personal Apple Developer ID.
- It has no settings screen and defaults to bastion-dev.
- It is macOS only, with no auto-update.
- App tokens and desktop turns live in server memory, so a restart ends sessions.
- There is no push to GitHub.
- bastion-dev's live CORS, framing and enforcement settings weren't checked.

## 12.6 How support should use these documents

| Question | Go to |
|---|---|
| "What colour, font size or radius should this be?" | `bastion-client/DESIGN.md` for shipped values. `style-guide.md` for intent and the rules in 12.2. |
| "Is this hex a Thoriva colour?" | `gradients.css`, cross-checked against PDF pp. 15–19 |
| "Can we use Space Grotesk in the product?" | The PDF says Space Grotesk with an Arial fallback (pp. 10–13). The style guide says native system fonts (`style-guide.md:30`). Ask the design owner. |
| Logo, imagery or marketing layout | The PDF (pp. 3–8, 25–42) |
| "How do I build, publish or share an app?" | The Vibe Coding guide, Quick start and *Hosting inside Bastion* |
| "Why don't users see my change?" | The guide's lifecycle (12.5.5). Only Publish changes what users see. |
| "Why is the desktop model missing?" | The guide's *When a desktop model shows up* table (`vibe-coding-with-bastion.html:342-355`) and Troubleshooting |
| Reviewing a UI merge request | The Agent rules (12.2.2) and the Accessibility section (12.2.10) |

## 12.7 Gaps and drift

- `gradients.css` contains no gradients, only flat palette tokens (`docs/reference/design-system/gradients.css:1-65`). The name is misleading.
- `style-guide.md` and the shipped client tokens disagree on several values (12.3.3). `bastion-client/DESIGN.md:280` claims sole authority, while `docs/README.md:23` points all staff at bastion-support's style guide.
- The two copies of `gradients.css` differ: the client copy adds `--grey-45: #8E8B85`, which isn't in the PDF.
- The font policy is inconsistent. The PDF says Space Grotesk, with Arial as the system font (pp. 10–13). The style guide says native system stacks (`style-guide.md:30`). The Vibe Coding guide loads Space Grotesk from Google Fonts (`vibe-coding-with-bastion.html:15`, `:32`).
- The Vibe Coding guide's own palette departs from the style guide in places. Its light link colour is `#1F4EBE` (`--blue-700`), where `interactive-foreground` is `--blue-600`. Its light muted text is `#525252` (`--grey-60`), where `muted-foreground` is `--grey-50` (`vibe-coding-with-bastion.html:21`, `:25`).
- The guide has no `status` metadata, unlike the Markdown docs (`vibe-coding-with-bastion.html:9-11`).
- The guide fetches fonts from Google at view time (`vibe-coding-with-bastion.html:13-15`) while marked "Confidential" (`:809`). Offline viewing falls back to Arial.
- The PDF is 69 MB in Git, and it couldn't be rendered on the support workstation without poppler's `pdftoppm`.
- The PDF has no product UI component guidance, so components rest entirely on `style-guide.md` and `DESIGN.md`.

## 12.8 Related chapters

- [Chapter 4](04-product-and-platform-context.md): product vision and SEMOSS concepts behind App Studio.
- [Chapter 8](08-aws-environment-and-edge.md): `PORTAL_ORIGIN` and the app host on bastion-dev.
- [Chapter 11](11-guardrails-and-demo-data.md): guardrails, which the guide says apply to every desktop round.
- [Chapter 13](13-support-playbook.md): the symptom-to-fix index, which includes the guide's troubleshooting messages.
