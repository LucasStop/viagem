# PRD — Planejador de Viagem

App SwiftUI offline-first para iPhone e Mac que reúne roteiro por dia e trecho, checklist, orçamento e reservas de viagem.

## Problem Statement
Planejar e consultar roteiro, checklist, orçamento e reservas durante uma viagem de estrada sem depender de conexão fica fragmentado em notas soltas.

## Solution
App nativo em SwiftUI (iPhone e Mac) offline-first com SwiftData e iCloud reunindo roteiro por dia e por trecho, checklist, orçamento e reservas.

## User Stories
Cada história tem critério de aceite, que vira teste (ver [TESTING.md](TESTING.md), seção Rastreabilidade).
Se a história envolve tela, ela aparece em [../design/telas.md](../design/telas.md).

| ID | História | Critério de aceite (dado / quando / então) |
|---|---|---|
| US-01 | Como <papel>, quero <ação>, para <benefício> | Dado <contexto>, quando <ação>, então <resultado> |

## Implementation Decisions
- Plataforma e stack: iOS 17+, macOS 14+, SwiftUI, SwiftData, iCloud, offline-first
- Partes do sistema: ver [ARCHITECTURE.md](ARCHITECTURE.md).
- Decisões técnicas e de produto: ver [decisoes.md](decisoes.md).

## Design Decisions
- Design system: [../DESIGN.md](../DESIGN.md). Telas e aprovação: [../design/telas.md](../design/telas.md).
- <PREENCHER: decisões de experiência: plataforma, tema claro/escuro, idiomas>

## Testing Decisions
- Estratégia e matriz por parte: [TESTING.md](TESTING.md).
- <PREENCHER: o que torna um bom teste aqui, módulos que merecem teste mais pesado>

## Out of Scope
- Distâncias e paradas no mapa (v2), custo por trecho (v2), versão para imprimir (v2).

## Further Notes
- Marco: Semana 6 — planejador com o roteiro de abril. Primeiro caso de uso real: viagem de estrada de abril de 2027. Pronto quando: roteiro e checklist de viagem prontos.
