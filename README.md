# MealPilot

MealPilot is an AI-assisted group meal planner. Describe a shared dinner request, compare restaurant options, and review one meal plan before taking any action.

## The problem
A group order mixes budgets, dietary needs, delivery time, and changing menus. A vague recommendation is not enough: people need to see the choices and the limits before committing.

## What I built
I built a flow that turns a dinner request into an editable brief, finds restaurants and menus through Swiggy, ranks options with clear criteria, and assembles a single-restaurant meal plan. Model output is limited to extracting the request; deterministic checks handle counts, budget, allergies, restaurant eligibility, and review gates.

## Stack
Next.js, TypeScript, Tailwind CSS, server-side Swiggy integration, and encrypted Redis sessions in production.

## Current status
The public release candidate supports planning and read-only discovery. Real cart changes, coupons, payment and order placement are not enabled in production.

## Visit
https://mealpilot-one.vercel.app/
