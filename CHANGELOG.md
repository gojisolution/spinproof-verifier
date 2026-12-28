# Changelog

## 1.2.1 – 28 December 2026

- Wording only: a spin with a single team rule no longer says "1 rules". Every check is the same as in 1.2.0.

## 1.2.0 – 28 December 2026

- Teams can now have names, leaders and rules (`team_setup` in the proof record): who had to be together and who apart.
  Their fingerprint stands at the end of the draw statement, and a draw with rules is repeated and checked against them.
  Teams without any of this are checked exactly as before. An older copy reports a statement that does not match for
  these spins.
- New fixtures `v2-teams-rules.json` and `v2-teams-names.json` and new shared test vectors (`teams_rules`).

## 1.1.0 – 28 December 2026

- Linked wheels can now be three, four or five (`more` in the proof record): their fingerprints stand at the end of the
  draw statement and each is drawn with a seed of its own, `SHA-256(seed ":wheel3")` and so on. Proofs with two wheels
  are checked exactly as before. A version 1.0.0 copy reports a statement that does not match for these spins.
- New fixture `v2-linked-5.json` and new shared test vectors (`v2_more`).

## 1.0.0 – 22 November 2026

- Python and JavaScript verifiers with no dependencies, and a browser page for GitHub Pages.
- Lock v1, Lock v2 (draw statement + browser number), scheduled draws with drand quicknet, weighted draws,
  teams, elimination and linked wheels.
- Shared test vectors and complete proof fixtures in every mode, with tampering tests.
