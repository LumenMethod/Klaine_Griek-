# De Kleine Griek (Klaine_Griek) — PWA WhatsApp Ordering (V1)

Progressive Web App для греческого бистро **De Kleine Griek** (Dordrecht, NL).  
**V1**: заказ формируется на сайте и отправляется через **WhatsApp** (без оплаты, без доставки).  
Самовывоз: время — **request**, подтверждается владельцем в WhatsApp.

---

## Features (V1)
- **Local-first**: корзина в браузере (Zustand + persist).
- **WhatsApp checkout**: формирование сообщения + переход на `wa.me`.
- **i18n routing**: `/nl`, `/en`, `/ru`  
  - авто-определение языка (Accept-Language)  
  - ручной override через `?lang=nl|en|ru` (cookie)
- **PWA**: `manifest.webmanifest` + Service Worker (Serwist)
- UI: **Glassmorphism + Bento-like layout**
  - Top picks (горизонтальная лента)
  - Categories (горизонтальные chips)
  - Accordion категорий с карточками
  - Sticky order panel (desktop) + sticky bottom bar (mobile)

---

## Tech Stack
- **Next.js** (App Router, TypeScript)
- **Tailwind CSS**
- **Serwist** (Service Worker + caching)
- **Zustand** (cart state + persist)

---

## Project Structure

```txt
public/
  icons/                  # PWA icons
  images/                 # hero + categories + placeholders
  manifest.webmanifest
src/
  app/
    layout.tsx            # root layout (required by Next.js)
    [locale]/
      layout.tsx
      page.tsx
      not-found.tsx
  components/
    Header.tsx
    Hero.tsx
    TopPicksRail.tsx
    CategoryBar.tsx
    CategoryAccordion.tsx
    MenuItemCard.tsx
    CartLines.tsx
    OrderPanel.tsx
    StickyBottomBar.tsx
    ServiceWorkerRegistrar.tsx
  lib/
    cart/store.ts
    i18n/config.ts
    ssot/menu.ts
    ssot/storeHours.ts
    time/openStatus.ts
    time/slots.ts
    ui/cn.ts
    whatsapp/buildMessage.ts
    whatsapp/openWhatsApp.ts
  styles/
    globals.css
    theme.css
  sw.ts                   # Serwist SW source
middleware.ts             # locale routing + cookie override
next.config.mjs           # Serwist build config
tailwind.config.ts