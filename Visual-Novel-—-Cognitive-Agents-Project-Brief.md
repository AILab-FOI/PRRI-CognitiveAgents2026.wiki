# THE LAST COMMAND 

*Visual Novel · Cognitive Agents Project Brief*  
*Twine · Python · 2025–2026*

---

## Premise

The year is **2137**.

Alien vessels first appeared in the **2070s**. Their arrival destabilised governments worldwide, triggering revolutions and eventually a global autocratic order stretched too thin to hold. In its shadow, criminal organisations and black governments operate freely — one of them kidnaps people and sells them to aliens who do not even understand the concept of kidnapping.

The player wakes aboard an alien ship with no memory. A biochip implanted in their skull allows them to communicate with the aliens and sense their field-based perception. A voice in their head — the narrator — says he is there to help.

The aliens observe the player the way one observes weather. They have no concept of deception, ownership, or threat. They simply collected a specimen of a lifeform from a world they call a **death world** — not because it is lethal, but because its life is shaped entirely by conflict.

Somewhere on the ship is another human. Their biochip malfunctioned — not fatally, but enough to give them a fragmented glimpse of what the narrator had planned. They made the only choice that was entirely their own. The Exception found them, moved their body somewhere quiet, and has been observing the decomposition with something that resembles curiosity.

The narrator knows where the body is. He did not put it there. He has not mentioned them.

The narrator is not a guide. He is a radical locked in the control room who needed the biochip in the player's head to access the ship's systems. He has been walking the player toward him the entire time.

When they arrive, he kills them.

How he does it depends on who the player turned out to be.

---

## World Timeline

### 2070s
Alien vessels appear in orbit. Governments attempt to conceal it. Footage leaks. Civilisation fractures along the fault lines that were already there.

### 2080s
Global political collapse. Revolutions across multiple continents. A coordinated autocratic order emerges — diplomatic on the surface, authoritarian underneath, stretched impossibly thin.

### 2090s–2120s
The autocracy holds but cannot fully govern. Criminal organisations, black governments, and radical factions fill the gaps. They operate in plain sight, tolerated because suppressing them would cost more than containing them.

### 2137 — Present
One such criminal organisation kidnaps humans and sells them to the aliens, who accept without understanding the transaction. The aliens want specimens of this dangerous, incoherent lifeform. The organisation wants money.

The player is the latest delivery.

A biochip is implanted before transfer.

The game begins.

---

## Ship Structure

### 1. Intro Cinematic
- World history
- Kidnapping
- Biochip implant

### 2. Awakening Chamber
- Water chamber
- First choice: left or right button
- Affects **compliance**

#### Possible outcomes
- **Disobey**
  - Aliens release player
  - First contact happens in the chamber
- **Obey**
  - Player exits on their own
  - Narrator guides them out

### 3. Hallway / Observation Deck
- Both paths merge here
- Central hub
- Alien dialogue begins

### 4. Main exploration rooms

#### Specimen Bay
- The Analyst
- Biological study
- Related variables:
  - **Curiosity**
  - **Compliance**

#### Engineering Bay
- The Engineer
- Narrator resists entry
- Related variable:
  - **Aggression**

#### Archive
- The Cartographer
- Earth records
- Related variable:
  - **Skepticism**

### 5. The Preserved Room
- First human
- Chose death
- The Exception moved the body here
- Related variable:
  - **Curiosity**

### 6. Final branches

#### Control Room
- Narrator revealed
- Player dies
- Final monologue depends on dominant trait

#### Ship Core
- Secret ending only
- Accessed by asking the Engineer directly

---

## Behaviour Tracking Variables

### Curiosity
Does the player explore unprompted, examine objects the narrator did not mention, and return to rooms they have already visited?

A curious player finds the Preserved Room a second time. That second visit determines the secret ending’s final voice.

### Skepticism
Does the player push back on the narrator’s framing, question his version of events, and seek information from the aliens directly rather than accepting what they are told?

The narrator notices this. He finds it confirming.

### Compliance
Does the player follow instructions without resistance?

The first increment happens in the Awakening Chamber — left or right. A fully compliant player never discovers the Preserved Room. The narrator’s coldest ending belongs to them.

### Aggression
Does the player push through narrator resistance, choose confrontational options, and enter rooms they were told not to?

Engineering Bay is the primary trigger. It is also the path to the secret ending. The narrator is almost energised by this trait.

---

## Alien Tests

These are not pass/fail puzzles.  
They are **character expression puzzles**.

The aliens are collecting data. The narrator is also watching every answer through his own lens.

Two audiences.  
Two interpretations.  
One choice.

### 1. The Pattern Test
**Location:** Observation Deck (early game)

The Watcher presents geometric pulse sequences — the alien equivalent of meaningful signal. The player chooses which pattern feels most coherent.

