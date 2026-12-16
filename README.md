# Clasmart — Classifieds Marketplace (Architecture Case Study)

**Live platform:** [clasmart.com](https://clasmart.com)

> Production code is private; this repository documents the architecture.

## The problem

Classifieds marketplaces live or die by discoverability: listings must be findable on Google, fast on mobile, and available as a native-feeling app — all while the catalog changes constantly. A single monolith that renders everything server-side, or a purely client-side app that search engines can't index, fails one side of that equation.

Clasmart is a smart classifieds marketplace built as three coordinated clients over one API: an SEO-first web storefront, a published Android app, and a Laravel backend that serves both.

## Architecture

### API backend
- **Laravel 10/12 API** with **MySQL/MariaDB** as the data layer.
- One API serves the web storefront, the mobile app, and marketplace operations (listings, categories, users, and content).

### SEO storefront
- **Next.js 16** storefront built for search: **3,300+ sitemap URLs** covering categories, locations, and listings.
- Server-rendered, indexable pages so marketplace inventory is discoverable through organic search rather than only in-app browsing.

### Mobile app
- **Flutter** Android app published on **Google Play**, consuming the same Laravel API as the web storefront.

### Operations
- Runs on **Ubuntu VPS** infrastructure with **PM2** process management.
- **Off-box build-and-swap deployments:** builds are produced away from the production box and swapped in, giving zero-downtime releases and instant rollback to the previous build.
- **Daily verified backups** of production data.

## Technical decisions

- **API-first with multiple clients:** the Laravel API is the single source of truth; web (Next.js) and mobile (Flutter) evolve independently without duplicating business logic.
- **SEO as architecture, not an afterthought:** the Next.js storefront exists specifically so 3,300+ marketplace URLs are crawlable and indexable — for a classifieds marketplace, organic search is the main acquisition channel.
- **Flutter for mobile:** one codebase for a store-ready Android app, published on Google Play, sharing the same backend contracts as the web.
- **Build-and-swap deploys:** building off-box keeps the production VPS lean and makes every deploy an atomic swap — no half-built artifacts serving traffic, and rollback is a swap back.
- **Verified backups over assumed backups:** daily backups are checked, not just scheduled, so a restore is a known quantity.

## Stack

Laravel 10/12 · PHP · MySQL/MariaDB · Next.js 16 · Flutter · Google Play · Ubuntu VPS · PM2 · Cloudflare

## About this repository

This is an architecture case study of a production platform built and operated by [Stiven Galva](https://github.com/stivengalva), Founder of Galva Global Holdings LLC. Production code is private; this repository documents the architecture.

Live: [clasmart.com](https://clasmart.com)
