# PR Response Doc — CineLog Watchlist Feature

This document responds to the six review comments left by @dev-lead on the
watchlist PR, records the reasoning behind each change, and documents the two
design decisions the review asked me to make explicit.

---

## Comment 1 — Rename `save_to_watchlist()` → `add_to_watchlist()`

**What I did:**
Renamed `save_to_watchlist()` to `add_to_watchlist()` in
`services/watchlist_service.py` so the function follows the project's
`verb_to_noun` convention, matching `add_to_collection()` in
`services/collection_service.py`. I then updated the one call site in
`routes/watchlist/watchlist.py` (both the import and the call inside
`add_film()`).

**How I verified:**
I searched the whole project for `save_to_watchlist` (project-wide grep) and
confirmed zero remaining references after the rename. I also ran the full
test suite (`pytest tests/ -v`) to confirm nothing broke on the import change.

---

## Comment 2 — Deduplication

**What I did:**
Added a duplicate check to `add_to_watchlist()` that mirrors the pattern in
`add_to_collection()`: after confirming the film exists, I query for an
existing `WatchlistEntry` with the same `(user_id, film_id)` and, if one is
found, raise a new `AlreadyInWatchlistError` instead of silently inserting a
second row. I also wired the watchlist route to translate that exception into
an HTTP `409 Conflict`, matching how the collection route handles
`AlreadyInCollectionError`.

**How I verified:**
I read `add_to_collection()` first to confirm the pattern: it checks
`CollectionEntry.query.filter_by(user_id=..., film_id=...).first()` and raises
`AlreadyInCollectionError` on a hit. I copied that shape. I then wrote a test
(`test_add_to_watchlist_duplicate_raises`) that adds the same film twice,
asserts `AlreadyInWatchlistError` is raised on the second call, and asserts the
row count is exactly 1. All tests pass.

---

## Comment 3 — Missing test (nonexistent film)

**What I did:**
Created `tests/test_watchlist.py` and, following the fixture and assertion
structure of `test_add_to_collection_nonexistent_film_raises` in
`tests/test_collection.py`, wrote `test_add_to_watchlist_nonexistent_film_raises`.
It reuses the same `app`, `sample_user`, and `sample_film` fixture pattern and
asserts that adding a `film_id` that isn't in the database raises
`FilmNotFoundError` (not a raw DB integrity error).

**How I verified:**
I modeled the test directly on the collection test — same in-memory SQLite
fixture, same `pytest.raises` assertion. After the UUID rebase (Comment 6) the
fake id is a UUID string `"00000000-0000-0000-0000-000000000000"`, matching the
collection test. Ran `pytest tests/test_watchlist.py -v` — passes.

---

## Comment 4 — Default visibility (`public=True`)

**My position:**
Keep the `public=True` default, and add an explicit `public` parameter to
`add_to_watchlist()` so callers can opt out per entry.

**Reasoning:**
CineLog is described as a *community* film-tracking app. A watchlist is
aspirational — it's the list of films a user *wants* to watch, not a record of
what they've actually watched (that's the collection). Aspirational
"want-to-watch" signals are low-sensitivity and are exactly the kind of data
that makes a community app valuable: friends see what you're excited about,
which drives recommendations and discovery. Defaulting these public means the
social features of CineLog work out of the box rather than requiring every user
to flip a switch before anyone can see anything. Notably, the *collection*
(watched history, with ratings) has no `public` field at all — so the watchlist
is the deliberately social surface, which reinforces public-by-default here.

**Tradeoff acknowledged:**
Public-by-default is a privacy decision made *for* the user rather than *by*
them, and some users reasonably consider even a want-to-watch list personal.
The privacy-respecting default is opt-in sharing (private by default). I'm
accepting a weaker privacy default in exchange for stronger out-of-the-box
discovery — but I mitigated the tradeoff by adding the explicit `public`
parameter (see stretch work below), so a privacy-conscious caller can pass
`public=False` at creation time without any schema change. If CineLog later
adds account-level privacy expectations (e.g. a global "private by default"
account setting), this default should be revisited.

---

## Comment 5 — Sort order (alphabetical vs. date-added)

**My position:**
Adopt the maintainer's preference — sort the watchlist by `date_added`
descending (newest first). Implemented in `get_watchlist()` by changing
`order_by(Film.title.asc())` to `order_by(WatchlistEntry.date_added.desc())`.

