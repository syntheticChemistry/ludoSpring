# GAME QUALITY PROFILES — page 2 of 2

## Narrative Structure Templates (DAG Scaffolds)

The bounding problem — how to constrain procedural generation without killing
emergence — is solved by **authored scaffolds with procedural flesh**. Different
story structures produce different DAG topologies:

### Linear (e.g., Half-Life 2, Titanfall 2)

```
Act 1 → Act 2 → Act 3 → Act 4 → Act 5
```

DAG: chain of mandatory vertices. Zero branching. Maximum authorial control,
minimum player agency. Works for FPS campaigns where Flow comes from execution,
not choice. Not suitable for RPGPT.

### Branching Tree (e.g., Detroit: Become Human, The Witcher 3)

```
       ┌→ B1 → C1
A → B ─┤
       └→ B2 → C2 → D1
                    ↘ D2
```

DAG: tree with exclusive branches. Exponential authoring cost. Each branch
needs full content. Works for authored narrative RPGs with finite scope.
Suitable for bounded RPGPT adventures (Macbeth in Space).

### Hub and Spoke (e.g., Mass Effect, Baldur's Gate 3)

```
          ┌→ Quest A →┐
Hub ──────┤→ Quest B →├──→ Hub' ──→ ...
          └→ Quest C →┘
```

DAG: hub vertices with optional spoke subgraphs. Spokes can be
completed in any order. Hub transitions are mandatory. Moderate authoring
cost, high player agency within bounds. The sweet spot for RPGPT.

### Scaffold + Procedural (RPGPT Target)

```
Authored Act Structure (Macbeth):
  Act 1: Prophecy   ← mandatory hub
  Act 2: Murder     ← mandatory hub
  Act 3: Crown      ← mandatory hub
  Act 4: Unraveling ← mandatory hub
  Act 5: Reckoning  ← mandatory hub

Within each Act (procedural):
  - Which NPCs fill which roles (from personality cert pool)
  - How scenes unfold (Squirrel generates within ruleset constraints)
  - What side investigations emerge (Quorum events)
  - Which internal voices speak (passive check triggers)
  - How difficulty adapts (DDA within act parameters)
```

DAG: mandatory hub chain (authored) with procedural spoke generation
(Squirrel + ruleset certs). The story always arrives at the next hub.
The path between hubs is always different. This is how you get
replayable bounded adventures.

### Kishōtenketsu (Four-Act, no conflict)

```
Ki (Introduction) → Shō (Development) → Ten (Twist) → Ketsu (Reconciliation)
```

Japanese/Chinese narrative structure without Western conflict. The twist
(Ten) is not a conflict but a shift in perspective. Suitable for
Exploration-heavy RPGPT campaigns, investigation mysteries, and
introspective character studies. Maps well to the Inland Empire voice.

### Episodic (e.g., Life is Strange, Telltale games)

```
Episode 1 ──→ Episode 2 ──→ Episode 3
   ↕ save        ↕ save        ↕ save
(persistent state carries forward)
```

DAG: episodes as self-contained sub-DAGs with a shared persistent state
DAG underneath. Each episode has its own scaffold. State from previous
episodes constrains future scaffolds. Suitable for serialized RPGPT
campaigns (weekly tabletop sessions).

---

## Steam Catalog as Source Reference

A ~15-year Steam library with 2,000-3,000 games is a curated source catalog
of real games to model against. Not every game needs a full profile, but the
library gives us a concrete corpus: real titles, real genres, real developers,
real release dates. Instead of inventing hypothetical games to analyze, we
model against the actual landscape.

### Steam Web API as Source Index

Steam exposes a public JSON API (free API key from Valve):

```
GET /IPlayerService/GetOwnedGames/v1/
  → { game_count, games: [{ appid, playtime_forever, playtime_2weeks }] }

GET /api/appdetails?appids={id}
  → { name, type, genres, categories, metacritic, release_date, developers, publishers }
```

All JSON. All parseable with `serde_json`. Zero C deps. Pure Rust. This gives
us a machine-readable index of 2,000+ real games with genre tags, developer
attribution, and release metadata — a structured starting point for building
and expanding the profile catalog above.

### Privacy

- **Local only.** The analysis binary runs locally, outputs to `LUDOSPRING_OUTPUT_DIR`.
- Steam API key is yours. Results stay on your machine.
- rhizoCrypt DAG records analysis provenance if desired.

---

## Future Work

- **Player profiles**: Map Bartle types (Achiever, Explorer, Socializer, Killer) to Four Keys + Flow
- **Session arc profiles**: How good games structure a 2-hour session vs a 20-minute session
- **Accessibility profiles**: How exemplar games handle motor/cognitive/visual accessibility (exp015 connection)
- **Multiplayer dynamics**: How Songbird peer discovery changes quality profiles (co-op vs competitive vs asymmetric)
- **Steam source catalog experiment**: Implement the API integration to index real games for modeling
- **Developer-side profiles**: Invert the analysis — given a game concept, predict which quality models to optimize for
- **Additional genres**: Racing, Sports, Rhythm, City Builder, Colony Sim, Visual Novel, Auto-Battler
- **Anti-cheat as provenance**: Expand exp053 pattern to cover all multiplayer genres (MOBA scripting, BR wallhacks, MMORPG botting)

## Faculty Anchors

- Csikszentmihalyi, M. (1990) — Flow in games: Games as optimal experience generators
- Lazzaro, N. (2004) — Four Keys: Multi-dimensional fun measurement
- Hunicke, R. (2005) — DDA: System vs player-driven difficulty
- Yannakakis, G. & Togelius, J. (2018) — Computational game science: Engagement as measurable
- Hick, W.E. (1952) — Choice complexity: Bounded decisions in good design
- Fitts, P.M. (1954) — Target acquisition: UI as game mechanic
- Tufte, E.R. (1983) — Data-ink: Information density in game UI
- Laws, R. (2007) — GUMSHOE: Core clue principle for investigation design
- Bartle, R. (1996) — Player types: Motivation taxonomy

## License

AGPL-3.0-or-later
