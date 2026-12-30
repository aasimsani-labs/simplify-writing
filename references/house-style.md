# House style for comments, reviews and technical writing

These rules cover code comments, docstrings, code reviews, findings, audits,
verification notes, PR descriptions, docs and decision records. They apply in
STE-flavored mode. Strict mode for procedures, safety text and error messages
keeps the STE core rules unchanged.

Contractions are welcome in this style, unlike the STE core rule. When Vale's
STE100 rules flag a contraction in this kind of text, record it as an
intentional exception.

## Comment and docstring grammar: finite clauses only

Every comment sentence must be a **finite clause**: a grammatical subject plus a
finite verb that *asserts* the claim ("The loop iterates plain ids…", "This
endpoint never calls the payment provider."). The linguistic name for the banned
style is the **verbless fragment opener** (headlinese / topic–comment labeling):
a noun-phrase label followed by a colon or dash that makes the reader
reconstruct the missing sentence — "Mark-and-retain: …", "502, not 500 — …",
"Local only — …", "X on purpose: …", "X is the point: …".

- **Predication over labeling.** Convert the label into the sentence's subject
  or verb: "Mark-and-retain: rows stay" → "Rows are soft-deleted, never removed."
- **Hypotaxis over parataxis.** Attach the rationale with an explicit
  subordinating connective that names the relation — *because*, *so*, *so that*,
  *which is why* — instead of a colon/dash that leaves the relation implied.
- **Colons introduce enumerations only**, and only after a complete clause
  ("Liveness follows an allowlist:"). Never use a colon to weld two clauses —
  a comma plus a conjunction does that without the abrupt stop.
- **Name referents on first use**: "the 30-second debounce window", not
  "the window".
- Docstring first lines stay imperative per pydocstyle ("Serialize every
  mutation…") — the rule governs the explanatory sentences after them.
- **Human over formal, short over stacked.** One claim per sentence;
  contractions are welcome; never chain three clauses with
  because/and/so in a single sentence. "A broken drawer is just a broken
  drawer. If /status fails, that drawer shows a retry button and the rest
  of the page keeps working." beats a triple-clause construction that
  carries the same facts.
- **No nominalizations (zombie nouns).** Never compress an action into a
  participle-noun compound that leaves the sentence actorless: "a
  CSP-blocked modal fails silently" hides *the CSP blocks the popup*; "a
  failed exchange requires a fresh sign-in" hides *the token exchange
  fails* and *the user signs in again*. Restore characters as
  subjects and actions as verbs (Williams), and don't hand agentive verbs
  to inanimate metonyms ("the console holds the only evidence" → "the
  only clue is a violation in the browser console"). Two preferred
  shapes: fronted when/if-conditionals with real actors ("When the CSP
  blocks the popup, nothing visibly fails."), and cause-first paratactic
  declaratives that state the bare fact before its consequence ("Codes
  work once, so if the exchange fails, the user signs in
  again.").

## Review and report prose: same grammar, denser habits

These extend the finite-clause rules above to reviewer/report prose (code
reviews, findings, audits, verification notes), where dense shorthand creeps
in.

- **Unstack noun compounds.** Established two-word technical terms are fine
  (foreign key, partial index, unique constraint). Never stack three or more
  content words as premodifiers, and never coin a new compound for this
  document ("closed-booking range query", "trigger-written history", "dedup
  premise"). Unpack the pile so the buried action becomes a verb: "the query
  that reads closed bookings"; "history rows the trigger writes".
- **Define before you nickname.** Never coin a shorthand name ("the history
  twin", "the entities precedent", "the card") and trade on it. Use a
  nickname only after a sentence that defines it. Any "the X precedent" or
  "the X pattern" must name the actual file, commit, or symbol on first
  mention.
- **A missing safeguard is something nothing does.** Never write "no" + a
  capability noun ("no overlap prevention", "no erasure path", "no
  immutability guard"). Make "nothing" (or the code that should act) the
  subject and give it a verb: "nothing stops closed bookings from
  overlapping".
- **Evidence gets its own sentence.** Never wedge evidence or elaboration
  into the middle of a claim with parentheses or paired dashes. State the
  claim as a complete sentence, then give the evidence its own sentence.
  Parentheses may hold only a short identifier — a filename, line number, or
  id — never a clause with a verb.
- **Verification prose has a subject.** Never open an evidence line with a
  bare participle or a log-style verb ("Grepped the migrations for
  lock_timeout (no hits)"). Give the sentence a subject: "A grep of the
  migrations finds no lock_timeout".
- **Punch must inform.** Use an "X, not Y" contrast only when ruling out Y
  is itself part of the argument, and then give it its own sentence. Drop
  attitude-only punch ("with zero trace") in favor of the plain claim ("and
  leaves no trace").
- **Every affected site is its own line.** When a finding applies in more
  than one file or place, list each site as its own line item, never as a
  parenthetical ("(same omission at ...)").

## Technical writing: PR descriptions, docs, decision records

This is technical writing, and the register itself bans decoration. The
exact facts survive a rewrite, and everything else goes.

- **No metaphors. A name is not a metaphor.** Write the mechanism, never
  a figurative stand-in for it. A term is a name when it is bound to an
  identifier or is an established term of art — use those freely,
  because the reader must learn them to read the code.
  - "The importer treats the feed as gospel" → "The importer overwrites
    local rows with the feed's values."
  - "Old rows go to the graveyard" → "Old rows move to
    `orders_archive`."
  - "The two services play telephone" → "Service A forwards the payload
    to service B unparsed."
  - Fine as-is: "the dead-letter queue", "a tombstone record", "the
    cursor" — established terms of art, or the component's actual name.
- **A paragraph is a derivation.** Chain constraint → evidence →
  consequence with explicit markers (so, this means, therefore), and stop
  when the chain completes. "This means" may open a sentence when *this*
  points at the whole preceding sentence.
  - "The API has no changed-since filter. This means every sync reads
    the full data set, so a row that disappears from it is detectable
    and gets `deleted_at`-stamped."
  - "The webhook is best-effort, and a missed event is silent drift.
    This means webhooks can trigger a sync and never replace one."
  - The failure mode is three adjacent fact-sentences with no
    connectives, where the reader assembles the argument the writer
    skipped.
- **Reasons come briefly and together.** A hard constraint may stand
  alone. When several reasons genuinely support a decision, state them
  in one compact pass rather than a paragraph per reason. A decision
  record keeps the argument that survives circumstances changing.
  - "We poll instead of subscribing: the vendor exposes no webhooks, the
    data changes at most daily, and the poll is idempotent."
  - "The cache lives in the database, because a second store adds an
    invalidation problem and the table is already hot in memory."
  - The failure mode is a paragraph per reason, each restating the
    decision it defends.
- **Weld code tokens into the verb phrase.** Prose describing an
  operation the schema names carries the token — never a coined synonym
  the reader must map back to a column.
  - "the job retires the record" → "the job archives the record
    (`status = 'archived'`)".
  - "expired rows are purged nightly" → "the nightly job hard-deletes
    rows whose `expires_at` has passed."
- **Anchor in-house abstractions to a concrete instance on first use.**
  Standard vocabulary needs no anchor — nobody needs an example of a
  foreign key. A term the project coined does.
  - "an append-only ledger, like the payments journal table" — never a
    bare "an append-only ledger".
  - "a provenance stamp, like the source-account id the sync writes on
    every row".
  - "a shadow table, like the one the pricing service keeps beside
    `products`".
- **The final edit runs one test: a fact survives only if it changes the
  reader's model or their next action.** "The delete sweep runs only
  after the full read completes" survives, because the reader now knows
  a partial fetch cannot mass-delete. "The data set is small, so the
  full read is cheap" dies, because the reader does nothing differently
  for knowing it. When in doubt, a version-pinned detail usually
  survives — "verified on library X.Y" tells the next person an upgrade
  will not fix it.

## Provenance

The review and report rules were checked on 2026-08-31 against Fable, Opus
and Sonnet writer agents, with 8 samples per model. The share of clean samples
was 100%, 87.5% and 100%.
