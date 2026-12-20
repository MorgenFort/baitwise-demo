# BaitWise interactive demo

This repository contains only the public, static browser build of the BaitWise by MorgenFort
preview.

**Live demo:** <https://morgenfort.github.io/baitwise-demo/>

The demo is fully self-contained and runs on fictional data held in the browser tab. It does not
connect to Supabase, send email or text messages, or store participant input. Use **Reset demo**
in the preview banner to restore the original workspace.

The source code and live-mode architecture live in the private repository
`MorgenFort/baitwise-platform`. To update this demo, rebuild the private project with
`pnpm build` and publish the resulting static assets.
