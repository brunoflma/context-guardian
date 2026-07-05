## 2026-06-18 - LLM Skill UI A11y

**Learning:** When writing instructions for an LLM to generate UI components (like HTML cards), accessibility attributes (ARIA labels, roles, aria-hidden for icons) must be explicitly declared in the prompt/skill file. Otherwise, LLMs typically omit them and the generated interface will be inaccessible by default.
**Action:** Always include explicit `aria-*` and `role` instructions in `.md` files or prompts that instruct an LLM to generate UI.
## 2026-06-23 - Add accessible name to prompt-generated progress bars

**Learning:** Progress bars (`role="progressbar"`) generated via prompt injection in markdown files lack surrounding semantic context to give them an accessible name. Without an explicit `aria-label`, they are announced as just "progress bar" to screen readers, causing an accessibility violation.
**Action:** Always include an explicit `aria-label` (e.g., `aria-label="Progress to next checkpoint"`) when instructing an LLM to generate `role="progressbar"` components in UI cards.

## 2026-06-30 - Enforcing Structural Accessibility in Prompt Generated UI
**Learning:** When instructing LLMs to generate UI components (like HTML cards), semantic meaning and structural accessibility elements (like `<dl>`, `<dt>`, `<dd>` for data rows) along with context-dependent ARIA roles (e.g., `role="status"`, `role="alert"`) must be explicitly mandated in the prompt. LLMs often default to generic wrappers (like `div` or markdown tables) if semantic tags aren't required, which harms screen reader experiences.
**Action:** Always include explicit, mandatory instructions for semantic tags and context-dependent ARIA roles (along with the states that trigger them) in the system prompts/skills definitions that generate UI artifacts.

## 2024-05-24 - Improve Header and Badge Accessibility in LLM Prompts
**Learning:** When instructing LLMs to generate HTML cards with visual indicators like badges or pills, screen readers may announce them out of context if not properly structured. Adding semantic tags like `<header>` and `<h2>` alongside explicit `aria-label` attributes on badges ensures screen readers provide clear context for these visual elements.
**Action:** Always explicitly mandate the use of semantic HTML structure and `aria-label` attributes for badges/pills when prompting LLMs to generate UI components, even for simple indicators.

## 2026-07-04 - Semantic Keyboard Inputs and Redundant Aria Text
**Learning:** When instructing LLMs to generate UI cards with progress bars and visual text, if the visual text duplicates the `aria-valuetext`, it will cause redundant screen reader announcements. Additionally, when instructing LLMs to display user commands in UI hints, failing to mandate the `<kbd>` tag results in plain text that lacks semantic meaning for keyboard inputs.
**Action:** Always instruct the LLM to apply `<span aria-hidden="true">` to visual text that duplicates `aria-valuetext`, and mandate the use of the `<kbd>` semantic tag for any user commands or keyboard inputs displayed in UI hints.

## 2026-07-04 - Enforcing aria-hidden and non-live semantics in Static Badge UI
**Learning:** When instructing LLMs to generate generic HTML elements (like `<span>` pills or badges) with an `aria-label`, avoid using `role="status"`. While `role="status"` makes the `aria-label` discoverable, it creates an implicit live region which causes screen readers to unexpectedly announce static metadata. The correct approach for static UI badges is to use non-live semantics with `aria-label` on the container element and `<span aria-hidden="true">` on the visual text to prevent redundant announcements.
**Action:** Always instruct the LLM to use non-live semantics with `aria-label` on the container of non-semantic generic elements like `<span>` pills (never `role="status"` for static data), and mandate the use of `<span aria-hidden="true">` for the visual text.
