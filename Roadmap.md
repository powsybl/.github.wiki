Next release trains expected in 2024 in March, June, September and December. More detailed for the next release train in [powsybl-core pages](https://github.com/powsybl/powsybl-core/releases/tag/untagged-a5858b7e92cec631c04c).

New version of XIIDM/JIIDM expected for the June release train.

## Documentation
- Improve all README files and add a README for the organization.
- Update website.
- POC based on [xwiki](https://xwiki.com/en/).

## powsybl-core

### APIs
- Limit reduction API for security analysis (https://github.com/powsybl/powsybl-core/issues/2751).
- Load flow results with connected and disconnected elements (linked to automation system tripping).
- Security analysis with multi loadflow providers.
- New Reporter API (https://github.com/powsybl/powsybl-core/issues/2191).
- Dynamic security analysis.  

## Conversions
- New updated export API.
- PowerFactory: updated export.
- PowerFactory: management of line segments.
- Matpower: support of DC lines.
- PSSE: support of node/breaker topology.
- CGMES: updated import with SSH and TP only.
- CGMES: import of EQ and multiple SSH, TP and SV profiles using variants.

### New version of XIIDM/JIIDM
- Generic zone modeling in IIDM (version 1.13).
- New automaton systems in IIDM (version 1.13).
- New HVDC modeling for CGMES needs.
- Improve binary JIIDM import (beta feature right now).
- Topology network modification for long-term studies.

## Refactoring
- Delete the `action` module, replaced by operator strategies.
- CGMES export (rely on properties).
- CGMES import/export unit tests (CI performance issue).

## powsybl-open-loadflow
- Multi synchronous component security analysis
- Improve performances of incremental graph connectivity for security analysis with operator strategies.
- Fast restart for AI (https://github.com/powsybl/powsybl-open-loadflow/issues/949)

## powsybl-diagram
- New forced layout implementation based on Atlas Force 2.

## powsybl-dynawo

## powsybl-enstoe

## powsybl-open-rao

## pypowsbl
- C++ refactoring.

