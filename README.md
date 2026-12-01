# 36 AI Agents — Marketing Team

Responsive React + Vite reconstruction based on the uploaded 50.4-second screen recording.

## What is visible in the source video
- Header: "36 AI AGENTS run your marketing team"; a manager agent coordinates the system.
- Four departments shown: Research & Content (10), Inventory (9), Support & Ads (12), Finance (4). These displayed subtotals add to 35; the separate manager agent makes the 36th.
- Store storefront and Steel Bottle product priced at $49.
- Research/content: Comment Reader, Question Finder, Trend Watcher, Review Miner, Hook Writer, Video Writer, Video Editor, Email Writer, Subject Tester, Morning Page.
- Inventory: Stock Checker, Sales Forecast, Reorder Planner, Supplier Emailer, Restock Alert, Returns Logger, Price Watcher, Bundle Planner, Order Helper.
- Support & Ads: Comment Replier, DM Replier, Link Sender, FAQ Updater, Review Replier, Order Counter, Ad Spend, plus other visible team slots.
- Finance: Margin Check, Daily Close, Profit Tracker, Cashflow Watch.
- Daily flow: research customer comments, create content, approve a morning page, check stock, email supplier, answer DMs/comments, draft Meta ad, check unit margin, close daily finance.
- Visible sample values: 41 people ask "worth it?", inventory levels per SKU, $120 daily ad budget, $49 price, $24 product cost, $11 ad+shipping, $14 profit/order, 19 orders and $931 sales at day close.

## Run locally
Node.js 18+ required.
```bash
npm install
npm run dev
```
Open the Vite URL (normally http://localhost:5173).

## Build
```bash
npm run build
npm run preview
```

## Demo interactions implemented
- Navigate between store, agents, research, tasks, inventory, supplier, support, ads, profit and finance screens.
- Add product to cart (updates demo order/sales counters).
- Search inventory and adjust demo stock count.
- Select an agent and pause/resume the agent group.
- Choose a content hook and approve it.
- Reply to customer questions using a local demo response.
- Edit ad copy and approve the campaign.
- Day-flow navigation through the screens.

## Fidelity and limitations
This is a screen-based reconstruction, not the original source-code extraction. The recording shows UI and narrated workflow but not original source files, API schemas, prompts, database, authentication, credentials or provider setup. Product images, customer identities and some text are approximated. All data and actions are local demo state. Shopify, Gmail, TikTok, Instagram, Meta Ads, supplier email and AI-agent execution are not live integrations.
