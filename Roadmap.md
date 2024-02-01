Next release trains expected in 2024 in March, June, September and December. More detailed for the next release train in [powsybl-core pages](https://github.com/powsybl/powsybl-core/releases/tag/untagged-a5858b7e92cec631c04c).

New version of XIIDM/JIIDM expected for the June release train.

## Documentation
- Improve all README files and add a README for the organization.
- Update website.
- POC based on [xwiki](https://xwiki.com/en/).

## Security

### LFE audit

Audit paid for by the LFE

Decision on schedule to be made and communicated to J. Mertic: 
- After the RAO has been migrated (DONE)
- After the whole team has followed some basic training on this topic (TO DO)

**Does March 2024 seem to be ok ?**

### Independent training
- [Openclassrooms training](https://openclassrooms.com/fr/courses/1761931-securisez-vos-applications) here (in French): general knowledge about security
- [Percipio platform](https://rte.percipio.com/) (Rte internal): several short modules (~30mn) about security
- https://training.linuxfoundation.org/training/developing-secure-software-lfd121/ (in English, open)
- ... other available resources?

## Raising awareness around PowSyBl

Meeting with Dan Brown (LFE) - 29/01/2024

### General news

D. Brown will be able to advertise the xwiki when it is ready.

The LFE website will be updated with a video shot during the last LF Energy summit and featuring N.Omont.

### Possible activities to raise awareness around PowSyBl

D. Brown suggested several ideas:
- A 1h-long **webinar** (already done by other LFE projects) --> April "at the earliest"
- A **meet-up** event (heavy organization)
- Real-world **use cases** (with permission of end users)
- **Speaking proposals** in conferences
- **High-level topic** linked to PowSyBl

## powsybl-core

### APIs
- Limit reduction API for security analysis (https://github.com/powsybl/powsybl-core/issues/2751).
- Load flow results with connected and disconnected elements (linked to automation system tripping).
- Security analysis with multi loadflow providers.
- New Reporter API (https://github.com/powsybl/powsybl-core/issues/2191).
- Dynamic security analysis.
- Support of range actions (phase tap changer, hvdc and injection) for powsybl-open-rao.  

## Conversions
- New updated export API.
- PowerFactory: updated export.
- PowerFactory: management of line segments.
- PowerFactory: validation of implemented support for medium voltage loads, external grids, transformer stations, lines connected only at one end (reference cases are required to prepare PR with unit tests).
- Matpower: support of DC lines.
- PSSE: support of node/breaker topology.
- CGMES: preserve generator related data in export --> PRs ready for review
- CGMES: updated import with SSH and TP only.
- CGMES: import of EQ and multiple SSH, TP and SV profiles using variants.

### New version of XIIDM/JIIDM
- Generic area modeling in IIDM (version 1.13) for control area and automation systems (https://github.com/powsybl/powsybl-core/issues/2883).
- New automaton systems in IIDM (version 1.13).
- GLSKs in IIDM (version ?, requires first Generic area modeling in IIDM above). (https://github.com/powsybl/powsybl-core/issues/2884)
- New HVDC modeling for CGMES needs (version ?) - e.g. bipoles, DC grid with metallic ground return.
- Improve binary JIIDM import (beta feature right now).
- Topology network modification for long-term studies.
- Add a check on minQ and maxQ for reactive capability curve in IIDM (version ?)
- Power Transfer Corridor model (version ?)
- TCSC model (version ?)
- Limits: TATL dependent on pre-contingency loading (version ?)

## Refactoring
- Delete the `action` module, replaced by operator strategies.
- CGMES export (rely on properties).
- CGMES import/export unit tests (to avoid CI performance issue).

## powsybl-open-loadflow
- Support of operator strategies in contingency context none (preventive operator strategy).
- Multi synchronous component security analysis.
- Improve performances of incremental graph connectivity for security analysis with operator strategies.
- Fast restart for AI (https://github.com/powsybl/powsybl-open-loadflow/issues/949).
- Support of new limit reduction API in security analysis.
- Support of limit violation filter in security analysis.
- Refactor DC sensitivity analysis to extract a fast DC N-k computation engine
- Add a new fast DC security analysis using the fast DC N-k computation engine
- Model actions in the fast DC N-k computation engine, starting with PST actions, then the other action types
- Area Interchange Control in OuterLoop (requires powsybl-core Generic Area Model)
- Area Interchange Control using GLSKs (requires powsybl-core Generic Area Model & GLSKs)
- GLSK slack distribution & Area Interchange Control (requires iIDM update)
- Fast Decoupled AC Newton-Raphson (subject to project needs & timing)
- Improved HVDC & TCSC simulation & actions/operator strategies (subject to project needs & timing)

## powsybl-diagram
- [network-area diagram] Implement a new forced layout implementation based on Atlas Force 2 --> open PR to be reviewed
- [network-area diagram] Display power generation and power consumption by voltage level 
- [network-area diagram] Represent subnetworks
- [network-area-diagram] Use full X, Y coordinates as a layout (expected by end users, by mid-2024 if possible)
- [network-area diagram] Make diagram nodes movable (expected by end users, by mid-2024 if possible)
- [network-area diagram] Implement Jupyter widgets (not discussed during the 01/02/24 meeting, added afterwards)
- [single-line diagram] Allow the display of ground disconnectors --> available in v4.2.0!
- [single-line diagram] Draw multi-substation graph with a matrix layout --> beta feature in v4.2.0 for users to test out!
- [single-line diagram] Improve the bus connection bug fix
- [single-line diagram] Absorb technical debt and improve documentation
- [pypowsybl][powsybl-diagram] Allow better diagram customization for pypowsybl users

## powsybl-dynawo
- Evaluating and analyzing performance on a real network.
- Adding dynamic security analysis implementation through a new API in powsybl-core.
- Passing iidm objects instead of ids to build the mapping (ids can still be passed).

## powsybl-entsoe

## powsybl-open-rao
- Move to powsybl-core contingencies.
- Move to powsybl-core actions.

## pypowsbl
- C++ refactoring.
- Run open-rao.

