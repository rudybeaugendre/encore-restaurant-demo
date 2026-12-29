# 💜 Encore

Restaurant ordering demo with a loyalty program. Not a real restaurant.

[Try the demo](https://encore-restaurant-demo.vercel.app)

## Context
Bootcamp exercise (Noé, Product Management & AI). Goal: take a loyalty feature from spec to production with Claude Code.

## Product rules
- €1 paid = 1 point
- 100 points = €5 off, once per order
- Points expire after 12 months without an order

## Product decisions
- One simple reward tier, so the rule fits in one line
- Gamification left for a later version

## How it was built
- Spec with user stories, acceptance criteria and edge cases
- Built with Claude Code, reviewed through a pull request
- 47 automated tests
- React, Vite, Vercel

## Run it locally
npm install
npm run dev

## Known limitations
- Refunding an order paid with points does not return the points spent
