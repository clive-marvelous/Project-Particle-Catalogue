# Particle Catalogue — PHYS30762 Object-Oriented Programming in C++

**Author:** Clive Marvelous  
**Course:** PHYS30762 — Object-Oriented Programming in C++, University of Manchester  
**Supervised & Marked by:** Charanjit Kaur & Caterina Doglioni

> For a full technical write-up, see [Project_Documentation.pdf](Project_Documentation.pdf).

---

## Motivation & Objective

The Standard Model of particle physics catalogues all known fundamental particles — quarks, leptons, and bosons — each with distinct properties and behaviours. The aim of this project is to model that catalogue using the principles of object-oriented programming in C++.

The core objectives were to:

- Design a class hierarchy that accurately reflects the physical relationships between particles (e.g. leptons and quarks as fermions, W/Z/Higgs as massive bosons).
- Implement a container that can store, retrieve, and summarise all 17 Standard Model particles and their antiparticles (34 entries total).
- Enforce physical consistency through four-momentum validation, correct charge/spin/mass assignment, and proper particle-antiparticle symmetry.
- Demonstrate idiomatic modern C++ through smart pointers, move semantics, templates, STL containers, and exception handling.

---

## How the Project Was Completed

The project was structured around an abstract base class (`particle`) from which all concrete particle types derive. A separate `fourMomentum` class encapsulates the relativistic four-vector (E, px, py, pz) and is composed into every particle via a `std::shared_ptr`.

The full inheritance hierarchy is:

```
particle  (abstract base)
├── lepton
│   ├── electron     — calorimeter energy deposits (EM1, EM2, HAD1, HAD2)
│   ├── muon         — isolation flag
│   ├── neutrino     — flavour (e/μ/τ) and detector interaction flag
│   └── tau          — hadronic or leptonic decay products
├── quark            — flavour (up/down/charm/strange/top/bottom), colour charge, baryon number
└── boson
    ├── photon       — massless, spin-1
    ├── gluon        — colour + anti-colour charge
    ├── Z            — neutral, decays to lepton pair, quark pair, or neutrino pair
    ├── W            — charged (±1), decays to lepton or quark pair
    └── higgs        — scalar boson, decays to quark pair or boson pair
```

Key design and implementation decisions:

- **Abstract base class with pure virtual interface** — `particle` declares pure virtual getters/setters for every particle-type-specific property, keeping the base class interface uniform while allowing concrete classes to provide (or stub out) relevant functionality.
- **Four-momentum validation** — on construction and when setting energy-momentum, the `particle` class checks physical plausibility: E ≥ 0 for all particles; |p| ≈ E for massless particles (photon, gluon); and E² − |p|² ≈ m² (within tolerance) for massive particles. Invalid inputs fall back to physically consistent defaults.
- **Static object counters** — every class in the hierarchy maintains a `static int` count that is incremented on construction and decremented on destruction, enabling a full accounting of objects at any point in the programme.
- **Smart pointers throughout** — `std::shared_ptr<particle>` is used for all polymorphic storage, and the `fourMomentum` member is also heap-allocated via `shared_ptr`, making the copy/move semantics explicit and safe.
- **Copy, move, and clone semantics** — all classes implement the Rule of Five (copy constructor, copy assignment, move constructor, move assignment, destructor), plus a virtual `clone()` method to support deep copies through the base-class interface.
- **Decay product modelling** — `tau`, `Z`, `W`, and `higgs` store their decay products as `std::vector<std::shared_ptr<particle>>`, populated at construction or via overloaded `set_*_decay()` methods.
- **Quark information map** — `quark` uses a `static const std::map` keyed on `(QuarkParticle, ParticleType)` to look up name, charge, baryon number, and rest mass, eliminating repetitive conditionals.
- **Catalogue container** — the main catalogue is a `std::map<std::pair<ParticleCategory, ParticleType>, std::vector<std::shared_ptr<particle>>>`, allowing O(log n) lookup by (category, particle/antiparticle) key. Helper functions provide printing, counting, sub-container extraction, and four-momentum summation over the whole catalogue.
- **Exception handling** — constructing a particle with negative energy throws `std::logic_error`, demonstrated in `main()` with a try/catch block.
- **Template utility** — a template function `magnitude_square` is defined in `fourMomentum.h` for generic 3-vector dot-product computation.

