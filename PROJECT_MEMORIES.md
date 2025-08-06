# Vibe-Coding Project Memories & Standards

## 🎯 Memory 1: Framework Standards
**CRITICAL FRAMEWORK REQUIREMENTS:**
- **Next.js 15** with App Router exclusively (NO Pages Router)
- **React 19** with Client Components as default for UI showcase
- **TypeScript** in strict mode
- **Tailwind v4** with OKLCH colors
- **ShadCN UI** components mandatory
- **Lucide React** icons only

**Component Strategy:**
- Use **Server Components** only for: static layouts, SEO pages, server-side data fetching
- Use **Client Components** for: UI showcase, interactive features, React 19 features
- Leverage React 19 features: `use()`, `useActionState`, `useOptimistic`

**File Naming (NON-NEGOTIABLE):**
- Files: `kebab-case` (e.g., `user-profile.tsx`)
- Components: `PascalCase` (e.g., `UserProfile`)

---

## 🧩 Memory 2: ShadCN UI Component Standards
**CRITICAL: Always use ShadCN UI components over native HTML**

**Mandatory Component Hierarchy:**
1. **Form Elements:** `<Button>`, `<Input>`, `<Textarea>`, `<Select>`
2. **Layout:** `<Card>`, `<Separator>`, `<Tabs>`
3. **Feedback:** `<Alert>`, `<Badge>`, `<Progress>`
4. **Overlays:** `<Dialog>`, `<Sheet>`, `<Popover>`

**NEVER USE:**
- Native HTML form elements (`<button>`, `<input>`, `<textarea>`)
- Unstyled components
- Custom form elements

**ALWAYS USE:**
- `<Button>` from `@/components/ui/button`
- `<Input>` from `@/components/ui/input`
- `<Textarea>` from `@/components/ui/textarea`

---

## 🎨 Memory 3: Tailwind v4 + OKLCH Design System Standards
**CRITICAL COLOR REQUIREMENTS:**
- All colors MUST be defined in `globals.css` using OKLCH format
- Use semantic naming: `danger`, `success`, `warning`, `primary`, `secondary`
- NEVER use arbitrary Tailwind classes like `bg-red-400` or `text-blue-500`

**Color Definition Pattern:**
```css
:root {
  --color-primary: oklch(0.5 0.2 250);
  --color-danger: oklch(0.6 0.2 25);
  --color-success: oklch(0.7 0.15 120);
}
```

**Theme Mapping:**
```css
@theme {
  --color-primary: oklch(var(--color-primary));
  --color-danger: oklch(var(--color-danger));
}
```

**Icon Standards:**
- **Lucide React** is the ONLY icon system allowed
- Consistent sizing: `h-4 w-4` (16px), `h-5 w-5` (20px), `h-6 w-6` (24px)
- Dark mode support automatic through OKLCH definitions

---

## 📋 Memory 4: Code Quality Standards
**Component Limits:**
- Components: **under 300 lines**
- Functions: **under 50 lines**
- Maximum: **5 useState calls per component**

**Code Structure:**
- Use early returns
- Avoid deep nesting
- Follow mandatory component template structure
- Include JSDoc documentation
- Proper error handling
- Accessibility attributes (ARIA labels, keyboard navigation)

**Performance Requirements:**
- Use proper memoization
- Leverage React 19 patterns
- Optimize for bundle size
- Implement proper error boundaries

---

## 🏗️ Memory 5: Component Development Process
**Mandatory Component Template:**
```typescript
"use client"

import { Button } from "@/components/ui/button"
import { Input } from "@/components/ui/input"
import { Card } from "@/components/ui/card"
import { Settings, User, Plus } from "lucide-react"

interface ComponentNameProps {
  // TypeScript interfaces
}

export function ComponentName({ ...props }: ComponentNameProps) {
  // Component logic
  return (
    <Card className="p-6">
      {/* ShadCN components only */}
    </Card>
  )
}
```

**File Organization Pattern:**
- `kebab-case` file naming
- PascalCase component names
- Semantic Tailwind classes referencing `globals.css`
- Proper error boundaries and loading states

**NEVER USE:**
- Native HTML elements
- Arbitrary Tailwind color classes
- Other icon libraries

---

## 🎯 Memory 6: Lucide React Icons Standards
**CRITICAL ICON REQUIREMENTS:**
- **Lucide React** is the ONLY icon library allowed
- Import only specific icons needed for bundle optimization
- Tree-shaking support for optimal performance

**Standard Sizing Patterns:**
- Small: `h-4 w-4` (16px)
- Medium: `h-5 w-5` (20px)
- Large: `h-6 w-6` (24px)
- Extra Large: `h-8 w-8` (32px)

**Common Icon Patterns:**
- Settings, User, Plus, Minus, Trash2
- ChevronRight, AlertTriangle, CheckCircle
- Search, Filter, Download, Upload

**Accessibility:**
- Always provide `aria-label` when icons used without text
- Use semantic icon names
- Ensure keyboard navigation support

---

## ⚡ Memory 7: Performance Standards
**Component Strategy:**
- **Client Components** for UI showcase with interactive features
- **Server Components** for static layouts, SEO pages, server-side data fetching
- Use dynamic imports for heavy components with proper loading states

**React 19 Features:**
- Use `use()` instead of `useEffect` + `useState`
- Use `useOptimistic` for UI updates
- Use `useActionState` for form handling

**Optimization Requirements:**
- Always use ShadCN components
- Use semantic Tailwind classes referencing `globals.css` OKLCH colors
- Import only needed Lucide React icons
- Implement proper error handling with ErrorBoundary components
- Never use arbitrary Tailwind color classes

**Bundle Optimization:**
- Tree-shake unused components
- Lazy load heavy components
- Optimize icon imports
- Use proper code splitting

---

## ✅ Quality Assurance Checklist
Before completing any task:
- [ ] Todo list created and all items marked complete
- [ ] Code follows project technical standards
- [ ] Uses project's established component patterns
- [ ] Maintains consistency with project conventions
- [ ] Personal satisfaction with code quality and clarity
- [ ] Test implementations thoroughly
- [ ] Ensure accessibility standards are met
- [ ] Optimize for performance using project-appropriate techniques
- [ ] Document complex logic and architectural decisions
- [ ] Explained architectural decisions clearly
- [ ] Asked for clarification when requirements were unclear
- [ ] Provided progress updates through todo status
- [ ] Maintained concise and focused communication

## 🔄 Development Workflow
1. **📝 CREATE TODO LIST** - NEVER SKIP
2. **🎯 ANALYZE** requirements against project standards
3. **💻 IMPLEMENT** using established patterns and best practices
4. **🔍 REVIEW** code for quality and consistency
5. **✅ MARK TODOS COMPLETE** when finished 