**Reasoning / engagement with reviewer's point:**
I agree with the maintainer's recency argument, and there's a second,
CineLog-specific reason that makes this more than a preference call:
**consistency with the existing codebase.** `get_collection()` already sorts by
`CollectionEntry.date_added.desc()` ("newest first") — its route docstring even
advertises "sorted newest-first." Leaving the watchlist alphabetical would mean
the app's two nearly-identical list surfaces sort by different rules, which is a
surprise for both users and future contributors. Matching the collection's
ordering makes the two features behave predictably as a pair.

The reviewer noted "most users want to see what they added recently," and I
think that's right for a watchlist specifically: it's a queue you add to over
time, so the most recently added items are the ones most top-of-mind. The
counterargument for alphabetical — that it's easier to locate a specific title
in a long list — is real, but locating a *known* title is better served by
search/filtering than by sort order, and it doesn't outweigh matching the
recency expectation and the existing collection convention. If we later want
both, the right move is a `sort` query parameter, not a different hard-coded
default per feature.

---

## Comment 6 — Rebase on updated `main` (integer → UUID)

**What conflicted:**
My branch was cut before the `refactor: migrate film IDs from integer to UUID`
commit landed on `main`. That refactor changed `Film.id` and
`CollectionEntry.film_id` from `db.Integer` to `db.String(36)` UUIDs in
`models.py`. My branch's first commit rewrote `models.py` to add the
`WatchlistEntry` model (with an **integer** `film_id`) on top of the old
integer-based file. During `git rebase origin/main`, the three-way merge took
`main`'s UUID version of `models.py` and, in doing so, my newly-added
`WatchlistEntry` model was not carried over — after the rebase, `models.py`
had no `WatchlistEntry` at all and `pytest` failed with
`ImportError: cannot import name 'WatchlistEntry'`.

**How I resolved it:**
I re-added the `WatchlistEntry` model to the post-refactor `models.py`, this
time with `film_id = db.Column(db.String(36), db.ForeignKey("film.id"))` so it
matches the new UUID `Film.id`. I also updated the remaining
integer-ID references introduced by my branch:
- `add_to_watchlist()` / `remove_from_watchlist()` docstrings (`film_id (int)` →
  `film_id (str)` UUID),
- the route docstrings (`{ "film_id": <int> }` → `{ "film_id": "<uuid>" }`),
- the nonexistent-film test's fake id (`999999` → a UUID string).

This lives in the commit
`fix: migrate WatchlistEntry film_id to UUID after main branch refactor`.

**How I verified no conflict remains:**
- `git status` is clean and `git rebase` completed (no rebase in progress).
- `git log --merges origin/main..HEAD` returns nothing — the branch is linear,
  rebased not merged, with **no merge commits**.
- `pytest tests/ -v` passes all 10 tests against the UUID schema.

---

## Stretch work

- **`remove_from_watchlist(user_id, film_id)`** — added following the
  `remove_from_collection()` pattern: it looks up the entry and raises a new
  `NotInWatchlistError` if it doesn't exist, otherwise deletes it. Exposed via
  `DELETE /watchlist/<user_id>/remove` (mirroring the collection route) and
  covered by two tests (successful delete, and missing-entry raises).
- **Second test (my own edge case): `test_add_to_watchlist_respects_public_flag`.**
  I chose the visibility edge case because the `public=True` default (Comment 4)
  is the single most consequential behavior in this feature — if the default
  silently ignored an explicit `public=False`, a user asking for privacy would
  be over-shared, which is a much worse failure than a duplicate row. The test
  asserts that passing `public=False` actually persists a private entry.
- **Visibility toggle** — added a `public` parameter to `add_to_watchlist()` and
  the `POST /watchlist/<user_id>/add` endpoint (`{"public": <bool>}`, optional,
  defaults to `True`). This is the mitigation referenced in Comment 4: callers
  can set visibility explicitly instead of relying on the default.

---

## PR Description

### What the watchlist feature does
Adds a per-user *watchlist* — films a user wants to watch later — alongside the
existing collection (films already watched). It provides:
- `GET /watchlist/<user_id>` — returns the user's watchlist as a list of film
  dicts with `date_added` and `public` attached, sorted newest-first.
- `POST /watchlist/<user_id>/add` — body `{ "film_id": "<uuid>", "public": <bool?> }`.
  Adds a film; returns `201`. Returns `404` if the film doesn't exist and `409`
  if it's already on the watchlist (deduplicated).
- `DELETE /watchlist/<user_id>/remove` — body `{ "film_id": "<uuid>" }`. Removes
  a film; returns `404` if it isn't on the watchlist.

