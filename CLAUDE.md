# CLAUDE.md: Family Coach

> **Read `~/app-kit/APPS.md` first** (on the owner's Mac): how the apps connect, one session per app, the `todo.json` contract for the Today hub, privacy and token rules. Update it if this change alters how apps connect.

A private parenting-coach PWA. **Purpose since v25 (12 Dec 2026): habits the kids keep for themselves, more than screen
minutes.** A habit = a cue + one action; one is built at a time (Plan, Habits) and counts as held after `HOLD_WEEKS` (3) weeks
of "most days" in the Sunday check-in. Screen time is optional in the check-in (holiday minutes are not a fair test), and
budget tripwires no longer fire. The check-in runs every week with no end date.
**v26 (12 Dec 2026):** the screen-time cut items carry `park: true` and are hidden unless `settings.taper` is set (no UI;
turn on in a release if the term rules bring the budget back); daily one-tap moments removed; commitments folded into
Habits (a habit may have `who` = a kid id; one 'building' per person); the Sunday talk with the partner IS the check-in
(one 'What we agreed' box = `reviews[w].decision`); reading words and mistake chats sit behind a 'Tools' link.
The GitHub backup also carries `todo` (open checklist items: n, t, when + start/go/weeks) for the Today hub, which reads
it read-only with its own token; a new BUILD marks the data dirty once so the list refreshes. Earlier shape: optional one-tap moments on Today (win, meltdown, rule slipped) plus up to 3 checklist
items due now, a 5-minute Sunday check-in that feeds pre-agreed tripwires and a weekly Progress view (v20, 5 Dec 2026:
the 20-input daily log was dropped because it was not being used), the 6-week taper plan, and in-the-moment scripts. Single-file vanilla
HTML/CSS/JS (`index.html`) + `sw.js` + `manifest.json` + icons. No build step, no dependencies.

## Privacy: this repo is PUBLIC (GitHub Pages on a free plan)
- **Never put the family's names, school, notes or any logged data in this repo.** Plan content uses
  generic wording ("your daughter", "Son"/"Daughter" defaults, renamed on the phone).
- The log lives in the phone's localStorage (`fc_data`). Automatic backup goes to a **separate private
  repo** via a fine-grained token kept only in `fc_gh` (never in backup files).
- On iOS, deleting the home-screen icon deletes the log. Never advise a reinstall without
  backup → restore → verify.

## Conventions
1. **Bump both markers on every release:** `const BUILD = 'vN'` in `index.html` and `const CACHE = 'fc-vN'`
   in `sw.js`.
2. **Parse-check after every edit:**
   `node -e "const fs=require('fs');new Function(fs.readFileSync('index.html','utf8').match(/<script>([\s\S]*)<\/script>/)[1]);console.log('parse OK')"`
   Any extra `<script>` tag must carry an attribute so this regex still finds the app code.
3. **Preview at phone width before shipping** (`python3 -m http.server 8765`), and seed test data via
   localStorage. Clear it afterwards.
4. **Data shape is append-friendly:** `days[YYYY-MM-DD] = {rules:{meals,charge,bed,adults}, kids:{<id>:{screen(min), short(min), pack, melt, win}}}`;
   `checks[itemId] = date`; `custom[week] = [{id,t}]`; `targets[week] = {budget, short}` (minutes);
   `reviews[week] = {worked, slipped, change, decision, at, rules, adults ('most'|'some'|'rarely'),
   kids:{<id>:{screen, short (avg min a day, from ScreenCoach weekly), pack (0-5), own (0-5), commit, win, next, happened,
   planN (items planned, 0-5), planDone (0-planN), planLvl (1 List, 2 Place, 3 Time, 4 Check; v23, `PLAN_KIDS` only)}}}`.
   From v20 the Sunday check-in is the source of weekly figures; `wkData(n)` falls back to old daily `days` logs.
   Daily `days[..].kids[id]` now only gets `win` (text), `melt` and `slip` (tap counts).
   `habits = [{id, t, cue, s ('held'|'building'|'idea'|'gone'), from, upd}]` (v25; defaults in `HABIT_DEFAULTS`; at most one
   'building'; never delete, set 'gone' so a restore does not bring it back; merge by id, newer `upd` wins).
   `reviews[week].habits = {<habitId>: 'most'|'some'|'rarely'}` (v25) is the main measure; `reviews[week].rules` is the
   pre-v25 overall rating, still read as a fallback.
   `commits[<kidId>|'us'] = [{t, from}]` is a history (latest `from` <= date applies; `t:''` ends it);
   the daily tick is `kids[id].commit` / `rules.us`.
   `words[<kidId>][<word>] = {s:'new'|'shaky'|'known', at, first}` (reading-word tracker, Chinese and English told apart by script, English lowercased; filled by pasting an
   `FC-WORDS <kidId> <date>` block; merge keeps the newer `at` per word).
   `chats = [{id, kid, subject, q, steps[4], wrong (1-4, 0 = all right), out:['A'..'H'], notes, at, upd}]`: occasional
   mistake chats, never part of the daily log. Outcome codes A misread axis, B opposites trap, C rushing, D scale slip,
   E no running total, F memory over data, G concept gap, H other: never renumber. Merge by id, newer `upd` wins. Checklist item ids are progress keys:
   never rename or reuse them.
5. **Merge never drops data:** restore and GitHub sync use `mergeIn` (phone wins per field, missing
   fields filled). Keep it that way.
6. Colours are CSS tokens with a dark-mode override; never hard-code colours in markup.
7. **Frame (v29, 24 Dec 2026):** shared App Kit frame (`~/app-kit/DESIGN.md`, Layout shell): icon-and-word tab bar, scrolling header with the app name on the first tab and the tab name elsewhere, More page in the shared order and words, a Theme switch (`fc_theme`, phone only). `render()` writes the header for every tab. The File path field shows only if a non-default path is saved.

## Where the content comes from
The family handoff note kept outside this repo (screen-time plan and parenting advice sections).
