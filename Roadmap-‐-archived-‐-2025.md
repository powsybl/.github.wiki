## General information

Release trains in 2025 in March, June, October and December.

Last version of XIIDM/JIIDM: 1.15 in dependencies 2025.3.0 (December)

## Documentation
- Improve all README files and the README of the organization.


## powsybl-core

### Model / APIs

<details>
<summary>2025.0.0</summary>


* [2025.0.0] ReportNode API: allow translation
</details>

<details>
<summary>2025.1.0</summary>

* [2025.1.0] _Detailed HVDC model (beta)_
* [2025.1.0] "Adders by copy", documentation [Issue](https://github.com/powsybl/powsybl-core/issues/3402)
* [2025.1.0] _Boolean to activate/deactivate regulation for SVC without using `OFF` mode [Issue](https://github.com/powsybl/powsybl-core/issues/2790)_
* [2025.1.0] _Solved tap position and solved section count_


</details>

<details>
<summary>2025.2.0</summary>

* [2025.2.0] _Detailed HVDC model (topology processing)_

</details>

<details>
<summary>2025.3.0</summary>

* [2025.3.0] Detailed HVDC model (IIDM SerDe)_ [Issue](https://github.com/powsybl/powsybl-core/issues/3488)
* [2025.3.0] Several extensions of the same class
* [2025.3.0] Topology network modification for long-term studies
* [2025.3.0] Add a check on minQ and maxQ for reactive capability curve in IIDM [PR](https://github.com/powsybl/powsybl-core/pull/3314)
* [2025.3.0] Add new conditions to the condition model in the security analysis API: active power monitoring condition and composite condition with boolean operator
* [2025.3.0] Add a localTargetV to a generator [Issue](https://github.com/powsybl/powsybl-core/issues/3537)

</details>


### Conversions

<details>
<summary>2025.0.0</summary>

* [2025.0.0] CGMES: deprecate extension for control areas, use IIDM native class.
* [2025.0.0] CGMES: bus/breaker export option
* [2025.0.0] PSSE: support of node/breaker topology.

</details>

<details>
<summary>2025.1.0</summary>

* [2025.1.0] CGMES: Unit tests refactoring (HVDC part)
* [2025.1.0] CGMES: Drop CIM14 support
* [2025.1.0] PSS/E: full export

</details>

<details>
<summary>2025.2.0</summary>

* [2025.2.0] CGMES: import of EQ and multiple SSH, TP and SV profiles using variants (QoCDC rules) (part 1)
* [2025.2.0] Refactor the CGMES unit tests (to avoid CI performance issue)
* [2025.2.0] Add boolean for IIDM CGMES property import
* [2025.2.0] Change export in order not to rely on properties

</details>

<details>
<summary>2025.3.0</summary>

* [2025.3.0] CGMES: import of EQ and multiple SSH, TP and SV profiles using variants (QoCDC rules) (part 2)
* [2025.3.0] Ensure no modifications of network following CGMES import
* [2025.3.0] No default value when importing EQ file alone

</details>

### New version of XIIDM/JIIDM/BIIDM

<details>
<summary>iidm 1.14</summary>

* [iidm 1.14] Detailed DC model
  * beta in 2025.1.0: (IIDM class API and implementation [PR](https://github.com/powsybl/powsybl-core/pull/3439)
  * continued in 2025.2.0 with topology processing [PR](https://github.com/powsybl/powsybl-core/pull/3520)
  * SerDe support in 2025.3.0 with iidm 1.15 [Issue](https://github.com/powsybl/powsybl-core/issues/3488)
* [iidm 1.14] Add a check on minQ and maxQ for reactive capability curve in IIDM
* [iidm 1.14] Boolean to activate/deactivate regulation for SVC (https://github.com/powsybl/powsybl-core/issues/2790) without using `OFF` mode (same issue for phase tap changers)
* [iidm 1.14] Solved tap position and solved section count (https://github.com/powsybl/powsybl-core/issues/3413)
* [iidm 1.14] Phase tap changer remove `FIXED_TAP` regulation mode (https://github.com/powsybl/powsybl-core/issues/3344) and add the `loadTapChangingCapabilities` flag (https://github.com/powsybl/powsybl-core/pull/3438)
</details>

<details>
<summary>iidm 1.15</summary>

* [iidm 1.15] Detailed DC model iIDM SerDe support [Issue](https://github.com/powsybl/powsybl-core/issues/3488)
* [iidm 1.15] Add a localTargetV to a Generator [Issue](https://github.com/powsybl/powsybl-core/issues/3537)
</details>


## powsybl-open-loadflow

<details>
<summary>2025.0.0</summary>

* [2025.0.0] Security Analysis: custom redistribution of injections lost by the contingency (https://github.com/powsybl/powsybl-open-loadflow/issues/1099).
* [2025.0.0] ContingencyLoadFlowParameters extension support in Security Analysis (https://github.com/powsybl/powsybl-open-loadflow/pull/1156).
* [2025.0.0] LfAction refactoring and area interchange target action support (https://github.com/powsybl/powsybl-open-loadflow/pull/1172).
* [2025.0.0] Support outerLoopNames parameter in DC Load Flow (https://github.com/powsybl/powsybl-open-loadflow/pull/1159).
* [2025.0.0] Robustify the remote voltage control algorithm (https://github.com/powsybl/powsybl-open-loadflow/pull/1135)
* [2025.0.0 or 2025.1.0] Improve reporting of multi-thread Security Analysis ((https://github.com/powsybl/powsybl-open-loadflow/pull/1168))
</details>


<details>
<summary>2025.1.0</summary>

* [2025.1.0] Additional parameters to adapt OpenLoadFlow to RTE internal use cases (list under review)
</details>

<details>
<summary>2025.2.0</summary>

* [2025.2.0] Fast Decoupled AC Newton-Raphson

</details>

<details>
<summary>2025.3.0</summary>

* [2025.3.0] Work on acceleration of OpenLoadFlow solver

</details>

## powsybl-diagram

<details>
<summary>2025.0.0</summary>

* [2025.0.0][network-area diagram] Represent subnetworks
* [2025.0.0][network-area diagram] Dynamic expansion/deletion of voltage levels in NAD

</details>

<details>
<summary>2025.1.0</summary>

* [2025.1.0] Allow better diagram customization for Java users
* [2025.1.0][pypowsybl][powsybl-diagram] Allow better diagram customization for pypowsybl users
* [2025.1.0][network-area diagram] Allow line bending in NAD
* [2025.1.0][network-area diagram] Display injections
* [2025.1.0][single-line diagram] Highlight electrical nodes on hover

</details>

<details>
<summary>2025.2.0</summary>

* [2025.2.0][single-line diagram] SLD Display tee-points inside voltage levels
* [2025.2.0][single-line diagram] SLD Custom style provider
* [2025.2.0][single-line diagram] Add generator subtypes icons

</details>

<details>
<summary>2025.3.0</summary>

* [2025.3.0][single-line diagram] Improve multi-substation diagram performance (snakeline drawing algorithm in particular)
* [2025.3.0][network-area diagram] Add arrow in the middle of an edge [Issue](https://github.com/powsybl/powsybl-diagram/pull/750)

</details>


## powsybl-network-viewer

<details>
<summary>2025.0.0</summary>

- [2025.0.0] Dynamically display/erase voltage levels in NAD

</details>

<details>
<summary>2025.3.0</summary>

- [2025.3.0] Transfer existing map features to Powsybl 
- [2025.3.0][network-area diagram] Allow line bending in NAD
</details>


## powsybl-dynawo

<details>
<summary>2025.1.0</summary>

* [2025.1.0] Add margin calculation
* [2025.1.0] Adapt SVC regulating new field instead of regulation mode to OFF
</details>


<details>
<summary>2025.2.0</summary>

* [2025.2.0] Handle bugs
* [2025.2.0] Update to java 21 version [dynawo#501](https://github.com/powsybl/powsybl-dynawo/pull/501)
* [2025.2.0] Rephrase reports and add `ReportNode` French translations
* [2025.2.0] Hvdc invert sides connection [Issue](https://github.com/powsybl/powsybl-dynawo/issues/468)

</details>

<details>
<summary>2025.3.0</summary>

* [2025.3.0] Add new model (InertialGrid)
* [2025.3.0] Add new events (reactive power variation, reference voltage variation)
* [2025.3.0] Add dynamic models documentation
</details>



## powsybl-entsoe

<details>
<summary>2025.2.0</summary>

* [2025.2.0] Update to java 21 [#212](https://github.com/powsybl/powsybl-entsoe/pull/212)

</details>

<details>
<summary>2025.3.0</summary>

* [2025.3.0] Add ReportNode French translations
</details>


## powsybl-open-rao

<details>
<summary>2025.1.0</summary>

- [2025.1.0] Support for inter-temporal constraints and counter-trading remedial actions. FastRAO, a heuristic RAO implementation. 

</details>

<details>
<summary>2025.2.0</summary>

- [2025.2.0] Update to java 21 [#1442](https://github.com/powsybl/powsybl-open-rao/issues/1442)
- [2025.2.0] Add intertemporal group constraints
- [2025.2.0] Make Json imports and exports more user friendly 
- [2025.2.0] Adapt FastRao for cost optimization (and multi timestamp)

</details>

<details>
<summary>2025.3.0</summary>

- [2025.3.0] PST regulation at the end of RAO optimization
- [2025.3.0] Split HVDC range action into a network action and a range action
- [2025.3.0] Handle import of preventive and curative HVDC range actions in CIM format
- [2025.3.0] Re-evaluate onFlowConstraint after each leaf
- [2025.3.0] Make OneStateOnlyRaoResultImpl more robust

</details>


## pypowsybl

<details>
<summary>2025.0.0</summary>

- [2025.0.0] Open rao integration

</details>

<details>
<summary>2025.1.0</summary>

- [2025.1.0] Return a more friendly output (data frames) for Rao results

</details>

<details>
<summary>2025.2.0</summary>

- [2025.2.0] Update to java 21 version [pypowsybl#1037](https://github.com/powsybl/pypowsybl/issues/1037)
- [2025.2.0] Add scalable network modifications [pypowsybl#816](https://github.com/powsybl/pypowsybl/issues/816)
- [2025.2.0] Update existing operationnal limits value [pypowsybl#1021](https://github.com/powsybl/pypowsybl/issues/1021)

</details>


<details>
<summary>2025.3.0</summary>

- [2025.3.0] Add limit reductions on security analysis [pypowsybl#817](https://github.com/powsybl/pypowsybl/issues/817)
- [2025.3.0] Import RAO result file for monitoring
- [2025.3.0] Make FastRAO parameters available
- [2025.3.0] Add scalable network modification
- [2025.3.0] Write documentation on internal mechanics of Pypowsybl
- [2025.3.0] Import RAO result file for monitoring

</details>


## pypowsybl-jupyter

<details>
<summary>2025.1.0</summary>

- [2025.1.0] Add a notebook to showcase OpenRao.

</details>
