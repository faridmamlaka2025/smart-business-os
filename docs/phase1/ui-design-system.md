# Phase 1 — UI Design System Specification

## Design Philosophy

**Professional SaaS Grade** — Clean, functional, scalable. Not flashy. Built for daily use by cashiers, managers, accountants.

## Color System

### Light Theme (Default)
```css
:root {
  /* Brand */
  --color-primary: #1E3A8A;        /* Blue 800 */
  --color-primary-hover: #1E40AF;  /* Blue 900 */
  --color-primary-light: #DBEAFE;  /* Blue 100 */
  --color-primary-text: #FFFFFF;

  /* Semantic */
  --color-success: #059669;        /* Emerald 600 */
  --color-success-light: #D1FAE5;  /* Emerald 100 */
  --color-warning: #D97706;        /* Amber 600 */
  --color-warning-light: #FEF3C7;  /* Amber 100 */
  --color-error: #DC2626;          /* Red 600 */
  --color-error-light: #FEE2E2;    /* Red 100 */
  --color-info: #0284C7;           /* Sky 600 */
  --color-info-light: #E0F2FE;     /* Sky 100 */

  /* Neutral */
  --color-bg: #F8FAFC;             /* Slate 50 */
  --color-bg-elevated: #FFFFFF;    /* White */
  --color-bg-hover: #F1F5F9;       /* Slate 100 */
  --color-border: #E2E8F0;         /* Slate 200 */
  --color-border-strong: #CBD5E1;  /* Slate 300 */
  --color-text: #0F172A;           /* Slate 900 */
  --color-text-secondary: #475569; /* Slate 600 */
  --color-text-muted: #94A3B8;     /* Slate 400 */
  --color-text-inverse: #FFFFFF;

  /* Shadows */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
}
```

### Dark Theme
```css
[data-theme="dark"] {
  --color-primary: #3B82F6;        /* Blue 500 */
  --color-primary-hover: #60A5FA;  /* Blue 400 */
  --color-primary-light: #1E3A8A;  /* Blue 800 */
  --color-primary-text: #FFFFFF;

  --color-success: #34D399;        /* Emerald 400 */
  --color-success-light: #064E3B;  /* Emerald 900 */
  --color-warning: #FBBF24;        /* Amber 400 */
  --color-warning-light: #78350F;  /* Amber 900 */
  --color-error: #F87171;          /* Red 400 */
  --color-error-light: #7F1D1D;    /* Red 900 */
  --color-info: #38BDF8;           /* Sky 400 */
  --color-info-light: #0C4A6E;     /* Sky 900 */

  --color-bg: #0F172A;             /* Slate 950 */
  --color-bg-elevated: #1E293B;    /* Slate 800 */
  --color-bg-hover: #334155;       /* Slate 700 */
  --color-border: #334155;         /* Slate 700 */
  --color-border-strong: #475569;  /* Slate 600 */
  --color-text: #F8FAFC;           /* Slate 50 */
  --color-text-secondary: #CBD5E1; /* Slate 300 */
  --color-text-muted: #64748B;     /* Slate 500 */
  --color-text-inverse: #0F172A;
}
```

## Typography

### Font Stack
```css
--font-sans: 'Inter', 'Noto Sans Arabic', system-ui, sans-serif;
--font-mono: 'JetBrains Mono', 'Fira Code', monospace;
```

### Type Scale
| Token | Size | Weight | Line Height | Use Case |
|---|---|---|---|---|
| `--text-xs` | 12px | 400 | 1.5 | Labels, captions, timestamps |
| `--text-sm` | 14px | 400 | 1.5 | Body small, inputs, table cells |
| `--text-base` | 16px | 400 | 1.6 | Body, paragraphs, forms |
| `--text-lg` | 18px | 400 | 1.6 | Emphasized body |
| `--text-xl` | 20px | 500 | 1.4 | Card titles, section headers |
| `--text-2xl` | 24px | 600 | 1.3 | Page titles |
| `--text-3xl` | 30px | 700 | 1.2 | Dashboard hero numbers |
| `--text-4xl` | 36px | 700 | 1.1 | Large displays |

### Arabic Typography
- Use `Noto Sans Arabic` for Arabic content
- RTL-aware letter spacing
- Line height 1.7 for Arabic body text