---

## Code Structure

```
.
├── particle_catalogue_main.cpp   # Entry point; builds the catalogue, runs demos and summary
│
├── fourMomentum.h / .cpp         # Relativistic four-vector (E, px, py, pz); arithmetic operators
│
├── particle.h / .cpp             # Abstract base class; shared interface, validation, static count
│
├── lepton.h / .cpp               # Lepton intermediate class (lepton number, stub overrides)
├── electron.h / .cpp             # Electron/positron — calorimeter energy deposit
├── muon.h / .cpp                 # Muon/antimuon — isolation flag
├── neutrino.h / .cpp             # Neutrinos — flavour and interaction flag
├── tau.h / .cpp                  # Tau — hadronic or leptonic decay products
│
├── quark.h / .cpp                # All six quarks/antiquarks — colour, baryon number, info map
│
├── boson.h / .cpp                # Boson intermediate class — decay product vector
├── photon.h / .cpp               # Photon — massless, spin-1
├── gluon.h / .cpp                # Gluon — colour + anti-colour charge
├── Z.h / .cpp                    # Z boson — neutral, multiple decay modes
├── W.h / .cpp                    # W± boson — charged, leptonic/hadronic decay
└── higgs.h / .cpp                # Higgs boson — quark-pair or boson-pair decay
```

### Key enumerations (defined in `particle.h`)

| Enum | Values |
|------|--------|
| `ParticleType` | `PARTICLE`, `ANTIPARTICLE` |
| `ParticleClass` | `FERMIONS`, `BOSONS` |
| `ColourCharge` | `RED`, `GREEN`, `BLUE` |
| `Flavour` | `ELECTRON`, `MUON`, `TAU` |
| `QuarkParticle` | `UP`, `DOWN`, `CHARM`, `STRANGE`, `TOP`, `BOTTOM` |
| `LeptonParticle` | `ELECTRON`, `MUON`, `TAU`, `NEUTRINO` |
| `BosonParticle` | `GLUON`, `PHOTON`, `Z`, `W`, `HIGGS` |

### Catalogue helper functions (in `particle_catalogue_main.cpp`)

| Function | Description |
|----------|-------------|
| `print_particles_by_key` | Print all particles matching a (category, type) key |
| `print_particles_by_name` | Search and print all particles matching a name string |
| `get_particles_by_type` | Return a sub-vector for a given (category, type) |
| `total_particles_in_catalog` | Count every entry across all keys |
| `count_particles_by_type` | Count by `ParticleType` (particle vs antiparticle) |
| `count_particles_by_category` | Count by `ParticleCategory` (lepton / quark / boson) |
| `sum_four_momentum` | Sum four-momenta of all particles in the catalogue |
| `catalogue_summary` | Print full count and momentum summary |
| `static_summary` | Report per-class object construction counts |

---

## Building

Compile with any C++14 (or later) compliant compiler, e.g.:

```bash
g++ -std=c++14 -Wall -o particle_catalogue \
    fourMomentum.cpp particle.cpp \
    lepton.cpp electron.cpp muon.cpp neutrino.cpp tau.cpp \
    quark.cpp \
    boson.cpp photon.cpp gluon.cpp Z.cpp W.cpp higgs.cpp \
    particle_catalogue_main.cpp
```

---

## Academic Context

This project was submitted as the final assignment for **PHYS30762 — Object-Oriented Programming in C++** at the **University of Manchester**.

- **Author:** Clive Marvelous (Student ID: 10916086)
- **Marked/Graded by:** Charanjit Kaur & Caterina Doglioni

For the full technical report covering design decisions, class diagrams, and results, see [Project_Documentation.pdf](Project_Documentation.pdf).
