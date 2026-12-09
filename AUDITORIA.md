# Auditoría de <nombre del proyecto>

Cópiala a la raíz de tu proyecto. La llena **quien revisa**, no el autor.

## Qué se revisó

| | |
|---|---|
| Repositorio | `https://github.com/<dueño>/<repositorio>` |
| Versión revisada | etiqueta `…` · commit `…` (`git log --oneline -1`) |
| Quién revisa | … |
| Fecha | … |
| Entrada limpia | carpeta nueva / Codespaces / otra máquina · sistema operativo · versiones de Docker, Python, Node o Terraform |
| Alcance acordado | qué hace el proyecto y qué no (del Encuentro 2) |
| Lo que el revisor no puede comprobar, y por qué | por ejemplo: la cuenta de la nube del autor |

## Los ocho renglones

Estado: **comprobado** · **no comprobado** (y por qué) · **contradicho** (es un hallazgo).

| Renglón | Afirmación (dónde lo dice) | Cómo se comprobó (comando) | Esperado → obtenido | Estado |
|---|---|---|---|---|
| Arranque | | | | |
| Imagen | | | | |
| CI | | | | |
| IaC | | | | |
| Configuración | | | | |
| Pruebas | | | | |
| Reversión | | | | |
| Telemetría | | | | |

Si un renglón no aplica a este proyecto, escribe "no aplica" y por qué.

## Hallazgos, en orden de prioridad

| # | Hallazgo | Prioridad (crítico · alto · medio · después) | Qué se hace |
|---|---|---|---|
| 1 | | | Se corrige hoy |
| 2 | | | Pendiente |

## Corrección incorporada

- **Qué se corrigió:** …
- **Dónde:** pull request `#…` / commit `…`
- **Prueba repetida, desde una entrada limpia:** comando y resultado.

## Versión candidata

- Etiqueta: `candidata-1` → commit `…`
- Pendiente final viable (uno, antes del Encuentro 10): …

## Uso de IA

| Qué sugirió | ¿Se incorporó? | Cómo se comprobó su efecto |
|---|---|---|
| | | |

## Aportes (si trabajan en equipo)

| Persona | Qué hizo | Qué puede explicar en la defensa |
|---|---|---|
| | | |

## Lo que el revisor pudo comprobar sin ayuda

Una o dos frases del revisor: hasta dónde llegó solo, y dónde se habría detenido.