## Spacing System

```css
--space-1: 4px;   --space-2: 8px;   --space-3: 12px;
--space-4: 16px;  --space-5: 20px;  --space-6: 24px;
--space-8: 32px;  --space-10: 40px; --space-12: 48px;
--space-16: 64px; --space-20: 80px;
```

## Border Radius

```css
--radius-none: 0;
--radius-sm: 4px;
--radius-md: 8px;
--radius-lg: 12px;
--radius-xl: 16px;
--radius-full: 9999px;
```

## Component Library (Radix UI + Tailwind)

### Core Components

| Component | Variants | States |
|---|---|---|
| Button | primary, secondary, outline, ghost, danger, success | default, hover, active, disabled, loading |
| Input | text, number, search, password, textarea | default, focus, error, disabled, readonly |
| Select | single, multi, searchable, creatable | default, open, focus, error, disabled |
| Table | striped, bordered, hoverable, sortable, selectable | loading, empty, error |
| Modal | default, fullscreen, drawer (mobile) | open, closing |
| Dropdown | menu, combobox, action menu | open, closed |
| Tabs | line, enclosed, soft | active, inactive |
| Badge | default, success, warning, error, info, outline | - |
| Avatar | image, initials, fallback | - |
| Tooltip | top, bottom, left, right | - |
| Toast | success, error, warning, info, default | - |
| Skeleton | text, circular, rectangular | pulse, wave |
| Pagination | default, compact | - |
| Breadcrumb | default, with separators | - |
| Accordion | single, multiple | open, closed |
| Dialog | alert, confirm, form | open, closed |
| Popover | default, with arrow | open, closed |
| Checkbox | default, indeterminate | checked, unchecked, disabled |
| Radio | default, card | checked, unchecked, disabled |
| Switch | default, with label | on, off, disabled |
| Slider | single, range | - |
| DatePicker | single, range, multiple | - |
| DataGrid | virtualized, editable, grouped | - |

### Layout Components

| Component | Description |
|---|---|
| `AppShell` | Root layout: Sidebar + Header + Main + Footer |
| `Sidebar` | Collapsible, responsive, nested navigation |
| `Header` | Search, notifications, user menu, branch switcher |
| `PageHeader` | Title, actions, breadcrumbs, filters |
| `Card` | Elevated container with header/body/footer |
| `Panel` | Section container with optional title/actions |
| `Grid` | Responsive grid (1/2/3/4/6/12 columns) |
| `Stack` | Vertical/horizontal stack with gap |
| `Divider` | Horizontal/vertical with label support |
| `ScrollArea` | Custom styled scrollbars |

### Data Display

| Component | Features |
|---|---|
| `DataTable` | Sort, filter, paginate, select, expand, export, column resize, virtualized |
| `StatCard` | Value, label, trend, sparkline, action |
| `Progress` | Linear, circular, stepped, with label |
| `Chart` | Line, bar, area, pie, donut (Recharts) |
| `KPI` | Large number with comparison, period selector |
| `Timeline` | Vertical/horizontal, alternating, with icons |
| `TreeView` | Expandable, checkboxes, drag-drop |
| `Kanban` | Columns, drag-drop, WIP limits |

### Form Components

| Component | Features |
|---|---|
| `Form` | React Hook Form + Zod validation |
| `Field` | Label, input, error, hint, required asterisk |
| `FieldArray` | Dynamic fields (add/remove/reorder) |
| `Wizard` | Multi-step with progress, validation per step |
| `FileUpload` | Drag-drop, preview, progress, multiple |
| `RichText` | TipTap editor, RTL support |
| `SignaturePad` | Canvas-based, mobile-friendly |

## Responsive Breakpoints

```css
--bp-xs: 320px;   /* Mobile portrait */
--bp-sm: 640px;   /* Mobile landscape */
--bp-md: 768px;   /* Tablet portrait */
--bp-lg: 1024px;  /* Tablet landscape / small desktop */
--bp-xl: 1280px;  /* Desktop */
--bp-2xl: 1536px; /* Large desktop */
```

### Layout Behavior