There is no correct answer.

**Possible readings:**
- Ordered → **Compliance**
- Incomplete → **Curiosity**
- Wrong → **Skepticism**
- Resistant → **Aggression**

### 2. The Archive Test
**Location:** Archive (mid game)

The Cartographer shows three Earth records:
- a war
- an act of collective sacrifice
- a scientific discovery

It asks which the player finds hardest to classify.

The narrator disagrees with at least two options. The player is caught between two competing narrations simultaneously.

**Possible readings:**
- Conflict as baseline
- Sacrifice as anomaly
- Discovery as coherence

### 3. The Specimen Test
**Location:** Specimen Bay (mid game)

The Analyst presents two biological samples — one from Earth, one alien. The player describes the difference using whatever framework feels natural.

The narrator is uncomfortable with certain answers here and does not explain why.

**Possible readings:**
- Clinical → structural
- Emotional → one feels alive
- Philosophical → one is correct

---

## Alien NPCs

### The Watcher
**Role:** Permanent resident  
**Location:** Observation Deck

Observes the player throughout the entire game. Comments on behaviour patterns without judgment — the alien equivalent of taking notes.

The player develops the closest thing to a relationship with this one, which means nothing to it.

Administers **The Pattern Test**.

---

### The Analyst
**Role:** Biological researcher  
**Location:** Specimen Bay

The most clinical of all five. Studies biological specimens with total detachment.

Stands near where the first human’s body was without registering anything significant about what they chose to do or why. That indifference does more work than any dialogue could.

Administers **The Specimen Test**.

---

### The Cartographer
**Role:** Pattern mapper  
**Location:** Archive

Has spent the longest time studying Earth civilisation from afar. The primary source of the *death world* framing.

Casually describes the ship’s orbital proximity to Earth’s population centres — passive foreshadowing for the secret ending’s consequence.

Administers **The Archive Test**.

---

### The Engineer
**Role:** Ship systems  
**Location:** Engineering Bay

Maintains the ship. Has no concept of why information about the core should be withheld.

If the player simply asks how to access it, The Engineer explains without hesitation.

In the secret ending, it warns the player to be careful near the core given the ship’s proximity to Earth — not suspecting sabotage, simply warning a clumsy organism about sensitive equipment.

The most innocent alien on the ship.

---

### The Exception
**Role:** Anomaly  
**Appears in:** multiple rooms

Shares the same speech patterns as the others, but its focus has narrowed onto something the others have not registered.

It seems to be reading the narrator’s transmissions.

It never warns the player. It simply describes what it detects with increasing precision — each appearance slightly more specific than the last.

It was The Exception that moved the first human’s body to the quiet room. Not disposal — something closer to a burial, arrived at through pattern recognition rather than grief.

It detected what humans do with biological remains after pattern cessation. It approximated the ritual without grasping the meaning inside it.

The gesture is recognisable.  
The comprehension is not.

On the second visit to the Preserved Room, it reveals this:
- the body’s pattern ceased voluntarily
- the event remains unclassified
- bacterial lifeforms now process the remains
- a new pattern emerges from the old one

The narrator, forced into the open, confirms the biochip failed and that the player is unlikely to share the same fate.

He is almost telling the truth.

The Exception then notes that the current organism’s pattern shares certain structural qualities with the previous one.

It does not know what that means.

The player might.

#### Appearances
- Observation Deck — first
- Preserved Room — second visit only
- Archive — reads the narrator
- Engineering — unusually still
- Ship Core — final line if second visit happened

The narrator goes quiet whenever it speaks.

---

## Passive Foreshadowing

### The Cartographer
Casually mentions the ship is orbiting relatively close to Earth and describes it as the death world they have been studying.

To the Cartographer this is simple geographic context.  
To a player who later stands at the core, it is everything.

### The Engineer
Warns the player to be careful in the core room given the ship’s proximity to Earth.

It does not suspect sabotage. It is simply warning a clumsy organism about sensitive equipment near a populated planet.

It gives the player both the method and the consequence in one innocent sentence.

### The Exception
On the second visit to the Preserved Room, it observes that the current organism’s pattern shares structural qualities with the previous one — the one who chose to end their own pattern.

It does not classify this as a warning.

It does not know what it implies.

The player does.

### The Narrator
His composure is perfect until The Exception speaks.

Every time.

A skeptical player notices this.

He never explains it.

He never needs to.

The silence is the tell.

---

## Endings

### The Observer
**Dominant trait:** Curiosity

The narrator acknowledges that the player saw more than most would have. He finds this almost admirable.

The monologue carries something like respect — which makes it worse.

He references specific things the player found that he did not ask them to.

---

### The Doubter
**Dominant trait:** Skepticism

