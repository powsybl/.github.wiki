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

<details>
<summary>2026.1.0</summary>

* [2026.1.0] PQU diagram modeling [Issue](https://github.com/powsybl/powsybl-core/issues/3511)
* [2026.1.0] Short circuit: support single-phase and two-phase computation [parent issue](https://github.com/powsybl/powsybl-core/issues/3525)
* [2026.1.0] Limit reduction API: be able to increase or ignore a limit [PR](https://github.com/powsybl/powsybl-core/pull/3856)
* [2026.1.0] Model protection limits [PR](https://github.com/powsybl/powsybl-core/pull/3920)
* [2026.1.0] Short-circuit simulations: add extensions on homopolar data for asymmetrical simulations [PR](https://github.com/powsybl/powsybl-core/pull/3729)
* [2026.1.0] Add resistance to DC switch [PR](https://github.com/powsybl/powsybl-core/pull/3863)
* [2026.1.0] Handle connectable objects (Battery, Generator, VSC...) voltage regulation in a common object [PR](https://github.com/powsybl/powsybl-core/pull/3699)

</details>

<details open>
<summary>2026.2.0</summary>

* [2026.2.0] Reduce network and build equivalence (classic power system Ward methodology), POC work started in [powsybl-incubator](https://github.com/powsybl/powsybl-incubator/tree/main/simulator/network-reduction)
* [2026.2.0] Improve sensitivity API to support multi component computation [PR](https://github.com/powsybl/powsybl-core/pull/3773)
* [2026.2.0] Protection limits serialization [Issue](https://github.com/powsybl/powsybl-core/issues/3946)

</details>

<details>
<summary>2026.3.0</summary>

* [2026.3.0] PQU diagram serialization [Issue](https://github.com/powsybl/powsybl-core/issues/3944)
* [2026.3.0] Network segmentation into electrically coherent zones
* [2026.3.0] Fix computation of topology for DcSwitch with resistance [Issue](https://github.com/powsybl/powsybl-core/issues/3953).
* [2026.3.0] State Estimation API [PR](https://github.com/powsybl/powsybl-core/pull/4144).

</details>

<details>
<summary>To be prioritized</summary>

* [..] Contingency screening security analysis (dynamic and static security analysis by contingency) [PR](https://github.com/powsybl/powsybl-core/pull/3871)
* [..] `OverloadManagemenSystem` evolution (add tempo fields)
* [..] Model monitoring limits [Parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
* [..] Raise several limits (with and without reduction if the two are different) after a loadflow or security analysis [Parent issue](https://github.com/powsybl/powsybl-core/issues/3702)
* [..] Serialize network variants
* [..] Topology network modification for long-term studies
* [..] Model SSSCs [Issue](https://github.com/powsybl/powsybl-core/issues/3503)
* [..] Model TCSC [Issue](https://github.com/powsybl/powsybl-core/issues/3955)
* [..] Save switches status before/after a loadflow (for DynaFlow) [Issue](https://github.com/powsybl/powsybl-core/issues/3417)
* [..] Security Analysis PreContingencyResult: support per component result status [Issue](https://github.com/powsybl/powsybl-core/issues/3156).
* [..] New conditions involving countries and maybe subnetworks (work with open RAO repository) [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1067).
</details>


### Conversions

<details>
<summary>2026.0.0</summary>

* [2026.0.0] CGMES: export should not alter the network [PR](https://github.com/powsybl/powsybl-core/pull/3776)

</details>

<details>
<summary>2026.1.0</summary>

* [2026.1.0] CGMES 3.0: work on missing data, check bugs, validation
* [2026.1.0] Improve BIIDM import [PR](https://github.com/powsybl/powsybl-core/pull/3804) 
* [2026.1.0] PowerFactory import improvement 
* [2026.1.0] Import DC switch from PowerFactory DGS files. [Issue](https://github.com/powsybl/powsybl-core/issues/3827) [PR](https://github.com/powsybl/powsybl-core/pull/3869)

</details>

<details>
<summary>2026.3.0</summary>

* [2026.3.0] Support full UCT export [Parent Issue](https://github.com/powsybl/powsybl-core/issues/3989)
* [2026.3.0] Fix CGMES import of detailed DC networks [Parent Issue](https://github.com/powsybl/powsybl-core/issues/4130).

</details>

<details>
<summary>To be prioritized</summary>

* [..] CGMES 3.0: missing data, check bugs, validation
* [..] CGMES: manage DC switch with built-in resistance
* [..] CGMES: import droop control of ACDC converters in detailed DC models [Issue](https://github.com/powsybl/powsybl-core/issues/4132).
* [..] Full UCTE export [Issue](https://github.com/powsybl/powsybl-core/issues/3191)
* [..] PowerFactory: import detailed DC data.
* [..] PowerFactory: updated export.
* [..] PowerFactory: management of line segments.
* [..] PowerFactory: validation of implemented support for medium voltage loads, external grids, transformer stations, lines connected only at one end (reference cases are required to prepare PR with unit tests).
* [..] PowerFactory: Import remote PCC for ACDC converters in detailed DC models [Issue](https://github.com/powsybl/powsybl-core/issues/4131).
* [..] PowerFactory: Import ElmGndswt with disconnected status in detailed DC network [Issue](https://github.com/powsybl/powsybl-core/issues/3870).

</details>


### New version of XIIDM/JIIDM/BIIDM

<details>
<summary>iidm 1.16</summary>

* [iidm 1.16] Add properties for any IIDM object
* [iidm 1.16] Model multiple active operational limits group of an `OperationalLimitsGroups` [Parent issue](https://github.com/powsybl/powsybl-core/issues/3703)
* [iidm 1.16] Rename DanglingLine to BoundaryLine

</details>


<details>
<summary>iidm 1.17</summary>

* [iidm 1.17] Add data to model DC circuit breakers with a new `r` attribute (resistance) in DcSwitch.

</details>


<details open>
<summary>iidm 1.18</summary>

* [iidm 1.18] Have a Connectable common object for voltage regulation
* [iidm 1.18] Low limits for protection limits
* [iidm 1.18] Limits for detailed DC equipments
* [iidm 1.18] DcSwitch becomes a DcConnectable
* [iidm 1.18] Change identifier P_PCC_DROOP to DC_DROOP.

</details>

<details open>
<summary>iidm 1.19</summary>

* [iidm 1.19] Add limits to detailed DC components [PR](https://github.com/powsybl/powsybl-core/pull/4079).
* [iidm 1.19] PQU diagram for reactive limits

</details>

<details>
<summary>To be prioritized</summary>

* [2026..] Limits: monitoring limits model[parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
* [2026..] Power Transfer Corridor model [Issue](https://github.com/powsybl/powsybl-core/issues/3957)
* [2026..] SSSC model [Issue](https://github.com/powsybl/powsybl-core/issues/3503)
* [2026..] TCSC model [Issue](https://github.com/powsybl/powsybl-core/issues/3955)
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

<details>
<summary>2026.1.0</summary>

- [2026.1.0] Limit reduction API: be able to increase or ignore a limit [Parent issue](https://github.com/powsybl/powsybl-core/issues/3706)
- [2026.1.0] Take into account newly added DcSwitch resistance [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1371)

</details>

<details open>
<summary>2026.2.0</summary>

- [2026.2.0] Handle new voltage regulation modes for generators [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1354)
- [2026.2.0] Handle protection limits with serialization [Core issue](https://github.com/powsybl/powsybl-core/issues/3946)
- [2026.2.0] Sensitivity analysis: run on all components [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1221)
- [2026.2.0] Handle droop curves for VSC [PR](https://github.com/powsybl/powsybl-open-loadflow/pull/1466).
- [2026.2.0] Handle disconnection of DC elements [PR](https://github.com/powsybl/powsybl-open-loadflow/pull/1471).
</details>

<details open>
<summary>2026.3.0</summary>

- [2026.3.0] Handle PQU diagram for reactive limits [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1429)
- [2026.3.0] Handle resistance in DcSwitch [PR](https://github.com/powsybl/powsybl-open-loadflow/pull/1423).
- [2026.3.0] Add power limits to ACDC converters in detailed DC networks [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1440).
- [2026.3.0] State Estimation Implementation [core API PR](https://github.com/powsybl/powsybl-core/pull/4144), [draft implementation](https://github.com/powsybl/powsybl-open-loadflow/pull/1530)
- [2026.3.0] Repository rename and reorganization [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/417), [Design](https://github.com/powsybl/powsybl-open-loadflow/pull/1525)

</details>

<details>
<summary>To be prioritized</summary>

- [2026] Raise several limits (with and without reduction if the two are different) after a loadflow or security analysis [Parent issue](https://github.com/powsybl/powsybl-core/issues/3702)
- [2026] SA: support DanglingLine action [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1102)
- [2026] SA: support PercentChangeLoadAction [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1128)
- [2026] Coupled AC-DC grids resolution
- [2026] Improve DC sensitivity analysis with HVDC in AC emulation [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1293)
- [2026] Support new conditions introduced in powsybl-core: active power monitoring condition and composite condition with boolean operator
- [2026] SA results: raise new kind of violations: monitoring limits [Parent issue](https://github.com/powsybl/powsybl-core/issues/3701)
- [2027] Support of operator strategies in contingency context none (preventive operator strategy).
- [2027] Improve performances of incremental graph connectivity for security analysis with operator strategies.
- [2027] [Best effort] Asymmetrical calculations for transformers.
- [2027] Optional approximations to accelerate Security Analysis (ex [PR](https://github.com/powsybl/powsybl-open-loadflow/pull/1164))
- [2027] Tools to detect (and optionally correct) inconsistent voltage targets (a possibly useful byproduct of our effort to robustify remote control) - [PR](https://github.com/powsybl/powsybl-open-loadflow/pull/1115)
- [2027] Detailed HVDC model full support [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1245)
- [..] Remote PCC for ACDC converters in detailed DC models [Issue](https://github.com/powsybl/powsybl-open-loadflow/issues/1441).
</details>


## powsybl-diagram

<details>
<summary>2026.0.0</summary>

* [2026.0.0][single-line-diagram] Display tee-points inside voltage levels [PR](https://github.com/powsybl/powsybl-diagram/pull/728)

* [2026.0.0][network-area-diagram] Enrich the metadata to allow the SVG creation from metadata only [Issue](https://github.com/powsybl/powsybl-diagram/issues/762)

* [2026.0.0][network-area-diagram] Implementation of the Atlas2 algorithm to optimize NAD layout [PR](https://github.com/powsybl/powsybl-diagram/pull/721)

</details>

<details>
<summary>2026.1.0</summary>

* [2026.1.0][network-area-diagram] Enrich the metadata to allow the SVG creation from metadata only [Issue](https://github.com/powsybl/powsybl-diagram/issues/762)
* [2026.1.0][single-line diagram] Improve multi-substation diagram performance (snakeline drawing algorithm in particular) [PR](https://github.com/powsybl/powsybl-diagram/pull/730)
* [2026.1.0][single-line diagram] Display feeder information on 3WT legs that are included in the displayed voltage level [PR](https://github.com/powsybl/powsybl-diagram/pull/761)
* [2026.1.0][single-line diagram] Add documentation [Issue](https://github.com/powsybl/powsybl-diagram/issues/735)
</details>


<details>
<summary>To be prioritized</summary>

* [..][nework-area-diagram] Add generator subtypes icons [PR](https://github.com/powsybl/powsybl-diagram/pull/699)
* [..][single-line diagram] Expose SLD cells
* [..][network-area diagram] Performance evaluation: POC for displaying huge networks (in powsybl-diagram-viewer mostly, possibly with some required changes in powsybl-diagram)

</details>


## powsybl-network-viewer

<details>
<summary>2026.0.0</summary>

* [2026.0.0][network-area-diagram] Create SVG from metadata
* [2026.0.0][network-area-diagram] Create SVG from metadata depending on zoom level
</details>

<details>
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

<details>
<summary>2026.1.0</summary>

* [2026.1.0] [DynaWaltz/DynaSwing] properly handle dynawo versions

</details>

<details>
<summary>To be prioritized</summary>

* [DynaFlow] Review and develop missing features of loadflow API
* [DynaWaltz] Management of parameters and database
* [DynaSwing] New calculation type: time-critical calculations
* [DynaSwing] Integrate new models
* [All] export dynawo' input IIDM with dynamic choice of topology kind depending on the needs
* `OverloadManagemenSystem` evolution with new version IIDM: use tempo fields
* Python api improvements to run calculations more easily
* Evaluating and analyzing performance on a real network
</details>



## powsybl-entsoe

<details>
<summary>2026.0.0</summary>

* [2026.0.0] Add ReportNode French translations [PR](https://github.com/powsybl/powsybl-entsoe/pull/232)
* [2026.0.0] Add Full Line Decomposition methodology to flow decomposition module ([PR](https://github.com/powsybl/powsybl-entsoe/pull/228))
</details>

<details>
<summary>2026.1.0</summary>

* [2026.1.0] Fix exchange computation when HVDC line sides have NaN values
</details>

## powsybl-open-rao

Full roadmap inside the [milestones](https://github.com/powsybl/powsybl-open-rao/milestones).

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

<details open>
<summary>2026.2.0</summary>

- [2026.2.0] Fix and unify isSecure RaoResult API method [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1590)
- [2026.2.0] New MIP generator constraints in MARMOT, the time-coupled module [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1502)
- [2026.2.0] Time-coupled RAO (MARMOT) - optimize curative range actions in the global MIP [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1778)
- [2026.2.0] Remove PST regulation module from OpenRAO [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1792)
- [2026.2.0] Bump powsybl-parent to v29 [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1793)
- [2026.2.0] Handle network actions that create electrical islands [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1785)
- [2026.2.0] Update HVDC range action setpoint if acEmulationDeactivationAction is used [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1779)
- [2026.2.0] HasImpactOnNetworkFilter in search-tree bloomer [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1520)
- [2026.2.0] Add possibility to have several internal HVDCs, add intermediate object pole [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1849)
- [2026.2.0] Export RefProg files [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1794)
- [2026.2.0] Utility module creation [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1795)

</details>

<details>
<summary>2026.3.0</summary>

- [2026.3.0] Start integrating OperatorStrategy from OpenLoadFlow into OpenRAO [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1913)
- [2026.3.0] Technical debt on angle and voltage monitoring [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1468)
- [2026.3.0] Synchronize topological CRAs in time-coupled search-tree [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1896)
- [2026.3.0] Export RefProg files [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1794)
- [2026.3.0] Implement counter-trade actions in LP (with merit order and or proportional glsk redistributing overflows)
[Issue](https://github.com/powsybl/powsybl-open-rao/issues/1267)
- [2026.3.0] Make available new RAO result API (without breaking the current API) [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1721)

</details>
<details>
<summary>2027.0.0</summary>

- [2027.0.0] RaoResult refactoring - delete old API [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1721)
- [2027.0.0] Integrate OperatorStrategy from OpenLoadFlow into OpenRAO [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1885)

</details>
<details>
<summary>To be prioritized</summary>

- [..] Add report nodes on other modules than ra-optimisation [Issue](https://github.com/powsybl/powsybl-open-rao/issues/1753)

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

<details>
<summary>2026.1.0</summary>

- [2026.1.0] Add DcSwitch to PyPowSyBl [Issue](https://github.com/powsybl/pypowsybl/issues/1176).
- [2026.1.0] To be confirmed: experimental Python-based optimal power flow algorithm for AC-DC grids. Issue to be created.
- [2026.1.0] RAO : Add Marmot runner to PyPowSyBl [Issue](https://github.com/powsybl/pypowsybl/issues/1203).
- [2026.1.0] RAO : Display CRAC content with dataframes [Issue](https://github.com/powsybl/pypowsybl/issues/1146).
- [2026.1.0] RAO : Import NC profile CRAC in pypowsybl [Issue](https://github.com/powsybl/pypowsybl/issues/1202).

</details>

<details open>
<summary>2026.2.0</summary>

- [2026.2.0] Check feasability to upgrade to java 23
- [2026.2.0] RAO : Create CRAC from API
 [Issue](https://github.com/powsybl/pypowsybl/issues/1162).
- [2026.2.0] Add API to connect/disconnect DC elements [PR](https://github.com/powsybl/pypowsybl/pull/1242).
- [2026.2.0] Add API to access droop curve of ACDC converters.

</details>
<details>
<summary>2026.3.0</summary>

- [2026.3.0] [RAO] CRAC import - manual timestamp and optional creation_parameters [PR](https://github.com/powsybl/pypowsybl/issues/1294)
- [2026.3.0] [RAO] CRAC API in python
- [2026.3.0] State Estimation bindings [core API PR](https://github.com/powsybl/powsybl-core/pull/4144).

</details>


<details>
<summary>To be prioritized</summary>

- [2026] Clean some deprecated code (list and breaking changes to check to be determined)  
- [2026] Dynawo: add margin calculation [Issue](https://github.com/powsybl/pypowsybl/issues/1136)
- [2026] Dynawo: add Security analysis [Issue](https://github.com/powsybl/pypowsybl/issues/1135)
- [2026] Write documentation on internal mechanics of Pypowsybl
- [2026] Security analysis: update the `StateMonitor`
- [2026] Security analysis: distinguish and filtering violations types
- [2026] Report nodes
- [2027] C++ refactoring (to avoid powsybl Julia to depend on pypowsybl)
- [..] Compilation optimization to accelerate some process (file upload, loadflow...)
- [..] Extensions in per units
</details>


## pypowsybl-jupyter

<details>
<summary>To be priotized</summary>

- [..] Complete notebook to showcase OpenRao (in pypowsybl-notebooks: [Issue](https://github.com/powsybl/pypowsybl-notebooks/issues/30))
</details>

## Technical tasks

<details>
<summary>2026.1.0</summary>

- [2026.0.0] Update jackson dependency [PR](https://github.com/powsybl/powsybl-core/pull/3697)
- [2026.0.0] Update several dependencies [PR](https://github.com/powsybl/powsybl-core/pull/3627), [PR](https://github.com/powsybl/powsybl-core/pull/3628), [PR](https://github.com/powsybl/powsybl-core/pull/3660)
- [2026] Replace graphviz builder dependency with JGraphT [PR](https://github.com/powsybl/powsybl-core/pull/3599)
</details>

<details open>
<summary>To be prioritized</summary>

- [PR](https://github.com/powsybl/powsybl-core/pull/3580)

</details>