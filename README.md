# Plantilla · auditoría, reproducibilidad y portafolio

Este repositorio **no trae una app nueva**. Trae lo que necesitas para que otra persona revise tu proyecto desde cero y para ensayar tu defensa:

```
demo-e9-auditoria/
├── AUDITORIA.md                        ← la lista de ocho renglones: cópiala a tu proyecto y llénala
├── DEFENSA.md                          ← la defensa de tres minutos: para ensayarla
└── ejemplos/
    ├── auditoria-demo-e8-aws.md        ← una auditoría real, llena: la del repositorio del Encuentro 8
    └── afirmaciones.md                 ← práctica: ¿comprobado, no comprobado o contradicho?
```

La pregunta es una sola: **¿otra persona puede ejecutar tu servicio desde cero, solo con lo que escribiste, y comprobar lo que afirmas?**

---

## 1. Entrada limpia

Una entrada limpia es empezar como alguien que nunca vio tu proyecto. Quien revisa:

- clona el repositorio en una carpeta nueva (nunca la del autor);
- abre una terminal nueva: sin variables exportadas ni sesiones de otra prueba;
- usa solo lo que está escrito en el README;
- **no le pregunta nada al autor**. Si tiene que preguntar, eso es un hallazgo.

```bash
git clone https://github.com/<dueño>/<repositorio>.git revision
cd revision
git log --oneline -1          # qué versión revisas: anótala antes de empezar
git tag                       # qué versiones existen
```

Si quieres una máquina que de verdad no tenga nada tuyo, abre el repositorio en GitHub Codespaces (**Code → Codespaces → Create codespace on main**).

## 2. La lista de ocho renglones

Copia [`AUDITORIA.md`](AUDITORIA.md) a tu proyecto. Un renglón por pieza de la cadena del curso:

| Renglón | La pregunta | Comandos típicos (sin acceso a la nube) |
|---|---|---|
| Arranque | ¿Arranca desde cero con lo que está escrito? | Los del README, copiados tal cual. Después, **una operación real** (no solo `/salud`) |
| Imagen | ¿Qué versión corre, y de dónde salió? | `docker build` desde la etiqueta; la ejecución que la publicó, en GitHub Actions |
| CI | ¿Qué valida un cambio antes de que avance? | `ls .github/workflows`; leer el `on:` de cada uno; `gh run list` |
| IaC | ¿La infraestructura se describe y se valida con código? | `terraform fmt -check -recursive`; `terraform init -backend=false` y `terraform validate` |
| Configuración | ¿Qué cambia entre entornos, y dónde están los secretos? | `git ls-files \| grep -E 'tfstate\|\.env$'`; `git log -p \| grep -E 'AKIA[0-9A-Z]{16}\|PRIVATE KEY\|password *[=:]'` |
| Pruebas | ¿Qué criterio de aceptación comprueban? | El comando de pruebas del README; leer qué prueba cada una |
| Reversión | ¿Cómo se vuelve atrás, y qué no vuelve? | Dos versiones seguidas con los mismos datos; la ejecución de la reversión en Actions |
| Telemetría | ¿Qué señal avisa, y quién responde? | `docker logs <contenedor> \| jq`; registros de ejemplo; el runbook |

Si tu proyecto no tiene un renglón (por ejemplo, no tiene infraestructura declarativa), **se escribe**: "no aplica, porque…". Es parte de tu alcance.

## 3. Registrar cada renglón

Cada renglón lleva cinco datos. Si falta uno, nadie más puede repetir lo que hiciste:

| Dato | Ejemplo |
|---|---|
| **Afirmación** (dónde lo dice, con sus palabras) | README, «Pruebas»: "todas las pruebas pasan" |
| **Cómo** (el comando exacto) | `npm ci && npm test`, en un clon nuevo, con Node 20 |
| **Esperado y obtenido** | todas en verde / `23 passing · 2 pending` |
| **Versión y fecha** | `v0.4.1` · `a3f9c2e` · 8 de diciembre de 2026 |
| **Estado** | comprobado · no comprobado (y por qué) · contradicho |

**No comprobado no es fracasar.** Quien revisa no tiene tu cuenta de la nube: no puede correr `terraform plan`, ver tus alarmas ni bajar tu imagen publicada. Se escribe: "no comprobado: el revisor no tiene la cuenta; evidencia: la ejecución del 4 de diciembre (enlace)". Lo grave es presentar como comprobado lo que nadie corrió.

## 4. Priorizar y corregir lo crítico

| Pregunta | Prioridad |
|---|---|
| ¿Impide ejecutar? | Crítico |
| ¿Expone algo (un secreto, una puerta abierta)? | Crítico |
| ¿Da una falsa garantía ("probado" sin prueba)? | Alto |
| ¿Confunde, pero se puede seguir? | Medio |
| ¿Es algo nuevo? | Después |

Corrige **lo crítico** antes de agregar nada. Por pull request, como cualquier cambio. Y **repite la prueba que afectaba**, otra vez desde una entrada limpia: si no la repites, no sabes si quedó corregido. Lo demás queda escrito como pendiente, en orden.

## 5. La versión candidata

La versión que vas a defender en el Encuentro 10. Una etiqueta del repositorio entero (código, infraestructura y documentación), con la corrección de hoy adentro:

```bash
git switch main && git pull
git tag candidata-1
git push origin candidata-1
```

Si tus etiquetas `v*` publican una imagen (como en las demos del curso), usa un nombre que **no** empiece por `v`: la candidata marca el repositorio, no publica nada.

## 6. Ensayar la defensa

[`DEFENSA.md`](DEFENSA.md): necesidad, flujo, falla y recuperación, con una limitación y una decisión sobre recursos. Tres minutos. Cada afirmación con su evidencia a la mano.

## Con un agente de IA

1. Pídele que lea tu README como alguien que no tiene tu máquina y que liste las instrucciones que faltan.
2. Pídele los comandos de los ocho renglones para tu proyecto.
3. **Pruébalo tú**, en un clon limpio. Cada sugerencia es una afirmación más.
4. Escribe en `AUDITORIA.md` qué sugerencia incorporaste y cómo comprobaste su efecto.
5. Si propone herramientas o funciones nuevas, vuelve a la lista: primero lo crítico.

## Qué NO es esta auditoría

- **Una nota.** Las evidencias orientan la conversación; no son una entrega administrativa.
- **Una revisión de seguridad completa.** Se buscan secretos en el historial y puertas abiertas evidentes; no se hace un análisis de vulnerabilidades.
- **Una prueba en la nube del autor.** Lo que vive en su cuenta se comprueba con su evidencia (ejecuciones, registros guardados) o queda como no comprobado.
