---
description: Audit a Postgres database for time bombs (ID and transaction ID exhaustion, index problems, missing primary keys)
argument-hint: "[a file with the query output, or a postgres url with no password]"
---
Run the BVL audit and explain the result.

1. If $ARGUMENTS is a file path, run `npx --yes bvl-audit@0.1.0-alpha.3 --input "$ARGUMENTS" --format markdown`.
2. Otherwise, if $ARGUMENTS is a postgres:// or postgresql:// URL with no password in it, run
   `npx --yes bvl-audit@0.1.0-alpha.3 --url "<that URL>" --format markdown`; psql takes the password from ~/.pgpass or PGPASSWORD.
   If the URL holds a password (user:password@ or ?password=), do not run it and never repeat it: ask the user to set
   DATABASE_URL in their own shell, start Claude Code again from that shell and run /bvl:audit with no argument.
   If $ARGUMENTS is empty and DATABASE_URL is set, run `npx --yes bvl-audit@0.1.0-alpha.3 --format markdown` with no `--url`: the
   CLI reads DATABASE_URL itself. Never expand, echo or print DATABASE_URL.
3. If psql is missing or there is no URL, show the user `npx --yes bvl-audit@0.1.0-alpha.3 --print-query`, ask them to run it in
   their SQL client and save the output to a file, then run step 1 with that file.
4. Explain the findings in order: Act now, Plan, Risk, Waste. For each, say what breaks, the fix SQL from the output,
   and when a fix_link is present, that https://bvl.dev page shows how Migration check rates that change.
5. Do not run any fix yourself. Do not run DDL on the database.
