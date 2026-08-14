# Project: Convex + React App

## Stack
- **Frontend:** React + TypeScript (Vite)
- **Backend:** Convex (cloud deployment, EU West 1)

## Convex Cloud Deployment
- **Cloud URL:** `https://greedy-iguana-161.eu-west-1.convex.cloud`
- **HTTP Actions URL:** `https://greedy-iguana-161.eu-west-1.convex.site`

## Conventions
- Backend functions live in `convex/` directory (queries, mutations, actions)
- Use Convex's reactive queries for real-time data in React components
- Schema is defined in `convex/schema.ts`
- Cloud URL is hardcoded in `src/main.tsx` (no env vars)
- Use the `convex:convex-expert` agent for any Convex backend code

## Running
- Terminal 1: `npx convex dev` (syncs convex/ functions to cloud)
- Terminal 2: `npm run dev` (runs React frontend on localhost)

## Status
- App purpose: TBD (to be determined during upcoming tech chat)
