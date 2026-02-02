# Music Theory Reference Materials

A curated collection of music theory schemas, hardware protocol documentation, and system architecture references extracted from active music production projects.

## 📖 Purpose

This repository serves as a **reference-only documentation library** for:
- **JSON schema definitions** for chord progressions, song structures, and datasets
- **Hardware protocol specifications** for MIDI controllers (APC64, etc.)
- **System architecture patterns** for music production applications
- **Configuration templates** for REAPER, Max/MSP, and other DAW integrations

**Note:** This repo contains **documentation only** — no executable code. For working implementations, see the related module repositories.

---

## 📁 Repository Structure

```
music-theory-reference/
├── schemas/               # JSON schema definitions
│   ├── chord_progression.json
│   ├── song_structure.json
│   └── dataset_browse.json
├── protocols/             # Hardware/software protocol specifications
│   ├── APC64_PROTOCOL.md
│   └── midi_routing_config.json
├── architecture/          # System design documentation
│   └── groove_wanderer_architecture.md
└── README.md             # This file
```

---

## 🎵 Schemas

### 1. Chord Progression Schema

**File:** [schemas/chord_progression.json](schemas/chord_progression.json)

Defines the structure for representing chord progressions with complexity scoring and pattern recognition.

**Fields:**
- `id` — Unique progression identifier
- `chords` — Array of chord symbols (e.g., ["C", "Am", "F", "G"])
- `chord_count` — Number of chords in sequence
- `complexity` — Harmonic complexity score (1-10)
- `patterns` — Musical pattern tags (e.g., "I-IV-V-I", "Circle of fifths")

**Use cases:**
- Chord progression analysis
- Music theory education
- Dataset creation for ML/AI music models

---

### 2. Song Structure Schema

**File:** [schemas/song_structure.json](schemas/song_structure.json)

Complete song metadata including key, tempo, time signature, and sectional breakdowns.

**Fields:**
- `title`, `artist` — Song identification
- `key`, `tempo`, `time_signature` — Musical parameters
- `chord_progression` — Complete chord sequence
- `structure` — Section-by-section breakdown (verse, chorus, bridge, etc.)
- `duration` — Total length in seconds

**Use cases:**
- Song analysis tools
- MIDI file metadata
- DAW project templates

---

### 3. Dataset Browse Schema

**File:** [schemas/dataset_browse.json](schemas/dataset_browse.json)

Pagination and filtering schema for browsing large chord progression datasets.

**Fields:**
- `page`, `items_per_page` — Pagination controls
- `total_items`, `total_pages` — Dataset size
- `has_next`, `has_previous` — Navigation flags
- `progressions` — Array of progression objects
- `filter` — Optional filtering criteria (complexity range, pattern matching)

**Use cases:**
- Chord dataset browsers
- ReaImGui panels in REAPER
- Python/JavaScript dataset APIs

---

## 🎛️ Hardware Protocols

### APC64 MIDI/SysEx Protocol

**File:** [protocols/APC64_PROTOCOL.md](protocols/APC64_PROTOCOL.md)

Complete documentation of the Akai APC64 controller protocol, including:

- **SysEx message format** (header, message IDs, payload structure)
- **Display control** (take/release ownership, write text to 3 display lines)
- **LED control** (channel-based behavior, 127-color palette)
- **Track type messages** (Note vs Drum track indication)
- **Complete note/CC mapping** for all 64 pads, knobs, and buttons

**Extracted from:** Ableton Live 12 MIDI Remote Scripts (decompiled)

**Use cases:**
- Custom Max for Live devices for APC64
- Python MIDI controller integration
- REAPER controller scripts

---

### MIDI Routing Configuration

**File:** [protocols/midi_routing_config.json](protocols/midi_routing_config.json)

Example MIDI routing decision history with hardware configurations and performance metrics.

**Fields:**
- `routing_decisions` — Array of routing snapshots with timestamps
- `hardware_configs` — Controller configurations (APC64, Behringer Crave, etc.)
- `performance_metrics` — CPU usage, active FX count, MIDI device count

**Use cases:**
- MIDI routing automation
- Performance optimization tracking
- Hardware setup documentation

---

## 🏛️ System Architecture

### Groove Wanderer Architecture

**File:** [architecture/groove_wanderer_architecture.md](architecture/groove_wanderer_architecture.md)

Comprehensive system design for a multi-layer probabilistic drum pattern generator.

