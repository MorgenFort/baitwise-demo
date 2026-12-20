# BaitWise live product demo

**Open the live demo:** <https://morgenfort.github.io/baitwise-demo/>

This public repository contains only the compiled frontend for the BaitWise by MorgenFort live
demo. The frontend talks to a dedicated Supabase project using its browser-safe publishable key.
All privileged operations run through authenticated Supabase Edge Functions; no service-role or
secret key is shipped here.

## Try the real product

The demo account credentials are provided privately to the MorgenFort team. They are not stored in
this public repository.

- Sign in as the demo owner to see the populated Northwind Logistics workspace, real campaign
  metrics, the safe test inbox, people management, and activity log.
- The workspace contains a running campaign launched by the server-side engine with real test-inbox
  deliveries and real open/click/report/training events stored in Postgres.
- A second invited analyst account and an unrelated outsider account were used to verify role
  access and cross-tenant denial.
- The safe test-inbox transport keeps simulated messages inside the product. No external email,
  SMS, or phone message is sent.

## Source

The source code and deployment documentation are in the private repository
`MorgenFort/baitwise-platform`. Rebuild with `pnpm build` and publish the resulting `dist/`
contents here after changes.