| Breakpoint | Sidebar | Header | Tables | Forms |
|---|---|---|---|---|
| `< md` | Drawer (hamburger) | Compact, search in drawer | Card layout (stacked) | Full width, stacked |
| `md - lg` | Collapsible (icon only) | Full | Horizontal scroll | 2-column grid |
| `> lg` | Full expanded | Full | Full | Multi-column |

## RTL Support

```css
/* Automatic via Tailwind RTL plugin */
[dir="rtl"] {
  /* Logical properties used throughout */
  margin-inline-start: var(--space-4);
  padding-inline-end: var(--space-2);
  border-inline-start: 1px solid var(--color-border);
  text-align: start;
}

/* Icon flipping */
[dir="rtl"] .icon-chevron-right {
  transform: scaleX(-1);
}

/* Arabic font loading */
@font-face {
  font-family: 'Noto Sans Arabic';
  src: url('/fonts/NotoSansArabic-VariableFont_wght.ttf') format('truetype');
  font-display: swap;
}
```

## Dark Mode Implementation

```tsx
// ThemeProvider.tsx
const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState<'light' | 'dark'>(() => {
    if (typeof window !== 'undefined') {
      return (localStorage.getItem('theme') as 'light' | 'dark') ||
             (window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
    }
    return 'light';
  });

  useEffect(() => {
    document.documentElement.setAttribute('data-theme', theme);
    localStorage.setItem('theme', theme);
  }, [theme]);

  return <ThemeContext.Provider value={{ theme, setTheme }}>{children}</ThemeContext.Provider>;
};
```

## PWA Configuration

### Manifest (`public/manifest.json`)
```json
{
  "name": "SMART BUSINESS OS",
  "short_name": "SBOS",
  "description": "Enterprise Multi-Branch ERP + POS + Inventory + HR + Accounting",
  "start_url": "/",
  "display": "standalone",
  "orientation": "portrait-primary",
  "background_color": "#F8FAFC",
  "theme_color": "#1E3A8A",
  "dir": "rtl",
  "lang": "ar",
  "icons": [
    { "src": "/icons/icon-72.png", "sizes": "72x72", "type": "image/png", "purpose": "any maskable" },
    { "src": "/icons/icon-96.png", "sizes": "96x96", "type": "image/png", "purpose": "any maskable" },
    { "src": "/icons/icon-128.png", "sizes": "128x128", "type": "image/png", "purpose": "any maskable" },
    { "src": "/icons/icon-144.png", "sizes": "144x144", "type": "image/png", "purpose": "any maskable" },
    { "src": "/icons/icon-152.png", "sizes": "152x152", "type": "image/png", "purpose": "any maskable" },
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png", "purpose": "any maskable" },
    { "src": "/icons/icon-384.png", "sizes": "384x384", "type": "image/png", "purpose": "any maskable" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png", "purpose": "any maskable" }
  ],
  "categories": ["business", "finance", "productivity"],
  "shortcuts": [
    { "name": "POS", "url": "/pos", "icons": [{ "src": "/icons/pos.png", "sizes": "192x192" }] },
    { "name": "Dashboard", "url": "/dashboard", "icons": [{ "src": "/icons/dashboard.png", "sizes": "192x192" }] },
    { "name": "Products", "url": "/products", "icons": [{ "src": "/icons/products.png", "sizes": "192x192" }] }
  ]
}
```

### Service Worker (Workbox)
```typescript
// vite.config.ts - PWA plugin config
import { VitePWA } from 'vite-plugin-pwa';

VitePWA({
  registerType: 'autoUpdate',
  includeAssets: ['favicon.ico', 'robots.txt'],
  manifest: { /* ... */ },
  workbox: {
    globPatterns: ['**/*.{js,css,html,ico,png,svg,woff2}'],
    runtimeCaching: [
      {
        urlPattern: /^https:\/\/api\./i,
        handler: 'NetworkFirst',
        options: {
          cacheName: 'api-cache',
          expiration: { maxEntries: 100, maxAgeSeconds: 60 * 60 * 24 },
          networkTimeoutSeconds: 10,
          plugins: [
            { cacheWillUpdate: async ({ response }) => response.ok ? response : null }
          ]
        }
      },
      {
        urlPattern: /\.(?:png|jpg|jpeg|svg|webp|woff2)$/,
        handler: 'CacheFirst',
        options: {
          cacheName: 'static-assets',
          expiration: { maxEntries: 500, maxAgeSeconds: 60 * 60 * 24 * 30 }
        }
      }
    ],
    navigateFallback: '/index.html',
    cleanupOutdatedCaches: true
  }
});
```

