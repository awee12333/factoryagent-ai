# DESIGN.md — FactoryAgent

## Design Identity

**Style:** Architectural Night Sky
**Inspiration:** General Intelligence Company / Factory AI
**Tone:** Stark, minimal, powerful. Black and white with blue/purple accents. Agent-native platform.

---

## Color System

### Semantic Roles

| Role | Value | Usage |
|------|-------|-------|
| Primary | `#FFFFFF` | CTAs, active states, key UI elements |
| Secondary | `#3B82F6` | Supporting elements, secondary buttons |
| Accent | `#A855F7` | Highlights, notifications, badges |
| Background | `#000000` | Page background |
| Surface | `#111111` | Cards, panels, elevated elements |
| Text | `#FFFFFF` | Primary text |
| Muted | `#666666` | Secondary text, placeholders, borders |

### Status Colors

| Status | Color | Usage |
|--------|-------|-------|
| Success | `#10B981` | Confirmations, positive metrics |
| Warning | `#F59E0B` | Caution states, pending items |
| Error | `#EF4444` | Errors, critical alerts, failures |
| Info | `#3B82F6` | Informational, neutral highlights |

---

## Typography

### Font Stack

| Role | Font | Fallback |
|------|------|----------|
| Headings | Geist | system-ui, sans-serif |
| Body | Geist | system-ui, sans-serif |
| Monospace | Geist Mono | monospace |

### Type Scale

| Level | Size | Weight | Line Height | Usage |
|-------|------|--------|-------------|-------|
| Display | 48px / 3rem | 700 | 1.1 | Hero sections |
| H1 | 36px / 2.25rem | 700 | 1.2 | Page titles |
| H2 | 28px / 1.75rem | 600 | 1.3 | Section headers |
| H3 | 22px / 1.375rem | 600 | 1.4 | Card titles |
| H4 | 18px / 1.125rem | 500 | 1.4 | Subsections |
| Body | 16px / 1rem | 400 | 1.6 | Paragraphs |
| Small | 14px / 0.875rem | 400 | 1.5 | Captions, labels |
| Tiny | 12px / 0.75rem | 500 | 1.4 | Badges, tags |

---

## Spacing

### Base Unit: 4px

| Token | Value | Usage |
|-------|-------|-------|
| xs | 4px | Tight gaps, icon padding |
| sm | 8px | Inline spacing, small gaps |
| md | 16px | Component padding, card gaps |
| lg | 24px | Section spacing |
| xl | 32px | Major section gaps |
| 2xl | 48px | Page section separation |
| 3xl | 64px | Hero spacing |

### Layout Rhythm
- Card padding: 24px
- Card gap: 16px
- Section gap: 48px
- Page margin: 24px (mobile) / 48px (desktop)
- Max content width: 1280px

---

## Components

### Cards
```css
.card {
  background: #111111;
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 12px;
  padding: 24px;
  transition: all 0.2s ease;
}
.card:hover {
  border-color: #FFFFFF40;
  box-shadow: 0 4px 12px rgba(0,0,0,0.3);
}
```

### Buttons
```css
.btn-primary {
  background: #FFFFFF;
  color: #000000;
  padding: 10px 20px;
  border-radius: 8px;
  font-weight: 500;
  font-size: 14px;
  transition: opacity 0.15s;
}
.btn-secondary {
  background: transparent;
  color: #FFFFFF;
  border: 1px solid #66666640;
  padding: 10px 20px;
  border-radius: 8px;
}
```

### Data Tables
```css
.table {
  width: 100%;
  border-collapse: collapse;
}
.table th {
  text-align: left;
  padding: 12px 16px;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: #666666;
  border-bottom: 1px solid #66666620;
}
.table td {
  padding: 12px 16px;
  font-size: 14px;
  border-bottom: 1px solid #66666610;
}
```

### Badges / Tags
```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: 2px 8px;
  border-radius: 9999px;
  font-size: 12px;
  font-weight: 500;
}
.badge-success { background: #10B98120; color: #10B981; }
.badge-warning { background: #F59E0B20; color: #F59E0B; }
.badge-error { background: #EF444420; color: #EF4444; }
.badge-info { background: #3B82F620; color: #3B82F6; }
```

### Charts / Data Visualization
- Primary data line: `#FFFFFF`
- Secondary data line: `#A855F7`
- Grid lines: `#66666615`
- Axis labels: `#666666`
- Tooltip background: `#111111`
- Chart area fill: `#FFFFFF10`

---

## Layout

### Page Structure
```
┌─────────────────────────────────────────────┐
│  Sidebar (240px)  │  Main Content           │
│                   │                         │
│  Logo             │  Page Header            │
│  Navigation       │  ─────────────────────  │
│  Agent Status     │  Content Area           │
│                   │  (cards, tables, charts) │
│                   │                         │
│  Settings         │  Footer / Status Bar    │
└─────────────────────────────────────────────┘
```

### Responsive Breakpoints
| Breakpoint | Width | Layout |
|-----------|-------|--------|
| Mobile | <768px | Single column, bottom nav |
| Tablet | 768-1024px | Collapsed sidebar |
| Desktop | 1024-1440px | Full sidebar + content |
| Wide | >1440px | Sidebar + content + panel |

---

## Pages

### 1. Agent Fleet
### 2. Task Router
### 3. Code Generation
### 4. Resource Monitor
### 5. Identity Manager
### 6. Orchestrator

---

## Motion & Animation

| Element | Duration | Easing | Property |
|---------|----------|--------|----------|
| Hover states | 150ms | ease-out | opacity, border-color |
| Card transitions | 200ms | ease | transform, box-shadow |
| Page transitions | 300ms | ease-in-out | opacity |
| Data updates | 400ms | ease-out | color, background |
| Loading skeleton | 1.5s | linear | opacity (pulse) |

---

## Accessibility

- Minimum contrast ratio: 4.5:1 (text), 3:1 (large text, UI components)
- Focus indicators: 2px solid `#FFFFFF` with 2px offset
- Touch targets: minimum 44x44px
- Reduced motion: respect `prefers-reduced-motion`
- Screen reader: semantic HTML, ARIA labels on interactive elements
- Keyboard navigation: all interactive elements focusable

---

## Do Not Use

- Gradients on text (except hero display)
- More than 3 font weights on one page
- Shadows heavier than `0 4px 12px rgba(0,0,0,0.15)`
- Border radius larger than 16px (except pills/badges)
- Animations longer than 400ms for UI feedback
- Pure black (`#000000`) for text — use `#FFFFFF` instead
- Inline styles — use design tokens
- Fixed pixel widths on content containers

---

*Generated for AI agent consumption. Paste this file into your coding agent context before building UI.*