**Topics covered:**
- **Four-layer drum system** (Kick, Snare, Hats/Ride, Percussion)
- **Probabilistic pattern selection algorithm** (complexity/density targeting with chaos parameter)
- **Ring buffer structure** (600-bar capacity, circular write, bar-based indexing)
- **State machine** (Idle → Evolving → Frozen → Capturing → Looping → Export)
- **Data flow diagrams** (Analyzer → Library → M4L → MIDI Out)

**Use cases:**
- Max for Live device architecture
- Rhythm generation algorithms
- Music AI/ML system design

---

## 🔗 Related Repositories

These working modules implement concepts documented here:

| Module | Purpose | GitHub |
|--------|---------|--------|
| **@2nist/music-theory** | Pure JavaScript music theory utilities | [github.com/2nist/music-theory](https://github.com/2nist/music-theory) |
| **@2nist/max-dict-helpers** | Max for Live dict state management | [github.com/2nist/max-dict-helpers](https://github.com/2nist/max-dict-helpers) |
| **chordify-agent** | MIDI chord recognition (Python) | [github.com/2nist/chordify-agent](https://github.com/2nist/chordify-agent) |
| **reaper-bridge** | REAPER DAW automation (Python + Lua) | [github.com/2nist/reaper-bridge](https://github.com/2nist/reaper-bridge) |
| **electron-react-vite-boilerplate** | Desktop app template | [github.com/2nist/electron-react-vite-boilerplate](https://github.com/2nist/electron-react-vite-boilerplate) |

---

## 📚 Usage Examples

### Example 1: Loading Chord Progression Schema

```python
import json

with open('schemas/chord_progression.json', 'r') as f:
    schema = json.load(f)

# Validate a progression against schema
progression = {
    "id": 1,
    "chords": ["C", "Am", "F", "G"],
    "chord_count": 4,
    "complexity": 4,
    "patterns": ["I-vi-IV-V progression"]
}

assert all(key in progression for key in schema['required'])
```

### Example 2: Parsing APC64 Protocol

```python
# Parse SysEx display message from protocol documentation
def parse_apc64_display(sysex_bytes):
    """
    Format: F0 47 00 53 10 [len_msb] [len_lsb] [line_index] [ascii_chars...] 00 F7
    """
    if sysex_bytes[0:4] != [0xF0, 0x47, 0x00, 0x53]:
        return None
    
    msg_id = sysex_bytes[4]
    if msg_id != 0x10:  # DISPLAY_MESSAGE
        return None
    
    line_index = sysex_bytes[7]
    text = ''.join(chr(b) for b in sysex_bytes[8:-2] if b != 0x00)
    
    return {"line": line_index, "text": text}
```

### Example 3: Implementing Groove Wanderer Algorithm

```python
import random

def select_pattern(patterns, target_complexity, target_density, chaos):
    """
    Probabilistic pattern selection based on architecture/groove_wanderer_architecture.md
    """
    weights = []
    for p in patterns:
        complexity_diff = abs(p['complexity'] - target_complexity)
        density_diff = abs(p['density'] - target_density)
        base_weight = 1.0 / (1.0 + complexity_diff + density_diff)
        weight = base_weight * (1.0 - chaos) + random.random() * chaos
        weights.append(weight)
    
    total = sum(weights)
    r = random.uniform(0, total)
    
    for i, p in enumerate(patterns):
        r -= weights[i]
        if r <= 0:
            return p
    
    return patterns[-1]
```

---

## 🤝 Contributing

This is a **reference documentation repository**. Contributions are welcome in the form of:

- Additional schema definitions from music production projects
- Hardware protocol documentation (MIDI controllers, synthesis modules)
- System architecture patterns for music applications
- Corrections or clarifications to existing documentation

**Not accepted:**
- Executable code (use the related module repositories)
- Proprietary or copyrighted specifications without permission

---

## 📄 License

MIT License — Use freely with attribution.

---

## 🙏 Acknowledgments

**Data sources:**
- Extended Groove MIDI Dataset (E-GMD) — 1.2M+ chord progressions
- Ableton Live 12 MIDI Remote Scripts — APC64 protocol
- PowerTrioArranger & PT4EGMDM4L projects — Architecture patterns

**Tools & frameworks:**
- REAPER ReaScript
- Max/MSP
- music21 (Python music analysis)
- mido (Python MIDI I/O)

---

**Last Updated:** February 2, 2026  
**Maintainer:** [@2nist](https://github.com/2nist)