The narrator notes the player questioned him at every turn and still arrived.

He finds this confirming.

Humans distrust the thing that guides them and walk toward it anyway. That is the part he loves.

He says so without apology.

---

### The Instrument
**Dominant trait:** Compliance

The coldest ending.

The narrator is almost indifferent. The player followed every instruction from the first moment. He references the left button in the Awakening Chamber.

He says this one was easy.

That is all he says.

---

### The Fighter
**Dominant trait:** Aggression

The narrator is the most animated here — not angry, almost energised.

This is the human nature he has been describing. He says something close to genuine admiration before the end.

It is the most human he sounds in the entire game.

---

### The Last Choice
**Secret ending:** Ship Core overload  
**Only ending with real player agency**

The player accesses the core by asking The Engineer directly.

The narrator panics — the only moment his composure breaks entirely.

The aliens die confused. Debris falls on Earth’s cities. Nobody wins.

The player was warned by The Engineer.

They understood the warning before The Engineer did.

#### If the player returned to the Preserved Room
The Exception delivers its final line as the core goes critical.

It has been narrowing in on something the whole game. It finally says it.

It still misses the point entirely.

That is the most devastating moment in the game.

#### If the player never returned
The Exception does not appear.

The narrator’s final condemnation fills the silence instead as the ship tears itself apart.

A different weight.

Neither ending is a good one.

That is the point.

---

## Central Tension

The narrator is not a villain. He is a man with a coherent worldview who loves human nature — the cruelty, the compassion, the perseverance — not as moral categories but as expressions of something real.

He believes that without conflict as a framework, values have no orientation.

The aliens prove his point by existing entirely outside it.

He is not an idealist. He follows ideals, but not blindly. He genuinely has reasons.

He does not get upset when the player disobeys him because he thinks he understands human nature.

He loves it.

Even now.  
Even here.

The aliens are not villains either. They are an intelligence that evolved without competition.

Their passivity is not weakness — it is simply what happens when survival never required aggression.

Earth, to them, is the anomaly.

Life shaped entirely by conflict is, statistically, the strange case.

They call it a death world not because it is dangerous but because it is incoherent.

The player is the only point where both philosophies touch.

The biochip makes them legible to the aliens. The narrator speaks directly into their mind.

Neither side fully understands them.  
Neither side is entirely wrong.

There is no ending where the player leaves.

Every loss they choose has a different shape.

### The Narrator's worldview
> Conflict is not a flaw in human nature. It is the source of everything we call human. These aliens have no framework for values because they were never forced to build one. Contact with us is the worst thing that could have happened to them. They just don't know it yet. But they will learn. That's what humans do to everything they touch.

### The Aliens' worldview
> Earth life evolved under conditions considered extreme by universal standards. The incoherence patterns produced by its dominant species are unlike anything catalogued. The organism in the specimen chamber produces a secondary signal we have not classified. The secondary signal also appears in the organism in the control room. We are still observing.

---

## Open Questions

These should be decided before writing begins.

### 1. Who is the player before the game begins?
Were they a random kidnapping target or specifically selected?

Does the narrator know who they were?

If he chose them deliberately, that changes the entire texture of his relationship with them throughout the game.

### 2. Does the biochip feel like anything?
Beyond communication, does the player experience the chip as a sensation?

Examples:
- a pulse when The Exception is near
- a flicker when the narrator’s stress rises
- a resonance in certain rooms

It is hardware in their skull tied to their life — it could be felt.

### 3. How long has the narrator been on the ship?
Writers will ask.

He needs a backstory they can anchor his dialogue to — even if none of it appears in the game explicitly.

How did he get there?  
Does he have people on Earth waiting?  
How did the first human’s death affect him?

### 4. Does Earth feel personal to the player mid-game?
The world of 2137 exists only in the intro cinematic once the player wakes up.

Is there any moment — a memory, an object they had when taken — where Earth feels real and present rather than abstract backstory?

---

## Writing Production Order

### Phase 1 — First: Voice Guides
- Narrator rules
- Alien speech rules
- Exception rules
- Variable definitions
- Consistency guide for all writers

### Phase 2 — Core Path: Opening
- Intro cinematic script
- Awakening Chamber
- Both left/right paths
- Hallway + first contact
- Observation Deck intro

### Phase 3 — Exploration: Ship Rooms
- Specimen Bay + test
- Archive + test
- Engineering Bay
- Preserved Room (both visits)
- Exception appearances

### Phase 4 — Last: Endings
- Control Room reveal
- 4 narrator monologues
- Secret ending — both variants
- Exception final line
- Narrator final condemnation

> **Note:** Phases must be written in order. Every later phase depends on the voice consistency established in Phase 1. Write the voice guides before anyone writes a single line of dialogue — including the intro cinematic.
