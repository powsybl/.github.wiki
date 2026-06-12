# Roadmap - 2026
## General information

Release trains expected in 2026 in March, June, October and December. 

powsybl-core Release Candidates schedule (subject to modification):
- 03/19/2026 2026.0
- 06/18/2026 2026.1
- 09/24/2026 2026.2
- 11/26/2026 2026.3

More details for the June release train [here](https://github.com/orgs/powsybl/projects/48).


New versions of XIIDM/JIIDM:
- 1.16 in dependencies 2026.0.0 (March release)
- 1.17 in dependencies 2026.1.0 (June release)

## Documentation
- Improve all README files and the README of the organization.
- Complete TODO parts


## Raising awareness around PowSyBl
- PowSyBl bootcamp in Paris (06/16/2026)
- LFE Summit (September 15th-16th in Berlin)
- Recurrent call for webinars

## powsybl-core

### Model / APIs

<details>
<summary>2026.0.0</summary>

* [2026.0.0] Make IIDM objects properties bearers [Issue](https://github.com/powsybl/powsybl-core/issues/3518)
* [2026.0.0] Model multiple active operational limits group of an `OperationalLimitsGroups` [Parent issue](https://github.com/powsybl/powsybl-core/issues/3703)
* [2026.0.0] Rename DanglingLine to BoundaryLine [issue](https://github.com/powsybl/powsybl-core/issues/2850)
* [2026.0.0] Add distributedActivePower in SA results ([PR](https://github.com/powsybl/powsybl-core/pull/3789))
- [2026.0.0] Operator strategies in DC Sensitivity Analysis ([PR](https://github.com/powsybl/powsybl-core/pull/3670))
</details>

<details open>
<summary>2026.1.0</summary>

* [2026.1.0] PQU diagram modeling [Issue](https://github.com/powsybl/powsybl-core/issues/3511)
* [2026.1.0] Short circuit: support single-phase and two-phase computation [parent issue](https://github.com/powsybl/powsybl-core/issues/3525)
* [2026.1.0] Limit reduction API: be able to increase or ignore a limit [PR](https://github.com/powsybl/powsybl-core/pull/3856)
* [2026.1.0] Model protection limits [PR](https://github.com/powsybl/powsybl-core/pull/3920)
* [2026.1.0] Short-circuit simulations: add extensions on homopolar data for asymmetrical simulations [PR](https://github.com/powsybl/powsybl-core/pull/3729)
* [2026.1.0] Add resistance to DC switch [PR](https://github.com/powsybl/powsybl-core/pull/3863)
* [2026.1.0] Handle connectable objects (Battery, Generator, VSC...) voltage regulation in a common object [PR](https://github.com/powsybl/powsybl-core/pull/3699)

</details>

<details>
<summary>2026.2.0</summary>

* [2026.2.0] Reduce network and build equivalence (classic power system Ward methodology), POC work started in [powsybl-incubator](https://github.com/powsybl/powsybl-incubator/tree/main/simulator/network-reduction)
* [2026.2.0] Improve sensitivity API to support multi component computation [PR](https://github.com/powsybl/powsybl-core/pull/3773)
* [2026.2.0] PQU diagram serialization [Issue](https://github.com/powsybl/powsybl-core/issues/3944)
* [2026.2.0] Protection limits serialization [Issue](https://github.com/powsybl/powsybl-core/issues/3946)

</details>

<details>
<summary>To be defined for 2026</summary>

* [2026..] Contingency screening security analysis (dynamic and static security analysis by contingency) [PR](https://github.com/powsybl/powsybl-core/pull/3871)
* [2026..] `OverloadManagemenSystem` evolution (add tempo fields)
* [2026..] Model monitoring limits [Parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
* [2026..] Raise several limits (with and without reduction if the two are different) after a loadflow or security analysis [Parent issue](https://github.com/powsybl/powsybl-core/issues/3702)
* [2026..] Network segmentation into electrically coherent zones
* [2026..] Serialize network variants
* [2026..] Topology network modification for long-term studies
* [2026..] Model SSSCs [Issue](https://github.com/powsybl/powsybl-core/issues/3503)
* [2026..] Model TCSC [Issue](https://github.com/powsybl/powsybl-core/issues/3955)
* [2026..] Save switches status before/after a loadflow (for DynaFlow) [Issue](https://github.com/powsybl/powsybl-core/issues/3417)
* [2026 ?] Security Analysis PreContingencyResult: support per component result status [Issue](https://github.com/powsybl/powsybl-core/issues/3156).
* [2026 ?] New conditions involving countries and maybe subnetworks (work with open RAO repository) [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1067).
</details>


### Conversions

<details>
<summary>2026.0.0</summary>
* [2026.0.0] CGMES: export should not alterate the network [PR](https://github.com/powsybl/powsybl-core/pull/3776)
</details>

<details open>
<summary>2026.1.0</summary>

* [2026.1.0] CGMES 3.0: work on missing data, check bugs, validation
* [2026.1.0] Improve BIIDM import [PR](https://github.com/powsybl/powsybl-core/pull/3804) 
* [2026.1.0] PowerFactory import improvement 
* [2026.1.0] Import DC switch from PowerFactory DGS files. [Issue](https://github.com/powsybl/powsybl-core/issues/3827) [Draft PR](https://github.com/powsybl/powsybl-core/pull/3869)

</details>

<details>
<summary>To be defined for 2026</summary>

* [2026..] CGMES 3.0: missing data, check bugs, validation
* [2026..] CGMES: manage DC switch with built-in resistance
* [2026..] Full UCTE export [Issue](https://github.com/powsybl/powsybl-core/issues/3191)
* [2026..] PowerFactory: import detailed DC data.
* [2026..] PowerFactory: updated export.
* [2026..] PowerFactory: management of line segments.
* [2026..] PowerFactory: validation of implemented support for medium voltage loads, external grids, transformer stations, lines connected only at one end (reference cases are required to prepare PR with unit tests).

</details>


### New version of XIIDM/JIIDM/BIIDM

<details>
<summary>iidm 1.16</summary>

* [iidm 1.16] Add properties for any IIDM object
* [iidm 1.16] Model multiple active operational limits group of an `OperationalLimitsGroups` [Parent issue](https://github.com/powsybl/powsybl-core/issues/3703)
* [iidm 1.16] Rename DanglingLine to BoundaryLine

</details>


<details open>
<summary>iidm 1.17</summary>

* [iidm 1.17] Add data to model DC circuit breakers with a new `r` attribute (resistance) in DcSwitch.

</details>


<details>
<summary>iidm 1.18</summary>

* [iidm 1.18] PQU diagram for reactive limits
* [iidm 1.18] Have a Connectable common object for voltage regulation
* [iidm 1.18] Low limits for protection limits

</details>

<details>
<summary>To be defined for 2026+</summary>

* [2026..] Limits: monitoring limits model[parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
* [2026..] Power Transfer Corridor model [Issue](https://github.com/powsybl/powsybl-core/issues/3957)
* [2026..] SSSC model [Issue](https://github.com/powsybl/powsybl-core/issues/3503)
* [2026..] TCSC model [Issue](https://github.com/powsybl/powsybl-core/issues/3955)
* [2026..] Limits: TATL dependent on pre-contingency loading
* [2026..] `OverloadManagemenSystem` evolution (add tempo fields)
* [2026..] Add a check on minQ and maxQ for reactive capability curve in IIDM [PR](https://github.com/powsybl/powsybl-core/pull/3648)
</details>


## powsybl-open-loadflow

<details>
<summary>2026.0.0</summary>

- [2026.0.0] Check for violations among multiple active operational limits groups of an `OperationalLimitsGroups` [Parent issue](https://github.com/powsybl/powsybl-core/issues/3703)
- [2026.0.0] First implementation of AC DC load flow with DC detailed components for single synchronous component ([PR](https://github.com/powsybl/powsybl-open-loadflow/pull/1302))
- [2026.0.0] Operator strategies in DC Sensitivity Analysis ([PR](https://github.com/powsybl/powsybl-open-loadflow/pull/1326))
- [2026.0.0] Support of new conditions and actions for operator strategies ([filtered condition](https://github.com/powsybl/powsybl-open-loadflow/pull/1337), [threshold condition](https://github.com/powsybl/powsybl-open-loadflow/pull/1330), [three windings transformer terminal connection action](https://github.com/powsybl/powsybl-open-loadflow/pull/1338))
- [2026.0.0] HVDC AC emulation outer loop for AC calculation and DC calculation

</details>

<details open>
<summary>2026.1.0</summary>

- [2026.1.0] Limit reduction API: be able to increase or ignore a limit [Parent issue](https://github.com/powsybl/powsybl-core/issues/3706)
- [2026.1.0] Take into account newly added DcSwitch resistance [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1371)

</details>

<details>
<summary>2026.2.0</summary>

- [2026.2.0] Handle new voltage regulation modes for generators [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1354)
- [2026.2.0] Handle protection limits with serialization [Core issue](https://github.com/powsybl/powsybl-core/issues/3946)
- [2026.2.0] Sensitivity analysis: run on all components [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1221)

</details>

<details>
<summary>To be defined for 2026</summary>
- [2026] Raise several limits (with and without reduction if the two are different) after a loadflow or security analysis [Parent issue](https://github.com/powsybl/powsybl-core/issues/3702)
- [2026] SA: support DanglingLine action [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1102)
- [2026] SA: support PercentChangeLoadAction [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1128)
- [2026] SA: Security Analysis Listener [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1266)
- [2026] Coupled AC-DC grids resolution
- [2026] Improve DC sensitivity analysis with HVDC in AC emulation [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1293)
- [2026] Detailed HVDC model support [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1245)
- [2026] Support new conditions introduced in powsybl-core: active power monitoring condition and composite condition with boolean operator
- [2026] SA results: raise new kind of violations: monitoring limits [Parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
</details>

<details>
<summary>To be defined for 2027+</summary>

- Support of operator strategies in contingency context none (preventive operator strategy).
- Improve performances of incremental graph connectivity for security analysis with operator strategies.
- [Best effort] Asymmetrical calculations for transformers.
- Optional approximations to accelerate Security Analysis (ex [PR](https://github.com/powsybl/powsybl-open-loadflow/pull/1164))
- Tools to detect (and optionally correct) inconsistent voltage targets (a possibly useful byproduct of our effort to robustify remote control) - [PR](https://github.com/powsybl/powsybl-open-loadflow/pull/1115)
- Improved HVDC & TCSC simulation & actions/operator strategies

</details>


## powsybl-diagram

<details>
<summary>2026.0.0</summary>

* [2026.0.0][single-line-diagram] Display tee-points inside voltage levels [PR](https://github.com/powsybl/powsybl-diagram/pull/728)
* [2026.0.0][network-area-diagram] Enrich the metadata to allow the SVG creation from metadata only [Issue](https://github.com/powsybl/powsybl-diagram/issues/762)
* [2026.0.0][network-area-diagram] Implementation of the Atlas2 algorithm to optimize NAD layout [PR](https://github.com/powsybl/powsybl-diagram/pull/721)
</details>

<details open>
<summary>2026.1.0</summary>

* [2026.1.0][network-area-diagram] Enrich the metadata to allow the SVG creation from metadata only [Issue](https://github.com/powsybl/powsybl-diagram/issues/762)
* [2026.1.0][single-line diagram] Improve multi-substation diagram performance (snakeline drawing algorithm in particular) [PR](https://github.com/powsybl/powsybl-diagram/pull/730)
* [2026.1.0][single-line diagram] Display feeder information on 3WT legs that are included in the displayed voltage level [PR](https://github.com/powsybl/powsybl-diagram/pull/761)
* [2026.1.0][single-line diagram] Add documentation [Issue](https://github.com/powsybl/powsybl-diagram/issues/735)
</details>


<details>
<summary>To be defined for 2026+</summary>

* [2026..] Allow better diagram customization for Java users [Issue](https://github.com/powsybl/powsybl-diagram/issues/610)
* [2026..][nework-area-diagram] Add generator subtypes icons [PR](https://github.com/powsybl/powsybl-diagram/pull/699)
* [single-line diagram] Expose SLD cells
* [network-area diagram] Performance evaluation
    - Performance optimization POC for displaying huge networks (in powsybl-diagram-viewer mostly, possibly with some required changes in powsybl-diagram)
</details>


## powsybl-network-viewer

<details>
<summary>2026.0.0</summary>

* [2026.0.0][network-area-diagram] Create SVG from metadata
* [2026.0.0][network-area-diagram] Create SVG from metadata depending on zoom level
</details>

<details open>
<summary>2026.1.0</summary>

* [2026.1.0][network-area-diagram] Create a SVG specifically for the visible pan to enlighten it
</details>

## powsybl-dynawo

<details>
<summary>2026.0.0</summary>

* [2026.0.0] Model multiple active operational limits group of an `OperationalLimitsGroups` [Parent issue](https://github.com/powsybl/powsybl-core/issues/3703)
* [2026.0.0] Manage additional IIDM extensions and network modifications before network export [PR](https://github.com/powsybl/powsybl-dynawo/pull/631)
* [2026.0.0] Handle Prefix parameters [PR](https://github.com/powsybl/powsybl-dynawo/pull/544)

</details>

<details open>
<summary>2026.1.0</summary>
* [2026.1.0] [DynaWaltz/DynaSwing] properly handle dynawo versions

</details>

<details>
<summary>To be defined for 2026</summary>

* [DynaFlow] Review and develop missing features of loadflow API
* [DynaWaltz] Management of parameters and database
* [DynaSwing] New calculation type: time-critical calculations
* [DynaSwing] Integrate new models
* [All] export dynawo' input IIDM with dynamic choice of topology kind depending on the needs
* `OverloadManagemenSystem` evolution with new version IIDM: use tempo fields
</details>

<details>
<summary>2026+</summary>

* Python api improvements to run calculations more easily
* Evaluating and analyzing performance on a real network
</details>


## powsybl-entsoe

<details>
<summary>2026.0.0</summary>

* [2026.0.0] Add ReportNode French translations [PR](https://github.com/powsybl/powsybl-entsoe/pull/232)
* [2026.0.0] Add Full Line Decomposition methodology to flow decomposition module ([PR](https://github.com/powsybl/powsybl-entsoe/pull/228))
</details>


## powsybl-open-rao

<details>
<summary>2026.0.0</summary>

- [2026.0.0] New MIP generator constraints in MARMOT, the time-coupled module
- [2026.0.0] Computation unit aligned with objective function
- [2026.0.0] Handle German point-to-point HVDC equivalent model
- [2026.0.0] Cumulative effect of RA limitation in the multi-curative optimisation in second preventive

</details>

<details>
<summary>2026.1.0</summary>

- [2026.1.0] Multithreading on the time-coupled module MARMOT
- [2026.1.0] MARMOT refactoring : improve performance, memory usage, constraints defined
- [2026.1.0] Improve MARMOT reusability :  introduction of an optional MarmotParameters extension
- [2026.1.0] ICS Importer refactoring, used to generate time-coupled inputs for MARMOT
- [2026.1.0] Extract post rao computation pst-regulation algorithm in a specific module
- [2026.1.0] Add report nodes on modules ra-optimisation, pst-regulation


</details>

<details>
<summary>2026.2.0</summary>

- [2026.2.0] Fix and unify isSecure RaoResult API method
- [2026.2.0] New MIP generator constraints in MARMOT, the time-coupled module
- [2026.2.0] Integrate OperatorStrategy from OpenLoadFlow into OpenRAO

</details>


<details>
<summary>To be defined for 2026+</summary>

- [2026+] Implement counter-trade actions in LP (with merit order and or proportional glsk redistributing overflows)
[Issue](https://github.com/powsybl/powsybl-open-rao/issues/1267)
- [2026+] RaoResult refactoring
[Issue](https://github.com/powsybl/powsybl-open-rao/issues/1721)
- [2026+] Add report nodes on other modules than ra-optimisation, pst-regulation
[Issue](https://github.com/powsybl/powsybl-open-rao/issues/1753)

</details>



## pypowsybl

<details>
<summary>2026.0.0</summary>

- [2026.0.0] Update parameters and include FastRao parameters
- [2026.0.0] Specify purpose of GLSK file
- [2026.0.0] Add scalable network modifications [pypowsybl#816](https://github.com/powsybl/pypowsybl/issues/816)  
- [2026.0.0] Model PQU diagram [Issue](https://github.com/powsybl/pypowsybl/issues/1122)
- [2026.0.0] Make FastRAO parameters available [Issue](https://github.com/powsybl/pypowsybl/issues/1093)
- [2026.0.0] Add CgmesDlImport postprocessor [PR](https://github.com/powsybl/pypowsybl/pull/1038)

</details>

<details open>
<summary>2026.1.0</summary>

- [2026.1.0] Add DcSwitch to PyPowSyBl [Issue](https://github.com/powsybl/pypowsybl/issues/1176).
- [2026.1.0] To be confirmed: experimental Python-based optimal power flow algorithm for AC-DC grids. Issue to be created.
- [2026.1.0] RAO : Add Marmot runner to PyPowSyBl [Issue](https://github.com/powsybl/pypowsybl/issues/1203).
- [2026.1.0] RAO : Display CRAC content with dataframes [Issue](https://github.com/powsybl/pypowsybl/issues/1146).
- [2026.1.0] RAO : Import NC profile CRAC in pypowsybl [Issue](https://github.com/powsybl/pypowsybl/issues/1202).

</details>

<details>
<summary>2026.2.0</summary>

- [2026.2.0] Check feasability to upgrade to java 23
- [2026.2.0] RAO : Create CRAC from API
 [Issue](https://github.com/powsybl/pypowsybl/issues/1162).

</details>

<details>
<summary>To be defined for 2026+</summary>

- [2026..] Clean some deprecated code (list and breaking changes to check to be determined)  
- [2026..] Dynawo: add margin calculation [Issue](https://github.com/powsybl/pypowsybl/issues/1136)
- [2026..] Dynawo: add Security analysis [Issue](https://github.com/powsybl/pypowsybl/issues/1135)
- [2026..] Write documentation on internal mechanics of Pypowsybl
- [2026..] Security analysis: update the `StateMonitor`
- [2026..] Security analysis: distinguish and filtering violations types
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
<summary>2026.1.0</summary>

- [2026.0.0] Update jackson dependency [PR](https://github.com/powsybl/powsybl-core/pull/3697)
- [2026.0.0] Update several dependencies [PR](https://github.com/powsybl/powsybl-core/pull/3627), [PR](https://github.com/powsybl/powsybl-core/pull/3628), [PR](https://github.com/powsybl/powsybl-core/pull/3660), [PR](https://github.com/powsybl/powsybl-core/pull/3580)
</details>

<details>
<summary>2026</summary>

- [2026] Replace graphviz builder dependency with JGraphT [PR](https://github.com/powsybl/powsybl-core/pull/3599)
</details>