# The Arch Trading

**A web platform that takes a customer's order from China from first request to delivery.**

![Homepage with the main service groups](./images/1-cover-homepage.jpg)

> This is my own project, not client work. It is in testing and has not launched. All names, orders and prices in the screenshots are sample data.

| | |
|---|---|
| **My role** | Founder & Product Designer |
| **Platform** | Responsive web app for desktop and mobile |
| **Languages** | Thai and English |
| **Built with** | Next.js, TypeScript, Tailwind CSS, Supabase |

## The idea

Buying from China often means juggling product links, prices, payment slips and shipping updates across different chats. The Arch Trading brings these steps into one place, so customers can see where their order stands and the team can see what to do next.

## What I did

- Planned the 12 services and the order flow
- Designed the UI/UX in Figma for the website, customer portal, back office and mobile
- Directed and tested the build, using AI-assisted coding

## How an order works

```mermaid
flowchart TD
    A[Customer sends a request] --> B[Team prepares a quotation]
    B --> C{Customer decides}
    C -->|Requests changes| B
    C -->|Declines| X[Quotation closed]
    C -->|Approves| D[Customer uploads a payment slip]
    D --> E[Team checks the payment]
    E --> F[Order in progress]
    F --> G[Delivery and handover]
```

A person on the team always checks the payment. The system never approves money by itself.

## Main features

### Customer portal

Customers can compare quotation versions, then approve, request changes or decline.

![Quotation waiting for the customer's approval](./images/2-customer-quotation.jpg)

Each order has one page with its progress, quotation, payment and requested items. Customers also have documents, notifications and chat with the team.

![Order page showing progress, quotation and payment](./images/3-customer-order-tracking.jpg)

### Back office

The team manages orders, quotations, payment checks, refunds, partners, logistics and customer chat from one menu.

![Back office order list](./images/4-admin-orders.jpg)

Reports show money received, costs, profit and service performance for a chosen period, with CSV downloads.

![Back office reports with sample figures](./images/5-admin-reports.jpg)

### Mobile

Customers can browse services and send a request from their phone.

![Home, services and request form on mobile](./images/6-mobile.jpg)

## System overview

```mermaid
flowchart TD
    W[Public website] --> N[Next.js web app]
    P[Customer portal] --> N
    O[Back office] --> N
    N --> S[Supabase: accounts, database and private files]
```

- **One app, three areas:** the website, customer portal and back office share the same design and data.
- **Access by role:** customers see only their own orders, and the back office is for the team only.
- **Tested along the way:** automated tests cover the main order flow, and the design is checked on desktop and mobile.

The source code is in a private repository.

---

[← All projects](../README.md)
