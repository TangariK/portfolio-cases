# WhatsApp chatbot backend

**Code:** [TangariK/BackEnd-Chatbot](https://github.com/TangariK/BackEnd-Chatbot)

## Problem

Small venues (e.g. event sites) need WhatsApp replies that understand intent, keep conversation state, and know availability — without a human 24/7.

## What I built

Node backend that connects WhatsApp (Evolution API), stores clients/conversations in Supabase, and uses OpenAI for replies, intent, and optional audio transcription.

## Stack & decisions

- Env-driven secrets (OpenAI, Evolution, Supabase) — no keys in repo
- Conversation + availability schema designed for booking-style flows
- Health checks around WhatsApp connectivity

## What I'd improve next

Eval set for reply quality, rate limiting, and clearer separation between “sales bot” vs “ops bot” prompts.
