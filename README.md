# BaitWise live product demo

**Open the live demo:** <https://morgenfort.github.io/baitwise-demo/>

This public repository contains only the compiled BaitWise by MorgenFort frontend. It uses a
dedicated Supabase project with its browser-safe publishable key. No service-role or secret key
is shipped here.

## Included product modules

- Real multi-tenant authentication, invitations, member roles, suspension and audit history.
- Campaign creation, real recipients, server-side safe test-inbox delivery and signed tracking.
- English and Simplified Chinese staff interface.
- **Reports:** real participation metrics, filters, prior-period comparisons, observed-risk mix,
  trends, CSV exports and print/save-as-PDF layout.
- **Training academy:** owner/admin course studio for bilingual chapters, question bank, link/text
  materials, publication and assignment; learner My training with deadlines, attempts, server-side
  grading and feedback.
- **Content studio:** bilingual structured email templates and education landing pages with safe
  previews; published content can be selected for new campaigns and rendered by the server.
- **Email triage:** import validated Trigger-VT-1 reports, review cautious VT-based verdicts and
  record manual dispositions. No email body or attachment enters the platform.
- **Advanced capability grants:** owners/admins can grant or revoke training authoring, content
  authoring and triage review for individual non-owner members. Grants are additive, audited,
  enforced by both Edge Functions and PostgreSQL RLS, and cleared on role change.

The demo uses the safe in-app test-inbox transport. It records real simulation events and training
completion in Postgres; it does not send external email, SMS, or phone messages.

Demo account credentials are shared privately with the MorgenFort team and are not stored in this
public repository. Source and deployment documentation live in the private
`MorgenFort/baitwise-platform` repository.
