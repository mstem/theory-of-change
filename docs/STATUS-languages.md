# Status: adding European page languages (started 2026-10-19)

Matt approved on 2026-10-19: first batch es, fr, de, it, nl, pl. Register es usted, fr vous, de Sie, it Lei, nl je, pl impersonal. Gender neutral where possible, else alternate feminine and masculine; no gender star or dot forms. Region is the European country's variant. One PR per language. Second batch later: ro, el, cs, hu, sv, uk, tr. Arabic waits for a named native reviewer.

Method is the project skill `.claude/skills/checking-translations/SKILL.md` (committed c41e7c6).

## Where the work is

Drafts live outside the repo, in the session scratchpad, which does not survive the session: `/private/tmp/claude-501/-Users-home-Projects-theory-of-change/1760cfe1-d7b2-4b92-b725-8e6fa2eb02c5/scratchpad/lang/<code>/` holds `<code>.json`, `<code>.suggestions.json`, `headlines.txt` (drafter) and `blind.txt` (blind second translation). If the session is gone, those files may be gone too; restart from the skill.

## Progress

- [x] Portuguese suggestions shipped (PR #33)
- [x] Skill written and tested (baseline, green)
- [x] Drafts and blind translations for es fr de it nl pl
- [x] Compare, usage search, headline check per language (19:00). Disputed lines: es 33, fr 28, de 11, it 41, nl 12, pl 64. Review files copied to Chrome Downloads as theory-of-change-review-<code>.csv
- [x] Matt accepted all five recommendations (19:00): drafter's pick on wording disputes, the six headlines, accept place-article errors for now, standard imperative buttons in it/pl, each country's own LGBT term
- [x] Shared changes per language: `lib/languages.js` OUTPUT_LANGUAGES name with country variant and ANALYSIS_REGISTER line; `public/app.js` displayLocale if needed; route test for the first suggestion
- [x] Render check at desktop and 375px (found and fixed footer picker overflow and gap before '?', PR #34)
- [x] One PR per language: es #35, fr #36, de #37, it #38, nl #39, pl #40. Deploy queued 19:10
- [x] Verified on production 19:08: all seven translated pages, their suggestions, 7 picker links each, Accept-Language de-DE es-MX fr-BE nl-BE pl it

## Follow-ups not started

- Country articles in the place hint (German 'in der Schweiz', French 'aux États-Unis', Italian 'a' before cities, Portuguese 'nos Estados Unidos')
- Footer separator dot left hanging when the picker wraps on phones
- Second batch: ro, el, cs, hu, sv, uk, tr
- Native-speaker review of the six files in Chrome Downloads (theory-of-change-review-<code>.csv)
