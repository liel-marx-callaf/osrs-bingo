# osrs-bingo v2 — event types (discussion doc, not implemented yet)

Started 2026-07-28, prompted by a downloaded prototype (`~/Downloads/index.html`, a standalone "Battleship Bingo" board — hardcoded tile list, seeded shuffle, `window.storage` stub that isn't a real browser API and won't persist as-is). This doc exists so the discussion doesn't just live in chat.

## Deferred: participant-unit refactor (Team vs Clan)

While scoping battleship, a bigger question came up: should v2's participant unit generalize from **Clan** (persistent, real-world, brings its own admin/password) to a more general **Team** (either a linked Clan, or an ad-hoc team an event's Admin creates directly, no separate trust needed)? This would also cover Liel's "inner clan events" idea — creating freely-managed teams *within* one clan for intra-clan competitions, without needing a separate trusted admin per team.

**Explicitly parked for a later conversation.** Not forgotten — just out of scope for the battleship work below. When picked back up, note that it touches nearly everything currently keyed on `clan_id` (`tiles`, `tile_progress`, RLS policies, `clan_totals()`, the Dev act-as-clan feature) — a real schema migration, not a bolt-on.

## Current direction: event types, battleship first

Scope for now, confirmed with Liel:
- Add an `event_type` on the existing `events` entity: `classic` | `battleship` (default `classic`, nothing existing breaks).
- Battleship stays on the **existing Clan model** — an event between exactly 2 Clans (no Team generalization needed yet; battleship just requires an event to have exactly 2 clans instead of N).
- The downloaded HTML is a **visual/mechanical reference only** (board grid CSS, hit-mark SVG, parchment styling) — not a code base to port. Its flat hardcoded array + `window.storage` stub don't fit the Supabase/RLS architecture at all.
- Liel also wants a **tile bank** buildable/reusable for battleship (parallels the existing item bank) rather than battleship tiles being one-off per event.

## Todo list

**Event type plumbing**
- [ ] Add `event_type` column to `events` (default `classic`).
- [ ] Dev's "create event" UI gets a type picker; battleship events require picking/assigning exactly 2 clans (today's model allows N clans per event — needs a validation or DB constraint for battleship specifically).
- [ ] `login.js`/`admin.js` branch on `event_type` to pick which board renderer loads (classic tile-grid vs. battleship grid).

**Battleship schema (additive, doesn't touch existing `tiles`/`tile_progress`)**
- [ ] `ship_placements` table: per-clan, per-event, ship id/type, occupied cells.
- [ ] RLS: a clan can write/read its own placement rows; can only read the *other* clan's rows through a derived "hits so far" view, never raw placements.
- [ ] `ship_attacks` (or similar log): coordinate called, hit/miss result, timestamp, which clan called it.
- [ ] **Open design fork, not yet decided**: is the battleship grid the *same* bingo tile board (ships sit on top of tiles; hitting a ship cell also requires completing that bingo tile) or a separate abstract grid decoupled from tiles entirely? This determines whether `ship_placements` references `tiles.id` or just raw coordinates — needs deciding before schema is written.

**Tile bank for battleship**
- [ ] Scope out what a reusable "battleship tile bank" looks like — parallel to the existing item bank (Dev-curated, reusable across events) rather than each battleship event's tiles being hand-typed fresh.
- [ ] Decide relationship to the existing Google-Sheet-sourced difficulty-sorted tile list mentioned for the one-off version — does the bank replace that, or does the bank get seeded from it?

**Captain role**
- [ ] Minimal version: reuse the existing `admin` role, gate ship-placement actions behind a "captain" flag rather than a new role tier — additive to Dev⊇Admin⊇Player, not a restructure.

**UI, using the downloaded HTML as reference**
- [ ] Adapt its board grid CSS, hit-mark SVG, and parchment/OSRS styling into v2's `style.css` (or a battleship-specific stylesheet) — visual reference only, not its JS logic.
- [ ] Placement phase UI (captain only, locks once the event starts).
- [ ] Attack/reveal UI (opposing clan calls coordinates, sees hit/miss result).

## Still open

- Ships-on-tiles vs. separate grid (see above) — blocks schema work.
- Tile bank vs. Sheet-sourced list relationship (see above).
- Team/Clan participant-unit refactor — deferred to a later conversation, may end up affecting how battleship's "exactly 2 clans" requirement is eventually expressed.
