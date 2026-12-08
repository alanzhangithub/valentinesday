# Email System Worktree

**Branch:** `feature/email`
**Parent doc:** See `/home/alanzhang/valentinesday/CLAUDE.md` for project overview

## Your Mission

Set up the email notification system for Meedobeedo using Resend.

## Key Files to Create

```
src/
├── lib/
│   └── email.ts           # Resend client + send helpers
├── emails/
│   ├── templates/
│   │   ├── wish-submitted.tsx    # New wish notification
│   │   ├── wish-granted.tsx      # Wish status update
│   │   ├── coupon-redeemed.tsx   # Coupon redemption alert
│   │   ├── reward-purchased.tsx  # Shop purchase confirmation
│   │   ├── miss-you.tsx          # "Beedo misses you" reminder
│   │   └── weekly-digest.tsx     # Weekly newsletter
│   └── index.ts           # Export all templates
├── app/
│   └── api/
│       └── email/
│           └── send/
│               └── route.ts   # API endpoint for sending emails
```

## Email Types

1. **Transactional:**
   - Wish submitted (notify admin)
   - Wish granted/denied (notify wisher)
   - Coupon redeemed (notify creator)
   - Reward purchased (confirmation)

2. **Engagement:**
   - "Beedo misses you" (3+ days no visit)
   - Weekly digest

## Copy Guidelines

Emails should feel personal and fun, not corporate:
- "Psst... someone made a wish to Mod"
- "Your wish has been granted!"
- "Beedo is getting lonely... it's been 3 days"
- Use Meedo/Beedo terminology

## Environment Variables

```env
RESEND_API_KEY=
EMAIL_FROM=noreply@yourdomain.com
ADMIN_EMAIL=        # Where admin notifications go
```

## Remember

- Use React Email for templates (comes with Resend)
- Keep emails simple and mobile-friendly
- Include Meedo/Beedo branding where possible
- Test with Resend's preview feature
