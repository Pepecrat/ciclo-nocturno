# Ciclo Nocturno: NBA + Futbol
**Hora:** 12:00 AM VET (medianoche) todos los dias
**Objetivo:** Ejecutar en secuencia el pipeline de resultados de NBA y luego el de Futbol

IMPORTANTE: Tienes acceso a tres repositorios. Los paths son relativos a la raiz del workspace.

---

## FASE 1: Pipeline NBA

Lee el archivo `nba-betting-agents/CICLO-1-RESULTADOS.md` completo y ejecuta TODOS sus pasos exactamente como estan descritos ahi. Ese archivo contiene las instrucciones completas y detalladas del pipeline nocturno de NBA (resolucion de resultados, sugerencias, CLV, auditoria, backtesting, resumen y Telegram).

No omitas ningun paso. Al terminar informa: "FASE NBA COMPLETADA" con el resumen de resultados.

---

## FASE 2: Pipeline Futbol

Una vez completada la Fase 1, lee el archivo `fb-betting-agents/FB-CICLO-1-RESULTADOS.md` completo y ejecuta TODOS sus pasos exactamente como estan descritos ahi. Ese archivo contiene las instrucciones completas del pipeline nocturno de futbol (resolucion de resultados, sugerencias, auditoria, resumen y Telegram).

No omitas ningun paso. Al terminar informa: "FASE FUTBOL COMPLETADA" con el resumen de resultados.

---

## Regla general

- TODO en ESPANOL
- No mezcles datos de NBA con datos de futbol
- NBA usa tablas sin prefijo: games, bets, analysis_logs, etc.
- Futbol usa tablas con prefijo fb_: fb_games, fb_bets, fb_analysis_logs, etc.
- Ambas usan la misma instancia de Supabase
