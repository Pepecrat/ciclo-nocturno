# Ciclo Nocturno

Orquestador del pipeline nocturno de resultados para NBA y Futbol en una sola tarea programada de Claude Code.

## Como funciona

Este repo no contiene logica de negocio. Solo orquesta la ejecucion secuencial de los ciclos nocturnos de cada sistema, delegando a los archivos originales de cada repo.

```
12:00 AM VET
     │
     ├── FASE 1: Lee nba-betting-agents/CICLO-1-RESULTADOS.md → ejecuta
     │          (resultados NBA, CLV, auditoria, backtesting, Telegram)
     │
     └── FASE 2: Lee fb-betting-agents/FB-CICLO-1-RESULTADOS.md → ejecuta
                (resultados futbol, sugerencias, auditoria, Telegram)
```

## Scheduled Task

- **Repos:** Pepecrat/ciclo-nocturno + Pepecrat/nba-betting-agents + Pepecrat/fb-betting-agents
- **Cron:** `0 0 * * *` (12:00 AM VET)
- **Network:** Completo
- **Prompt:** `Lee CICLO-NOCTURNO.md y ejecuta ambas fases en secuencia.`

## Repos relacionados

- [nba-betting-agents](https://github.com/Pepecrat/nba-betting-agents) — Pipeline NBA
- [fb-betting-agents](https://github.com/Pepecrat/fb-betting-agents) — Pipeline Futbol
