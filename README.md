# AlgoGains marketing site

Static site served at https://algogains.ai.

## Workflow
1. Branch from `main`, edit, open a Pull Request.
2. @Vaikunth87 reviews and approves — merges to `main` deploy automatically to production.

Direct pushes to `main` are blocked. The deploy pipeline can only write the
website directory on the server — application code lives elsewhere.
