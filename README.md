# Query Panic -- A SQL Learning Game

### Overview
You are the Database Administrator Intern for Fernway Supply Co., a company circling the drain, and every few minutes your "mentors" panic and ping you for data. Snap SQL blocks together into a working query, run it against a real (Embedded SQLite) database, and match the expected result table before the timer hits zero! It's a short arcade puzzle game where the puzzles are real SQL. Each night teaches one new clause, and by the last shift your writing JOIN + GROUP BY + HAVING queries under pressure.

## Core Loop
1) At the start of the night, your mentors teach you a new clause. This allows you to take on more tasks as an intern.
2) Tickets start to arrive. A request pops up into the inbox in plain english, and a countdown starts (60-180s based on difficulty).
3) Inspect the schema and the expected output preview: the header and the first 3 rows of the target result.
4) Assemble the query using drag-and-drop clause blocks, then fill in each block's slots with their respective details: columns, operators, and aggregates.
5) Run the assembled SQL against the SQLite. The resulting table appears next to the expected table, with a comparison of what is missing or extra.
6) Resolve the ticket before the timer ends clears the ticket from the board and a score and time bonus. A mismatch lets the player try again and rerun, anbd a timeout counts as a failed ticket. After 3 strikes, the shift ends!
7) After 5 tickets, the summary screen shows stars (1-3), unlocks the next night and adds some dialogue from the boss to let you in on the company lore.

## Functional Requirements
- FR-1 The game shall support exactly 7 clause blocks: SELECT, FROM, WHERE, INNER JOIN … ON, GROUP BY, HAVING, ORDER BY. SELECT and FROM form the fixed frame, so the player learns 5 new clauses. No other SQL keywords appear as blocks.
- FR-2 The query rail shall accept blocks only in canonical SQL order (SELECT, FROM, JOIN, WHERE, GROUP BY, HAVING, ORDER BY). A block dropped out of order snaps into its correct slot.
- FR-3 Each block shall expose typed slots that accept only valid chips. For example, the WHERE slot takes column op value, and the HAVING slot takes aggregate(column) op value.
- FR-4 The chip palette for each puzzle shall come from that puzzle's data file. The player cannot type free-form text, except for numeric and date literals, which are entered through a validated input.
- FR-5 The query builder shall generate the SQL string deterministically from the blocks, and the generated SQL shall be visible in a read-only "SQL preview" pane.
- FR-6 Pressing Run shall execute the query against an in-memory SQLite database that is freshly loaded for each puzzle. The result (or a SQLite error message) shall appear within 200 ms.
- FR-7 The result checker shall compare the player's result to the result of the puzzle's reference query. The comparison shall be order-insensitive (as a multiset) unless the puzzle sets orderMatters: true. Column names shall be ignored, but column count and position shall be checked.
- FR-8 The diff view shall highlight rows that are in both results (green), missing from the player's result (red) and extra in the player's result (yellow).
- FR-9 Each ticket shall have a countdown timer. A failed run shall subtract 5 s, and reaching 0 s shall mark the ticket failed and add a strike.
- FR-10 A shift shall end after 5 tickets or 3 strikes, whichever comes first.
- FR-11 Stars shall be awarded as follows: 3 stars for 0 strikes and more than 40% of total time remaining, 2 stars for 0-1 strikes, 1 star for completing the shift.
- FR-12 Night N+1 shall unlock when Night N is completed with at least 1 star.
- FR-13 Progress (stars and best score per night, plus settings) shall persist between sessions and survive a browser refresh.
- FR-14 A hint button shall reveal the required clause set ("You'll need: GROUP BY, HAVING"). Using it shall cost 20% of the ticket's score.
- FR-15 Every puzzle's reference query shall pass an automated test: it must return at least 1 row, and it must be solvable using only the chips in that puzzle's palette.

## Features
### MVP
- Block query builder: drag-and-drop clause blocks with typed slots, a live SQL preview, and a delete button (x) on each block.
- Embedded SQLite execution: sql.js runs the real query. There is no custom evaluator.
- Result diff: expected and actual tables shown side by side, with row-level coloring and a "3/7 rows correct" counter.
- Timer + strikes: a per-ticket countdown, run penalties, and 3 strikes per shift.
- 5 nights × 5 tickets plus a 3-ticket tutorial: a linear unlock with star ratings.
- Schema panel: a collapsible list of tables with column types and sample rows.
- Save/load: progress is stored in localStorage.
- Hint button: reveals which clauses are required.

### Stretch
- Endless "Panic Mode": randomly ordered tickets from the full pool, with a shrinking timer, a high score and no strikes reset.
- Hidden verification dataset: queries also run against a second, perturbed DB, so a hardcoded WHERE id IN (3,7) fails.
- Story emails: short messages between nights from the CEO and coworkers, about 2-3 lines each.
- Keyboard-only building: Tab cycles through slots, and arrow keys choose a chip.
- Expert toggle: the player types raw SQL instead of using blocks. It reuses the same checker.
- LIMIT and LEFT JOIN blocks: add these only if everything else is finished.

## Content Plan
### Dataset
| Table | Rows | Key columns |
|---|---|---|
| customers | 40 | id, name, city, signup_date |
| orders | 160 | id, customer_id, order_date (Jan-Jun 2026), total |
| order_items | 400 | order_id, product_id, qty |
| products | 25 | id, name, category, price |
| employees | 12 | id, name, dept, salary, manager_id |

## UI / screens
 
1. **Title:** the logo, Continue / Night Select / Settings, and a blinking cursor motif.
2. **Night Select:** 6 cards (Tutorial plus Nights 1-5) showing a lock icon, stars and best score.
3. **Main game screen (three columns):**
   - *Left (25%):* the ticket card (requester avatar and prompt), the timer bar, strike pips and the Hint button, with the schema panel underneath.
   - *Center (45%):* the block palette (clause blocks) at the top, the vertical query rail in the middle, the chip palette at the bottom, and the read-only SQL preview below the rail.
   - *Right (30%):* the expected output (header and 3 rows) on top, the player result and diff below it, and a large **RUN** button (also bound to Ctrl+Enter).
4. **Ticket result overlay:** "CLEARED" or "FAILED", points, time bonus, and the reference query shown after a fail.
5. **Shift summary:** tickets cleared, stars, total score, a story line, and Next / Retry.
6. **Settings:** volume sliders, timer multiplier (1.0 / 1.5 / off as an accessibility option), high-contrast diff colors and font size.

## Technical architecture
 
**Recommended: TypeScript + Vite + React, with sql.js (SQLite compiled to WASM).** The game is mostly UI panels and tables, which DOM and CSS handle better than a game engine. sql.js gives real SQLite semantics with zero evaluator code. The build deploys to GitHub Pages as a clickable portfolio link, which matters for internship recruiters. Drag-and-drop uses `@dnd-kit/core`.

**Data model (TS types):**
```ts
type ClauseKind = 'SELECT'|'FROM'|'JOIN'|'WHERE'|'GROUP_BY'|'HAVING'|'ORDER_BY';
interface Block { kind: ClauseKind; slots: Chip[][]; }
interface Chip { type: 'column'|'op'|'literal'|'agg'|'table'|'dir'; value: string; }
interface Puzzle { id: string; night: number; prompt: string; referenceSql: string;
  orderMatters: boolean; timerSec: number; palette: Palette; requiredClauses: ClauseKind[]; hint: string; }
interface SaveData { version: 1; nights: Record<number,{stars:0|1|2|3; best:number}>; settings: Settings; }
```