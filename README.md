# MealWay

**The menu & meal-booking platform for contract caterers.**

MealWay is the operating system for companies that run corporate meal contracts. Publish menus to every client, let each client's employees book their own meals, and walk into service with a confirmed headcount instead of a guess — every contract, client and site in one place.

It's built for the provider. You manage the contracts and menus; your clients' staff get a consumer-grade booking experience on any device; and you get live bookings, locked cut-offs and the data to plan service with certainty.

---

## The problem it solves

Most meal contracts still run on PDFs, WhatsApp groups and yesterday's numbers:

| The old way | With MealWay |
| --- | --- |
| Menus shared as PDFs and group chats | Publish menus to every client in seconds |
| Headcounts guessed from yesterday | Live, confirmed headcounts before you cook |
| Bookings collected by email and phone | Employees book their own meals, by policy |
| Every contract managed differently | Every contract, client and site in one place |
| Manual tallies — late and error-prone | Booking data ready the moment you need it |

---

## How it works

1. **Set up the contract** — add a client company, its sites, booking policies and the people allowed to order.
2. **Build the menu** — create daily and weekly menus with items, nutrition and pricing, tailored per contract.
3. **Publish to employees** — push the live menu to every client's staff on web or mobile, instantly.
4. **Employees book** — staff browse and book their own meals within the cut-off windows you set.
5. **Confirm & lock** — bookings lock at cut-off, giving you a confirmed headcount before service.
6. **Serve** — per-site counts and pick lists, ready for your team to fulfil.
7. **Review** — booking and consumption data per client and site, whenever you need it.

---

## Features

### Platform modules
- **Employee Portal** — each client's staff browse the menu and book meals from any device: one-tap booking, dietary profiles and cut-off reminders.
- **Provider Console** — manage every contract, menu, site and user from one operational view, with policy and user governance built in.
- **Menu Manager** — build menus once, then publish tailored versions to each client in seconds: per-client items, pricing, scheduling and nutrition data.
- **Booking & Headcounts** — watch bookings land in real time and lock confirmed headcounts at every cut-off.
- **Analytics Engine** — consumption and booking patterns per client and site, turned into decisions instead of month-end reports.

### Menu management
Six course categories — **Main Courses, Soups, Salads, Sides, Desserts and Fruits** — built centrally and published per client, with nutrition data, allergen flags and seasonal logic on every item.

### Operations
- Per-client and multi-site support
- Configurable cut-off windows and booking policies
- Automated notifications and booking-change handling
- Nutrition and allergen information on every dish
- Live booking feed and per-site pick lists

### Security & scale
- Role-based access with least-privilege across every module
- Encryption in transit and at rest, with key rotation
- Immutable audit trails for every event
- SSO & MFA aligned to enterprise IT policy
- Multi-tenant cloud with isolated, regionally deployable tenants

---

## This repository

This repo is the MealWay marketing site — a single-page React app built with Vite and TypeScript.

### Tech stack
- **React 19** + **TypeScript**
- **Vite** for dev/build
- **Lenis** for smooth scrolling
- **lucide-react** for icons
- Hand-authored CSS (no framework), with a custom split-flap "departures board" hero

### Getting started
```bash
npm install      # install dependencies
npm run dev      # start the dev server (http://localhost:5173)
npm run build    # type-check and build to dist/
npm run preview  # preview the production build
npm run lint     # run eslint
```

### Project structure
```
src/App.tsx              # the entire site (sections, styles, hooks)
public/img/food/         # menu food photography
public/img/shots/        # product screenshots for the "See it live" section
```

> **Swapping screenshots:** drop real captures over `public/img/shots/dashboard.svg`,
> `menu.svg` and `bookings.svg` (16:10 works best), then `npm run build`.

---

Built by [Prestige Saudi Company](https://www.dlisaudi.com) — Riyadh.