Backed by a `WatchlistEntry` model (UUID `film_id`, `public` flag, `date_added`)
and a `watchlist_service` holding the business logic.

### Design decisions made
1. **Default visibility = public** (`public=True`), with an explicit `public`
   parameter so callers can opt out. Optimizes for community discovery; tradeoff
   and mitigation documented under Comment 4 above.
2. **Sort order = date added, newest first**, matching the maintainer's
   preference and the existing `get_collection()` convention. Documented under
   Comment 5 above.

### How to manually test
```bash
# 1. Install deps and start the app
python -m venv .venv && source .venv/Scripts/activate   # Windows Git Bash
pip install -r requirements.txt
python app.py                                            # http://127.0.0.1:5000

# You need a valid user_id and film_id (UUIDs) in the DB. Create them via a
# Python shell (flask app context) or the films endpoints, then:

# 2. Add a film to the watchlist
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
     -H "Content-Type: application/json" \
     -d '{"film_id": "<film_uuid>"}'
# -> 201 with the new entry

# 3. Add the SAME film again -> deduplication
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
     -H "Content-Type: application/json" \
     -d '{"film_id": "<film_uuid>"}'
# -> 409 Conflict ("already on this user's watchlist")

# 4. Add a nonexistent film
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
     -H "Content-Type: application/json" \
     -d '{"film_id": "00000000-0000-0000-0000-000000000000"}'
# -> 404 Not Found

# 5. Add a private entry (visibility toggle)
curl -X POST http://127.0.0.1:5000/watchlist/<user_id>/add \
     -H "Content-Type: application/json" \
     -d '{"film_id": "<film_uuid2>", "public": false}'
# -> 201, entry has "public": false

# 6. View the watchlist (newest first)
curl http://127.0.0.1:5000/watchlist/<user_id>

# 7. Remove a film
curl -X DELETE http://127.0.0.1:5000/watchlist/<user_id>/remove \
     -H "Content-Type: application/json" \
     -d '{"film_id": "<film_uuid>"}'
# -> 200 Removed

# Or just run the automated suite:
pytest tests/ -v   # 10 passing
```

---

## Commit history (git log --oneline)

Rewritten with an interactive rebase into conventional commits, one logical
change each, no merge commits:

```
adc999f docs: add pr-response.md and .gitignore
78d77ae fix: migrate WatchlistEntry film_id to UUID after main branch refactor
7637a54 feat: add remove_from_watchlist function, endpoint, and tests
2de7736 feat: add public visibility toggle to add_to_watchlist endpoint
b554b3a fix: sort watchlist by date added (newest first) per review
58dbe70 test: add tests for add_to_watchlist including nonexistent film
f33ae33 fix: add deduplication check to prevent duplicate watchlist entries
e95ec7d fix: rename save_to_watchlist to add_to_watchlist per naming convention
1df7abc feat: add watchlist model, service, and endpoints
```

*(The `docs:` commit hash shown updates when this doc/screenshot is finalized;
the nine commit messages and the absence of merge commits are the stable
outcome.)*

![git log --oneline](git-log.png)

---

## AI Usage

I used an AI assistant (Claude) in three ways during this project:

1. **Codebase orientation.** Before reading the review comments, I had the AI
   summarize `models.py`, `services/collection_service.py`, and
   `tests/test_collection.py` — what each file is responsible for and what
   `add_to_collection()` returns when a duplicate or a nonexistent film is
   passed. I verified every claim against the actual source before relying on
   it (e.g. confirming the dedup pattern uses `.filter_by(...).first()` and
   raises a typed exception).

2. **Stress-testing the design arguments (Comments 4 and 5).** After drafting
   my positions, I asked the AI what counterargument a careful reviewer would
   raise. For Comment 4 it pushed on the privacy angle (public-by-default is a
   choice made *for* the user) — I already intended to keep the default, so I
   strengthened my response by adding the explicit `public` toggle as an
   opt-out mitigation rather than changing my position. For Comment 5 it raised
   the "alphabetical is easier for locating a known title" counterpoint, which I
   answered directly (search/filter is the right tool for lookup; sort order
   should match the recency expectation and the existing `get_collection()`
   convention). The final reasoning — especially the consistency-with-collection
   argument — is my own, grounded in CineLog's actual code.

3. **Commit-hygiene check.** I had the AI sanity-check that my `git log --oneline`
   messages follow conventional-commit format and that no single commit bundled
   multiple logical changes, then verified the format myself against the
   Conventional Commits spec before finalizing.
