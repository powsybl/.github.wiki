## General information

Next release trains expected in 2025 in March, June, October and December. More detailed for the next release train in [powsybl-core pages](https://github.com/powsybl/powsybl-core/releases).

Latest version of XIIDM/JIIDM: 1.13 in dependencies 2024.2.0.

## Documentation
- Improve all README files and the README of the organization.
- UX audit of web site.

## LFE security audit (Q4 2024)--> independent training
- https://training.linuxfoundation.org/training/developing-secure-software-lfd121/ (in English, open)


## Raising awareness around PowSyBl
- Next webinar to be scheduled in 2025

## powsybl-core

### APIs

<details open>
<summary>2025.1.0</summary>

* [Expected 2025.1.0] Security Analysis PreContingencyResult: support per component result status (https://github.com/powsybl/powsybl-core/issues/3156).

</details>

<details>
<summary>2025+</summary>

* [Expected 2025+] Topology network modification for long-term studies

</details>

<details>
<summary>To be defined</summary>

* Shunt compensator regulation action.

* Contingency context specific with a list of contingency ids.

* New conditions involving countries and maybe subnetworks (https://github.com/powsybl/powsybl-open-rao/issues/1067).

* Operational limits override for the security analysis that only relies on limits defined in IIDM networks.

* Security analysis results with connected and disconnected elements (linked to automation system tripping).

* Security analysis with multi loadflow providers.

</details>



### Conversions

<details open>
<summary>2025.1.0</summary>

* [Expected 2025.1.0] CGMES: deprecate extension for control areas, use IIDM native class.

</details>

<details>
<summary>2025+</summary>

* [Expected 2025+] CGMES export (not relying on properties)

* [Expected 2025+] CGMES import/export unit tests (to avoid CI performance issue)

* [Expected 2025+] CGMES: updated import with SSH and TP only.

* [Expected 2025+] CGMES: import of EQ and multiple SSH, TP and SV profiles using variants.

* [Expected 2025+] New import/export update API.

* [Expected 2025+ ?] PSSE: support of node/breaker topology.

* [Expected 2025+ ?] PowerFactory: updated export.

* [Expected 2025+ ?] PowerFactory: management of line segments.

* [Expected 2025+ ?] PowerFactory: validation of implemented support for medium voltage loads, external grids, transformer stations, lines connected only at one end (reference cases are required to prepare PR with unit tests).

* [Expected 2025+ ?] PSSE: full export.

</details>



### New version of XIIDM/JIIDM/BIIDM

<details>
<summary>iidm 1.14</summary>

* [iidm 1.14] Solved tap position and solved section count (https://github.com/powsybl/powsybl-core/pull/2978).

* [iidm 1.14] Several extensions of the same class for the same extendable.

* [iidm 1.14] New automaton systems.

* [iidm 1.14] Add a check on minQ and maxQ for reactive capability curve in IIDM.

* [iidm 1.14] Boolean to activate/deactivate regulation for SVC (https://github.com/powsybl/powsybl-core/issues/2790) without using `OFF` mode (same issue for phase tap changers). 

* [iidm 1.14] Improved HVDC model (exact scope to be refined)

</details>


<details>
<summary>2025+</summary>

* [Expected 2025+] Improve binary JIIDM import (beta feature right now).
* [Expected 2025+] Power Transfer Corridor model
* [Expected 2025+] TCSC model
* [Expected 2025+] Limits: TATL dependent on pre-contingency loading

</details>



### Refactoring

<details>
<summary>2025+</summary>

* TBD

</details>


## powsybl-open-loadflow

<details open>
<summary>2025.1.0</summary>

* [Expected 2025.1.0] Security Analysis: custom redistribution of injections lost by the contingency (https://github.com/powsybl/powsybl-open-loadflow/issues/1099).
* [Expected 2025.1.0] ContingencyLoadFlowParameters extension support in Security Analysis (https://github.com/powsybl/powsybl-open-loadflow/pull/1156).
* [Expected 2025.1.0] LfAction refactoring and area interchange target action support (https://github.com/powsybl/powsybl-open-loadflow/pull/1172).
* [Expected 2025.1.0] Support outerLoopNames parameter in DC Load Flow (https://github.com/powsybl/powsybl-open-loadflow/pull/1159).

</details>

<details>


<details open>
<summary>2025.2.0</summary>

* [Expected 2025.2.0] Improved HVDC model (exact scope to be refined, see also iidm 1.14)
</details>

<details>

<details>
<summary>2025+</summary>

* [Expected 2025+] Fast Decoupled AC Newton-Raphson
* [Expected 2025+] Plugin mechanism to describe custom balancing / power shifts (https://github.com/powsybl/powsybl-open-loadflow/issues/979)
* [Expected 2025+] Improved HVDC & TCSC simulation & actions/operator strategies

</details>

<details>
<summary>To be defined</summary>

* Support of operator strategies in contingency context none (preventive operator strategy).

* Improve performances of incremental graph connectivity for security analysis with operator strategies.

* [Best effort] Asymmetrical calculations for transformers.

* Add a new fast DC security analysis using the fast DC N-k computation engine

* Model actions in the fast DC N-k computation engine, starting with PST actions, then the other action types

</details>



## powsybl-diagram

<details open>
<summary>2025.1.0</summary>

* [Expected 2025.1.0][network-area diagram] Performance evaluation:

    - Implement a new forced layout implementation based on Atlas Force 2 --> open PR to be reviewed performance and quality-wise

    - Performance optimization POC for displaying huge networks (in powsybl-diagram-viewer mostly possibly with some required changes in powsybl-diagram)

* [Expected 2025.1.0][network-area diagram] Represent subnetworks

</details>

<details>
<summary>2025.2.0</summary>

* [Expected 2025.2.0] Allow better diagram customization for Java users

* [Expected 2025.2.0][pypowsybl][powsybl-diagram] Allow better diagram customization for pypowsybl users

</details>

<details>
<summary>2025.4.0</summary>

* [Expected 2025.4.0][single-line diagram] Display feeder information on 3WT legs that are included in the displayed voltage level

</details>





## powsybl-network-viewer

<details open>
<summary>2025.1.0</summary>

- [Expected 2025.1.0] Dynamically display/erase voltage levels in NAD

</details>

<details>
<summary>2025.3.0</summary>

- [Expected 2025.3.0] Allow users to bend lines in NAD

</details>


## powsybl-dynawo

<details open>
<summary>2025.1.0</summary>

* [Expected 2025.1.0] Add margin calculation

</details>


<details>
<summary>To be defined</summary>

* Evaluating and analyzing performance on a real network.

</details>


## powsybl-entsoe

<details>
<summary>2025+</summary>

* [Expected 2025+] open-loadflow GLSK balance adjustment plugin (https://github.com/powsybl/powsybl-entsoe/issues/137)

</details>


## powsybl-open-rao

<details open>
<summary>2025.1.0</summary>

- [2025.1.0] Support for inter-temporal constraints and counter-trading remedial actions. FastRAO, a heuristic RAO implementation. 

</details>


## pypowsybl

<details>
<summary>To be defined</summary>

* C++ refactoring.

</details>


## pypowsybl-jupyter

<details>
<summary>To be defined</summary>

* TBD

</details>
