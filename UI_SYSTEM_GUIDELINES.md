# UI System Guidelines

This document defines repeatable layout and copy rules so future changes stay consistent.

## 1) Public route shell contract

Use shared classes from `lib/ui/layout.ts` for public pages like inquiry/support.

- `PUBLIC_MAIN_CLASS`: app page shell (`main`)
- `PUBLIC_SECTION_CLASS`: primary content section background and padding
- `PUBLIC_SECTION_TOP_FADE_CLASS`: top gradient overlay
- `PUBLIC_SECTION_CONTAINER_CLASS`: centered max-width content container
- `PUBLIC_SECTION_HEADER_CLASS`: spacing for page hero/header copy

Do not fork these classes per page unless there is a clear route-specific need.

## 2) Primary/secondary CTA hierarchy

- One dominant owner CTA on sales pages: `Host a Machine`
- Guest support CTA must remain visible but visually lighter than primary CTA.
- If adding tertiary actions, keep them text-only or low-emphasis.

## 3) Dual-track partnership messaging

Keep these two tracks explicit and non-conflicting:

1. **Track A (provider-owned machine)**  
   We provide machine, setup, stock/inventory, and repairs.
2. **Track B (existing venue machine retrofit)**  
   We install card reader + support stock/inventory; venue handles repairs.

Keep Track A as primary; Track B appears as secondary branch/callout.

## 4) Spacing and density

- Preserve touch-safe targets on mobile.
- Use shared section padding contract before introducing route-specific spacing.
- Keep paragraph blocks short and scannable.

## 5) Safe-change protocol

Before shipping UI changes:

- `npx tsc --noEmit`
- `npm run lint`
- `npm run build`
- Mobile and desktop smoke checks on homepage, inquiry, support, admin login.
