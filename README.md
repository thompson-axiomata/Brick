## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Brick Schema · Independent study guide

[Explore Brick in WebVOWL](https://webvowl.thompsonaxiomata.com/#brick-official) · [Teaching example in WebVOWL](https://webvowl.thompsonaxiomata.com/#brick-example) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/brick/) · [Publisher resource](https://brickschema.org/)

1.5.0 · 2026-10-29 · Brick Consortium. Standard Brick.ttl release without separate third-party imports. [Publisher source](https://github.com/BrickSchema/Brick/releases/download/v1.5.0/Brick.ttl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Brick Schema architecture: equipment, points, context"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/Brick/"><img src="https://raw.githubusercontent.com/thompson-axiomata/Brick/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Brick Schema, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/Brick/) · 1,558 classes, 105 properties |
| **Persistent IRI** | <https://brickschema.org/schema/Brick> (publisher namespace) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/brick> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/brick/> |
| **License** | [BSD-3-Clause (repository)](https://github.com/BrickSchema/Brick/blob/master/LICENSE) |

Follow the air supply from equipment to a terminal unit and distinguish the sensor points used for monitoring.

```mermaid
flowchart LR
    A["Air handling unit"] -->|"feeds"| B["Terminal unit"]
    B -->|"has point"| C["Temperature sensor"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

This Thompson Axiomata fork follows [BrickSchema/Brick](https://github.com/BrickSchema/Brick) at [`104c81a9aa`](https://github.com/BrickSchema/Brick/commit/104c81a9aaefaf2d5e5eff7ca5b6c218da35afe7). The diagram and links are independent additions by Brent Alexander Thompson, [Thompson Axiomata LLC](https://thompsonaxiomata.com/). [Explore the Atlas](https://thompsonaxiomata.com/atlas/).

---

# Brick

[![Build Status](https://github.com/BrickSchema/Brick/workflows/Build/badge.svg)](https://github.com/BrickSchema/Brick/actions)
[![Python 3.6](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/release/python-360/)

Brick is an open-source, BSD-licensed development effort to create a uniform schema for representing metadata in buildings. Brick has three components:

* An RDF class hierarchy describing the various building subsystems and the entities and equipment therein
* A minimal, principled set of relationships for connecting these entities together into a directed graph representing a building
* A method of encapsulation for composing complex components from a set of lower-level ones

The official Brick website, [http://brickschema.org/](http://brickschema.org/), contains documentation and other information about the Brick schema.

This repository tracks the main schema development of Brick.


## Discussion

Discussion takes place primarily on the Brick User Forum: [https://groups.google.com/forum/#!forum/brickschema](https://groups.google.com/forum/#!forum/brickschema)

## Questions and Issues

If you have an issue with Brick's coverage, utility or usability, or any other Brick-related question:

1. First check the [Brick user forum](https://groups.google.com/forum/#!forum/brickschema) and the [Brick issue tracker](https://github.com/BuildSysUniformMetadata/Brick/issues)
   to check if anyone has asked your question already.
2. If you find a previously submitted issue that closely mirrors your own, feel free to jump in on the conversation. Otherwise, please file a new issue or submit a new thread on the forum.

## Examples

The `examples/` directory contains executable code samples with extensive documentation that introduce Brick concepts and idioms.

- `example1`: getting familiar with RDFlib, namespaces, Brick models and when and when not to import the Brick ontology definition
- `simple_apartment`: uses Python to programmatically build a Brick model of a small apartment
- `g36`: contains Brick implementations of several figures from ASHRAE Guideline 36

## Versioning

Brick uses a semantic versioning scheme for its version numbers: `major.minor.patch`. The [releases page](https://github.com/BrickSchema/Brick/releases) contains links to each published Brick release for easy download.

We target a minor version release (e.g. `1.1`, `1.2`, `1.3`) roughly every 6 months. Minor releases will contain largely backwards-compatible extensions and new features to the ontology. Due to the significance of these changes, minor releases will be developed in their own branch; PRs for those releases will be merged into the minor version branch, and then ultimately merged into the main branch when the minor release is published.

Patch releases (e.g. `1.2.1`, `1.2.2`) contain smaller, incremental, backwards-compatible changes to the ontology. Commits and PRs for the next patch release will be merged directly into `master`. Every evening, a `nightly` build is produced containing the latest commits. **There may be bugs or errors in the nightly release**, however these bugs will be removed by the time a patch release is published.

## How To Contribute

See [CONTRIBUTING.md](https://github.com/BrickSchema/Brick/blob/master/CONTRIBUTING.md)

## Tests

Tests go in the `tests/` directory and should be implemented using [pytest](https://pytest.readthedocs.io/en/latest/getting-started.html#getstarted).
[`tests/test_inference.py`](https://github.com/BrickSchema/Brick/blob/master/tests/test_inference.py) is a good example.

Run tests by executing `pytest` or `make test` in the top-level directory of this repository.
* Before running `pytest` the Brick.ttl file needs to be created using either `make` or `python generate_brick.py`.

## Python Framework

Rather than getting lost in the Sisyphean bikeshedding of how to format everything as YAML, we're
just using Python dictionaries so we don't have to worry about any (well, not that much) parsing logic.

For now, the code is the documentation. Look at `bricksrc/equipment.py`, `bricksrc/point.py`, etc. for examples and how to add to each of the class hierarchies.

## Other Tools

### Version Comparison

We can track the different classes between versions. The below scripts produces comparison files.
- `python tools/compare_versions/compare_versions.py --oldbrick 1.0.3 https://brickschema.org/schema/1.0.3/Brick.ttl --newbrick 1.1.0 ./Brick.ttl`

It will produce three files inside `history/{old_version}-{new_version}`.
- `added_classes.txt`: A list of new classes introduced in the current version compared to the previous version.
- `removed_classes.txt`: A list of old classes removed in the current version compared to the previous version.
- `possible_mapping.json`: A map of candidate classes that can replace removed classes. Keys are removed classes and the values are candidate correspondants in the new vesion.


---

*The Brick Development Team was initiated to produce a unified metadata schema for resources in buildings in early 2016. The team consists of members from IBM; Carnegie Mellon University; University of California, Berkeley; University of California, Los Angeles; University of California, San Diego; University of Virginia and University of Southern Denmark.*
