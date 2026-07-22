# Synkra AIOX

AI-Orchestrated System for Full Stack Development — um meta-framework que orquestra agentes de IA para conduzir workflows completos de desenvolvimento de software.

## Visão Geral

O AIOX organiza o desenvolvimento em torno de **stories** e **agentes especializados**, cada um com autoridade e escopo bem definidos, conectados por workflows determinísticos.

## Agentes

| Agente | Persona | Escopo |
|--------|---------|--------|
| `@dev` | Dex | Implementação de código |
| `@qa` | Quinn | Testes e qualidade |
| `@architect` | Aria | Arquitetura e design técnico |
| `@pm` | Morgan | Product Management |
| `@po` | Pax | Product Owner, stories/epics |
| `@sm` | River | Scrum Master |
| `@analyst` | Alex | Pesquisa e análise |
| `@data-engineer` | Dara | Database design |
| `@ux-design-expert` | Uma | UX/UI design |
| `@devops` | Gage | CI/CD, git push (exclusivo) |

## Workflows Principais

1. **Story Development Cycle (SDC)** — create → validate → implement → QA gate
2. **QA Loop** — ciclo iterativo de revisão e correção
3. **Spec Pipeline** — transforma requisitos informais em spec executável
4. **Brownfield Discovery** — avaliação de débito técnico em codebases existentes

## Estrutura

```
.aiox-core/
├── cli/            # CLI commands
├── core/           # Framework core (protegido, L1)
├── development/    # Tasks, templates, checklists, workflows (L2)
├── data/           # Configuração de projeto (L3)
└── constitution.md # Princípios inegociáveis e gates
```

## Constitution

O framework segue princípios formais e não-negociáveis (CLI First, Agent Authority, Story-Driven Development, No Invention, Quality First, Absolute Imports), detalhados em `.aiox-core/constitution.md`.
