# Saaman (MVP)

> **Hyperlocal Multivendor E-Commerce** — A WordPress-based marketplace where customers only see nearby stores and products within a **2 km radius**, place orders locally, and let participating stores fulfil and ship directly.

![Status](https://img.shields.io/badge/status-mvp-blue)
![Platform](https://img.shields.io/badge/platform-WordPress-21759B)
![Model](https://img.shields.io/badge/model-hyperlocal--multivendor-green)

---

## Overview

**Saaman** is a location-scoped multivendor e-commerce website built to connect neighbourhood shoppers with nearby retailers rather than overwhelming them with an entire city or country catalogue.

Once a customer creates an account and sets their location, the storefront filters visibility so they only browse stores and products within a **2 km radius**, enabling faster local fulfilment and direct store-level shipping.

## Current Status

**Project Status:** MVP / Prototype (adjust to match your repo: active, archived, or demo-only).  
Built to validate hyperlocal discovery, vendor onboarding, radius-based store filtering, and direct store-to-customer order fulfilment on top of WordPress.

---

## Key Features (Working in MVP)

* **2 km Radius Store Filtering:** Customers only see stores operating within 2 km of their registered/selected location—hiding out-of-range vendors.
* **Location-Scoped Product Catalogue:** Product listings automatically reflect inventory available at nearby eligible stores rather than the full marketplace.
* **Customer Accounts & Ordering:** Account registration, address/location capture, cart checkout, and order tracking.
* **Multivendor Store Management:** Independent vendor profiles, product listings, and order queues.
* **Direct Store Shipping:** Orders route to the matching store so vendors can pack and ship directly to the customer.

---

## Tech Stack & Architecture

Designed to validate a hyperlocal multivendor workflow quickly using WordPress and modular plugins:

| Layer | Technology | Role |
|---|---|---|
| **CMS & Core** | **WordPress** | Site structure, user roles, theme, and admin workflows |
| **Commerce & Vendors** | **E-Commerce & Multivendor Plugins** *(list exact plugins)* | Storefronts, product catalogues, vendor dashboards, and split/routed orders |
| **Geo-Filtering** | **Location / Radius Rules** *(list exact plugin or custom snippet)* | Enforcing the 2 km customer-to-store visibility boundary |
| **Shipping** | **Store-Level Shipping Configuration** | Per-vendor dispatch and delivery handling |

---

## Technical Trade-Offs (Why This Stack?)

* **WordPress + plugins over custom full-stack build:** Faster MVP turnaround for vendor onboarding, checkout, and role management while testing whether hyperlocal radius gating works in practice.
* **Strict 2 km boundary:** Prioritises neighbourhood relevance and quick dispatch over wide catalogue selection; may need dynamic radius fallback (e.g., expanding when inventory is sparse) in later versions.

---

## Known Limitations / Out of Scope for v1

* **Exact Plugin & Config Dependencies:** Behavior depends on third-party multivendor, geolocation, and shipping plugin settings (document versions and hooks in `docs/`).
* **Edge-Case Geocoding & Inventory Sync:** Address accuracy, GPS drift near the 2 km border, and real-time stock clashes across multiple stores need hardening before broad rollout.
* **Payments & Payouts:** Confirm whether COD, gateway splits, or manual vendor settlement are enabled in your current build.

---
