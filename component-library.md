# Component Library

To maintain the "Engineered Elegance" design system, we rely on a strict set of reusable UI components located in `src/components/ui/`. 

When building new sections or pages, **always** use these components rather than writing raw HTML/Tailwind from scratch.

---

### `<Button />`

The primary call-to-action element. It is styled with strict borders, minimal radiuses, and specific hover effects to match the brand identity.

* **Usage**: `import { Button } from "@/components/ui/Button";`
* **Props**: Standard HTML button attributes, plus variants (e.g., primary vs secondary styling).

### `<Card />`

Used to group content such as portfolio projects or service offerings. It strictly enforces the dark theme background (`bg-bg-primary` or `bg-bg-secondary`) and border styling.

* **Usage**: `import { Card } from "@/components/ui/Card";`
* **Props**: 
  * `hoverEffect` (boolean): If true, applies an interactive hover state.
  * `className` (string): For custom overrides.

### `<SectionHeader />`

Used at the top of major homepage or page sections to introduce the content. It enforces the typography rules (CalSans for headings, Inter for standard text) and includes a standard kicker.

* **Usage**: `import { SectionHeader } from "@/components/ui/SectionHeader";`
* **Props**:
  * `title` (string): The main heading (e.g., "Shipped Projects").
  * `kicker` (string): The monospaced super-heading (e.g., "// SELECTED WORK").
