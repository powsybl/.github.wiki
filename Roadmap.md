# [WIP] Roadmap - 2026
## General information

Release trains expected in 2026 in March, June, October and December. More details for the release train in March [here](https://github.com/orgs/powsybl/projects/43).

New versions of XIIDM/JIIDM:
- 1.16 in dependencies 2026.0.0 (March)
- 1.17 to determine

## Documentation
- Improve all README files and the README of the organization.
- Complete TODO parts


## Raising awareness around PowSyBl
- to complete

## powsybl-core

### Model / APIs

<details open>
<summary>2026.0.0</summary>

* [2026.0.0] Make IIDM objects properties bearers [Issue](https://github.com/powsybl/powsybl-core/issues/3518)
* [2026.0.0] PQU diagram modeling [Issue](https://github.com/powsybl/powsybl-core/issues/3511)
* [2026.0.0] Handle connectable objects (Battery, Generator, VSC...) voltage regulation in a common object [Issue](https://github.com/powsybl/powsybl-core/issues/3618)
* [2026.0.0] Renewable energy regulation law [Issue](https://github.com/powsybl/powsybl-core/issues/3618)
* [2026.0.0] Short circuit: support single-phase and two-phase computation [Issue](https://github.com/powsybl/powsybl-core/issues/3525)
* [2026.0.0] Improve sensitivity API to support multi component computation [Issue](https://github.com/powsybl/powsybl-core/issues/3626)
* [2026.0.0] Model multiple active operational limits group of an `OperationalLimitsGroups` [Parent issue](https://github.com/powsybl/powsybl-core/issues/3703)
</details>

<details>
<summary>2026.1.0</summary>

* [2026.1.0] Model protection limits [Issue](https://github.com/powsybl/powsybl-core/issues/3380)
* [2026.1.0] Raise several limits (with and without reduction if the two are different) after a loadflow or security analysis [Parent issue](https://github.com/powsybl/powsybl-core/issues/3702)
* [2026.1.0] Limit reduction API: be able to increase or ignore a limit [Issue](https://github.com/powsybl/powsybl-core/issues/3706)
* `OverloadManagemenSystem` evolution (add tempo fields, actions chronology)
</details>

<details>
<summary>2026.2.0</summary>

* [2026.2.0] Reduce network and build equivalence (classic power system Ward methodology), POC work started in [powsybl-incubator](https://github.com/powsybl/powsybl-incubator/tree/main/simulator/network-reduction)

</details>

<details>
<summary>To be defined for 2026</summary>

* [2026..] Model monitoring limits [Parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
* [2026..] Limits: raise alert for new monitoring limit violations [Parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
* [2026..] Hybrid security analysis (dynamic and static security analysis by contingency)
* [2026..] Short-circuit simulations: add extensions on homopolar data for asymmetrical simulations
* [2026..] Network segmentation into electrically coherent zones
* [2026..] Serialize network variants
* [2026..] Topology network modification for long-term studies
* [2026..] Model SSSCs [Issue](https://github.com/powsybl/powsybl-core/issues/3503)
* [2026..] Model TCSC
* [2026..] Save switches status before/after a loadflow
* [2026 ?] Security Analysis PreContingencyResult: support per component result status [Issue](https://github.com/powsybl/powsybl-core/issues/3156).
* [2026 ?] New conditions involving countries and maybe subnetworks (work with open RAO repository) [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1067).
</details>


### Conversions

<details open>
<summary>2026.0.0</summary>

* [2026.0.0] CGMES: export should not alterate the network [Issue](https://github.com/powsybl/powsybl-core/issues/3632)
* [2026.0.0] Add a check on minQ and maxQ for reactive capability curve in IIDM [MR](https://github.com/powsybl/powsybl-core/pull/3648)

</details>

<details>
<summary>To be defined for 2026</summary>

* [2026..] CGMES 3.0: missing data, check bugs, validation
* [2026..] Improve BIIDM import (beta feature)
* [2026..] PSSE: full export.
* [2026..] Full UCTE export
* [2026..] PowerFactory: updated export.
* [2026..] PowerFactory: management of line segments.
* [2026..] PowerFactory: validation of implemented support for medium voltage loads, external grids, transformer stations, lines connected only at one end (reference cases are required to prepare PR with unit tests).

</details>


### New version of XIIDM/JIIDM/BIIDM

<details open>
<summary>iidm 1.16</summary>

* [iidm 1.16] Add properties for any IIDM object
* [iidm 1.16] PQU diagram modeling
* [iidm 1.16] Have a Connectable common object for voltage regulation [Issue](https://github.com/powsybl/powsybl-core/issues/3618)
* [iidm 1.16] Limits: monitoring limits model[parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
* [iidm 1.16] Model multiple active operational limits group of an OperationalLimitsGroups` [Parent issue](https://github.com/powsybl/powsybl-core/issues/3703)

</details>


<details>
<summary>iidm 1.17</summary>

* [iidm 1.17] `OverloadManagemenSystem` evolution (add tempo fields, actions chronology)

</details>

<details>
<summary>To be defined for 2026+</summary>

* [2026..] Power Transfer Corridor model
* [2026..] SSSC model [Issue](https://github.com/powsybl/powsybl-core/issues/3503)
* [2026..] TCSC model
* [2026..] Limits: TATL dependent on pre-contingency loading

</details>


## powsybl-open-loadflow

<details open>
<summary>2026.0.0</summary>

- [2026.0.0] SA results: raise new kind of violations: monitoring limits [Parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
- [2026.0.0] Check for violations within multiple active operational limits groups of an `OperationalLimitsGroups` [Parent issue](https://github.com/powsybl/powsybl-core/issues/3703)

</details>

<details>
<summary>2026.1.0</summary>

- [2026.1.0] SA results: raise all the element limits, not just the most restrictive ones after a loadflow or security analysis [Parent issue](https://github.com/powsybl/powsybl-core/issues/3702)
- [2026.1.0] Sensitivity analysis: run on all components [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1221)

</details>

<details>
<summary>To be defined for 2026</summary>

- [2026 ??] Support new conditions introduced in powsybl-core: active power monitoring condition and composite condition with boolean operator
- [2026] SA: support DanglingLine action [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1102)
- [2026] SA: support PercentChangeLoadAction [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1128)
- [2026] SA: Security Analysis Listener [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1266)
- [2026] Coupled AC-DC grids resolution
- [2026] Improve DC sensitivity analysis with HVDC in AC emulation [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1293)
- [2026] Detailed HVDC model support [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1245)
- [2026] Sensitivity Analysis : support Operator Strategies (for open RAO purposes), maybe to relate to work for open RAO repository here: [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1067).
</details>

<details>
<summary>To be defined for 2027+</summary>

- Support of operator strategies in contingency context none (preventive operator strategy).
- Improve performances of incremental graph connectivity for security analysis with operator strategies.
- [Best effort] Asymmetrical calculations for transformers.
- Optional approximations to accelerate Security Analysis (ex [MR](https://github.com/powsybl/powsybl-open-loadflow/pull/1164))
- Tools to detect (and optionally correct) inconsistent voltage targets (a possibly useful byproduct of our effort to robustify remote control) - [MR](https://github.com/powsybl/powsybl-open-loadflow/pull/1115)
- Plugin mechanism to describe custom balancing / power shifts [MR](https://github.com/powsybl/powsybl-open-loadflow/issues/979)
- Improved HVDC & TCSC simulation & actions/operator strategies

</details>


## powsybl-diagram

<details open>
<summary>2026.0.0</summary>

* [2026.0.0][single-line-diagram] Display tee-points inside voltage levels [Issue](https://github.com/powsybl/powsybl-diagram/issues/683)
* [2026.0.0][nework-area-diagram] Add generator subtypes icons [MR](https://github.com/powsybl/powsybl-diagram/pull/699)
* [2026.0.0][single-line diagram] Display feeder information on 3WT legs that are included in the displayed voltage level [Issue](https://github.com/powsybl/powsybl-diagram/issues/686)
* [2026.0.0][network-area-diagram] Enrich the metadata to allow the SVG creation from metadata only [Issue](https://github.com/powsybl/powsybl-diagram/issues/762)
</details>

<details>
<summary>2026.1.0</summary>

* [2026.1.0][single-line diagram] Add documentation [Issue](https://github.com/powsybl/powsybl-diagram/issues/735)
* [2026.1.0][single-line diagram] Improve multi-substation diagram performance (snakeline drawing algorithm in particular) [MR](https://github.com/powsybl/powsybl-diagram/pull/730)
</details>

<details>
<summary>To be defined for 2026+</summary>

* [2026..] Allow better diagram customization for Java users [Issue](https://github.com/powsybl/powsybl-diagram/issues/610)
* [single-line diagram] Expose SLD cells
* [network-area diagram] Performance evaluation: [Issue](https://github.com/powsybl/powsybl-diagram/issues/693)
    - Implement a new forced layout implementation based on Atlas Force 2 --> open [MR](https://github.com/powsybl/powsybl-diagram/pull/721) to be reviewed performance and quality-wise
    - Performance optimization POC for displaying huge networks (in powsybl-diagram-viewer mostly possibly with some required changes in powsybl-diagram)
</details>


## powsybl-network-viewer

<details open>
<summary>2026.0.0</summary>

* [2026.0.0][network-area-diagram] Create SVG from metadata
* [2026.0.0][network-area-diagram] Create SVG from metadata depending on zoom level
</details>

<details>
<summary>2026.1.0</summary>

* [2026.1.0][network-area-diagram] Create a SVG specifically for the visible pan to enlighten it
</details>

## powsybl-dynawo

<details open>
<summary>2026.0.0</summary>

* [2026.0.0] Model multiple active operational limits group of an `OperationalLimitsGroups` [Parent issue](https://github.com/powsybl/powsybl-core/issues/3703)
</details>

<details>
<summary>2026.1.0</summary>

* `OverloadManagemenSystem` evolution with new version IIDM: use tempo fields, actions chronology

</details>

<details>
<summary>To be defined for 2026</summary>

* Evaluating and analyzing performance on a real network
* Update switches status before/after a loadflow
* Management of parameters and database
* Generic mapping and iidm extensions
* New calculation type: time-critical calculations
* Python api improvements to run calculations more easily

</details>


## powsybl-entsoe

<details open>
<summary>2026.0.0</summary>

* [2026.0.0] Add ReportNode French translations
</details>

<details>
<summary>To be defined for 2026</summary>

* [2026..] open-loadflow GLSK balance adjustment plugin (https://github.com/powsybl/powsybl-entsoe/issues/137)

</details>


## powsybl-open-rao

<details open>
<summary>2026.0.0</summary>

- [2026.0.0] Multithreading on the MARMOT intertemporal module
- [2026.0.0] Add new constraints to MARMOT intertemporal MIP
- [2026.0.0] Computation unit aligned with objective function
- [2026.0.0] Add report nodes on module ra-optimisation

</details>

<details>
<summary>To be defined for 2026+</summary>

- [2026+] Check feasibility for counter trading optimization (with merit order and or proportional glsk redistributing overflows)
- [2026+] Take into account RA Usage Limits in 2P Global Opt [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1088)
</details>



## pypowsybl

<details open>
<summary>2026.0.0</summary>

- [2026.0.0] Update parameters and include FastRao parameters
- [2026.0.0] Specify purpose of GLSK file
- [2026.0.0] Add scalable network modifications [pypowsybl#816](https://github.com/powsybl/pypowsybl/issues/816)  
- [2026.0.0] Model PQU diagram [Issue](https://github.com/powsybl/pypowsybl/issues/1122)
- [2026.0.0] Make FastRAO parameters available [Issue](https://github.com/powsybl/pypowsybl/issues/1093)
- [2026.0.0] Model PQU diagram [Issue](https://github.com/powsybl/pypowsybl/issues/1122)
- [2026.0.0] Add CgmesDlImport postprocessor [MR](https://github.com/powsybl/pypowsybl/pull/1038)

</details>

<details>
<summary>2026.2.0</summary>

- [2026.2.0] Check feasability to upgrade to java 23
</details>



<details>
<summary>To be defined for 2026+</summary>

- [2026..] Clean some deprecated code (list and breaking changes to check to be determined) 
- [2026..] Dynawo: add margin calculation [Issue](https://github.com/powsybl/pypowsybl/issues/1136)
- [2026..] Dynawo: add Security analysis [Issue](https://github.com/powsybl/pypowsybl/issues/1135)
- [2026..] Write documentation on internal mechanics of Pypowsybl
- [2026..] Security analysis: update the `StateMonitor`
- [2026..] Security analysis: distinguish and filtering violations types
- [2026..] Open RAO integration
- [2026..] Report nodes
- [2027+] C++ refactoring (to avoid powsybl Julia to depend on pypowsybl)
- Compilation optimization to accelerate some process (file upload, loadflow...)
- extensions in per units
</details>


## pypowsybl-jupyter

<details>
<summary>To be defined for 2026+</summary>

- [2026..] Complete notebook to showcase OpenRao (in pypowsybl-notebooks: [Issue](https://github.com/powsybl/pypowsybl-notebooks/issues/30))
</details>

## Technical tasks

<details open>
<summary>2026.0.0</summary>

- [2026.0.0] Update jackson dependency [MR](https://github.com/powsybl/powsybl-core/pull/3697)
- [2026.0.0] Update several dependencies [MR](https://github.com/powsybl/powsybl-core/pull/3627), [MR](https://github.com/powsybl/powsybl-core/pull/3628), [MR](https://github.com/powsybl/powsybl-core/pull/3660), [MR](https://github.com/powsybl/powsybl-core/pull/3580)
</details>

<details>
<summary>2026</summary>

- [2026] Replace graphviz builder dependency with JGraphT [MR](https://github.com/powsybl/powsybl-core/pull/3599)
</details>