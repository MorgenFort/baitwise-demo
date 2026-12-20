# BaitWise live product demo

**Open the live demo:** <https://morgenfort.github.io/baitwise-demo/>

This public repository contains only the compiled frontend for the BaitWise by MorgenFort live
demo. The frontend uses a dedicated Supabase project through its browser-safe publishable key.
All privileged operations run in authenticated Supabase Edge Functions; no server secret is
shipped here.

The interface supports **English and Simplified Chinese**. Use the language switch on the sign-in
screen or at the top of the workspace. Demo account credentials are shared privately with the
MorgenFort team and are not stored in this public repository.

The workspace uses the safe in-app test-inbox transport. It records real simulation events and
training completion in Postgres, but sends no external email, SMS, or phone messages.

The **Reports** page calculates executive and training metrics from those real tenant-scoped
rows. It includes date/department/campaign filters, previous-period comparisons, monthly trends,
an explicitly documented observed-risk heuristic, and CSV exports. It does not use prototype
synthetic data for live results.

Source and deployment documentation live in the private `MorgenFort/baitwise-platform` repository.
