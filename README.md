# PayPlan

PayPlan is a subscription planner: track your subscriptions, renewals, spending and budget in one place.

This repository holds the built website (the files GitHub Pages serves). It is made from the app's source with `bash web/build.sh <project folder>`.

- Accounts and data are saved in the browser on each device. Passwords are stored only as PBKDF2-SHA256 hashes, never as plain text.
- Gmail scanning arrives when the PayPlan server goes online.

Live at https://arsh-a-shaikh.github.io/
