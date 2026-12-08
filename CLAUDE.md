# Database Worktree

**Branch:** `feature/database`
**Parent doc:** See `/home/alanzhang/valentinesday/CLAUDE.md` for project overview

## Your Mission

Set up the Supabase database schema and TypeScript types for all Meedobeedo features.

## Key Files to Create/Modify

```
src/
├── lib/
│   ├── schema.sql       # Full PostgreSQL schema
│   └── supabase.ts      # Supabase client helper
├── types/
│   └── database.ts      # TypeScript types for all models
```

## Database Design Principles

1. **Simple permissions** - It's just 2 users. Don't over-engineer RLS.
2. **Use enums** - `user_role` is always 'meedo' or 'beedo'
3. **Track everything** - `created_at`, `updated_at`, `created_by` on most tables
4. **Seed data** - Include default badges, sample headlines

## Tables to Create

- `users` - Linked to Google auth
- `photos` - Uploaded images
- `boards` - Sticker board canvases
- `events` - Calendar events with Google sync
- `wishes` - Wishing well requests
- `coupons` - Create/redeem coupons
- `shop_items` - Things to buy with coins
- `purchases` - Purchase history
- `user_balances` - Coin balances
- `badges` / `user_badges` - Achievement system
- `news_headlines` - Breaking news ticker
- `countdowns` - Important date countdowns
- `food_options` - Restaurant picker options

## Remember

- Full schema in design doc: `docs/plans/2026-02-01-meedobeedo-v2-design.md`
- Keep queries simple - no complex joins needed for 2 users
- Include helpful indexes for common queries
