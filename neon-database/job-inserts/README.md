# Job insert scripts

One-off `INSERT INTO jobs` scripts, kept here as a record of what's been run
against the database — not schema migrations, and not run automatically by
anything. Each file is run by hand (e.g. via the Neon SQL editor or `psql`)
when a new job posting needs to go live, then kept here for history.

Naming: `<country-or-batch>_<short-description>.sql`, lowercase with
underscores. Add a new file per batch of postings rather than editing an
existing one, so this folder stays an accurate log of what was actually run
and when (check file history/dates for "when").
