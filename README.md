# PulseGuard

Behavioral biometrics for secure mobile wallet transfers in Bangladesh. Team PulseGuard's Phase 1 project aligns with UN SDG 8, target 8.10.

## Run the demo

Open `index.html` in a browser. No installation or backend is required.

1. Tap the practice amount **2450** using the onscreen keypad and swipe horizontally to confirm.
2. Save three enrollment samples.
3. Repeat the interaction and select **Evaluate transfer**. The demo reports simulated approval or extra verification required.
4. Reset enrollment to start over.

## What the demo measures

The browser records tap duration, inter-tap gaps, and horizontal swipe speed. It averages the enrollment samples and compares later interactions against that baseline using normalized deviations. The fixed cutoff is illustrative and has not been validated. Enrollment is held in memory and cleared on reload.

The prototype uses a fixed practice amount and supports touch or mouse. It does not implement real account verification, payment processing, storage, pressure scoring, or a trained production model. Never enter a real PIN. The planned evaluation compares PIN-only and PIN-plus-behavior decisions using consenting volunteers and simulated transfers on the same phone.

## Deploy

This is a static page with no build step. Serve the repository root using GitHub Pages or another static host.
