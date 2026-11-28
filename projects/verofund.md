# VeroFund

> A marketplace that protects payments between property owners and contractors.

A project by Obada Altarazi. Page: https://obadatarazi.github.io/projects/verofund

- Company: CupCoding
- Year: 2026
- Where: United States
- Role of Obada Altarazi: Founder and team lead
- Client: Dash Marketing

## The need

Paying a contractor all at once is risky for the owner, and working without guaranteed money is risky for the contractor. VeroFund ties each payment to a stage of the work.

## What was built

- **One portal, two sides:** Owners publish projects and contractors send offers, then both follow milestones, chat and receive notifications.
- **Guided onboarding:** Contractors get a checklist on first sign-in and a tour of each page, so a complex dashboard is easier to learn.
- **Admin and mediation:** Users, projects, payments, escrow, disputes and mediators, with permissions and an audit log.
- **Payment logic:** Fund, deliver, accept, release: a Laravel API drives each stage through Stripe and produces the statement of work as a PDF.

The hardest part was connecting Stripe to the escrow rules: releasing funds, handling disputes and covering every state a payment can be in.

## Built with

React, TypeScript, Laravel, Stripe, Firebase notifications.

## Links

- [Visit verofund.io](https://verofund.io/)