## Icon System

- **Library**: Lucide React (consistent, tree-shakeable)
- **Size tokens**: `--icon-xs: 14px`, `--icon-sm: 18px`, `--icon-md: 22px`, `--icon-lg: 28px`, `--icon-xl: 36px`
- **Arabic-aware**: Directional icons flip in RTL

## Animation & Motion

```css
--duration-fast: 150ms;
--duration-normal: 250ms;
--duration-slow: 350ms;
--easing-standard: cubic-bezier(0.4, 0, 0.2, 1);
--easing-emphasized: cubic-bezier(0.4, 0, 0, 1);

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
```

### Transitions
- Page transitions: 250ms fade + slide
- Modal/drawer: 200ms scale + fade
- Tooltip: 100ms fade
- Toast: 300ms slide + fade
- Table row hover: 100ms background
- Button press: 50ms scale(0.98)

## Accessibility (WCAG 2.1 AA)

| Requirement | Implementation |
|---|---|
| Color contrast | 4.5:1 normal, 3:1 large text |
| Focus visible | `focus-visible` ring (2px, primary, offset 2px) |
| Keyboard nav | All interactive elements reachable, logical tab order |
| ARIA labels | All icon buttons, form inputs, dynamic regions |
| Live regions | Toasts, loading states, error announcements |
| Skip links | "Skip to main content" at top |
| Language | `lang="ar"` / `lang="en"`, `dir="rtl"` / `dir="ltr"` |
| Touch targets | Minimum 44x44px (48x48px preferred) |

## Mobile-First POS Optimizations

### Bottom Navigation (Mobile)
```tsx
// 5 tabs max, thumb-reachable
const POS_BOTTOM_TABS = [
  { id: 'cart', label: 'السلة', icon: ShoppingCart, badge: cartCount },
  { id: 'products', label: 'المنتجات', icon: PackageSearch },
  { id: 'customers', label: 'العملاء', icon: Users },
  { id: 'suspended', label: 'معلقة', icon: PauseCircle, badge: suspendedCount },
  { id: 'more', label: 'المزيد', icon: MoreHorizontal }
];
```

### Touch-Friendly
- Button height: 56px minimum
- Input height: 56px
- List item height: 64px
- Swipe actions on list items
- Pull-to-refresh on lists
- Haptic feedback (where supported)

### Barcode Scanner
- Camera API with torch toggle
- Continuous scan mode
- Manual entry fallback
- Sound/vibration on success

## Print Styles

```css
@media print {
  .no-print { display: none !important; }
  .print-only { display: block !important; }
  .receipt { width: 80mm; margin: 0; padding: 8px; font-size: 12px; }
  .receipt-table { width: 100%; border-collapse: collapse; }
  .receipt-table td { padding: 2px 4px; }
  @page { margin: 0; size: auto; }
}
```

## Design Tokens Export (JSON)

```json
{
  "colors": { "primary": "#1E3A8A", "success": "#059669", ... },
  "spacing": { "1": "4px", "2": "8px", ... },
  "typography": { "fontSans": "Inter, Noto Sans Arabic", "scale": { "xs": "12px", ... } },
  "borderRadius": { "sm": "4px", "md": "8px", ... },
  "shadows": { "sm": "0 1px 2px...", "md": "0 4px 6px...", ... },
  "breakpoints": { "sm": "640px", "md": "768px", ... },
  "zIndex": { "dropdown": 100, "modal": 200, "toast": 300, "tooltip": 400 }
}
```

## Implementation Checklist

- [x] Color system (light/dark)
- [x] Typography scale
- [x] Spacing system
- [x] Border radius
- [x] Component inventory
- [x] Responsive breakpoints
- [x] RTL strategy
- [x] Dark mode implementation
- [x] PWA manifest + SW config
- [x] Icon system
- [x] Animation tokens
- [x] Accessibility requirements
- [x] Mobile POS optimizations
- [x] Print styles
- [x] Design tokens JSON

---

**Status**: Phase 1 UI Design System **COMPLETE**
**Next**: API Contract (OpenAPI) + Environment Config + Docker Setup