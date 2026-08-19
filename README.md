# Smart Home Energy Management System — Backend

Backend service for a Smart Home Energy Management System (SHEMS), built as a Bachelor's thesis capstone project. Receives real-time energy data from an ESP32-based hardware sensor, stores and processes it, and exposes it through a Telegram bot with AI-powered analytics.

## Stack
- Node.js + Express
- MongoDB Atlas
- Telegram Bot API
- Groq / LLaMA 3.1 for AI-driven usage analytics
- Deployed on Render.com

## Features
- Ingests real-time power readings from an ESP32 + ACS712 current sensor
- Interval-based delta aggregation (handles device reboots without losing data)
- Telegram bot interface for querying energy usage and getting AI-generated insights
- Seed script for local development/testing

## Project structure

models/ Mongoose schemas
server.js Express app entry point
seed.js Database seeding script
telegram.js Telegram bot setup
telegramBot.js Bot command handlers


## Setup
1. `npm install`
2. Create a `.env` file with:

MONGODB_URI=your_mongodb_atlas_uri
TELEGRAM_BOT_TOKEN=your_bot_token
GROQ_API_KEY=your_groq_api_key

3. `node server.js`

## Related
- Frontend: [smart-home-frontend](https://github.com/RobertBlazeski/smart-home-frontend)

## Status
Built as a university thesis project. The hosted instance is not currently active — clone and run locally to try it out.
