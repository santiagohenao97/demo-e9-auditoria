# Auditoría de demo-e8-aws

Un ejemplo real y lleno: la revisión del repositorio del Encuentro 8 desde una entrada limpia, el 8 de diciembre de 2026, **antes** de corregir nada. En clase se repite en vivo.

## Qué se revisó

| | |
|---|---|
| Repositorio | `https://github.com/santiagohenao97/demo-e8-aws` |
| Versión revisada | `main` · commit `30902e6` (etiquetas `v1.7.0`, `v1.7.1`, `v1.7.2`) |
| Fecha | 8 de diciembre de 2026 |
| Entrada limpia | clon nuevo en una carpeta vacía · macOS · Docker 28.3 · Python 3.10 · Terraform 1.17 |
| Alcance acordado | el servicio de reservas del curso: crear, listar y borrar reservas; desplegado en AWS con telemetría |
| Lo que el revisor no puede comprobar | todo lo que vive en la cuenta de AWS del autor: `terraform plan`, la imagen en ECR, las alarmas, el correo |

## Los ocho renglones

| Renglón | Afirmación (dónde lo dice) | Cómo se comprobó | Esperado → obtenido | Estado |
|---|---|---|---|---|
| Arranque | README, «Lo mismo sin nube»: `docker build` y `docker run … -e TOKEN_ADMIN=local reservas:local` | Los dos comandos, tal cual. Después `GET /salud` y `POST /reservas` (cancha 1, 08:00) | `201` → **`500`**. `/salud` responde `{"estado": "ok", "version": "1.7.2"}`, pero el registro dice `OperationalError('unable to open database file')`, `donde: db:68` | **Contradicho** (hallazgo 1) |
| Imagen | Paso 7: cada etiqueta `v*` se publica en ECR con esa misma etiqueta | `docker build` desde `v1.7.0` y `v1.7.2`; `gh run list`: `publicar v1.7.0/1/2` en verde el 4 de diciembre | Se construyen. La imagen publicada en ECR no se puede bajar sin la cuenta | **No comprobado en parte**: sin acceso a ECR |
| CI | Paso 11: "con esa prueba, `v1.7.1` no habría pasado la integración continua" | `ls .github/workflows`; el `on:` de cada flujo | Solo `publicar.yml` corre las pruebas, y solo al empujar una etiqueta `v*`. Nada corre al subir un cambio a `main` ni en un pull request | **Hallazgo 2**: un cambio no se valida hasta publicarlo |
| IaC | Pasos 2 y 6: `base/` e `infra/` con Terraform | `terraform fmt -check -recursive`; `terraform -chdir=base init -backend=false` y `validate`; lo mismo en `infra/` | Sin salida (formato correcto); `Success! The configuration is valid.` en las dos. El `plan` necesita la cuenta | **Comprobado en parte**: `plan` sin acceso |
| Configuración | Paso 5: el token va en Parameter Store; el correo no va en el repositorio | `git ls-files \| grep -E 'tfstate\|\.env$'`; `git log -p --all \| grep -E 'AKIA[0-9A-Z]{16}\|PRIVATE KEY\|password *[=:]'` | Solo `despliegue/contenedor.env`, a propósito (dice `DB_PATH=/data/reservas.db`). Ningún secreto ni ID de cuenta en el historial | **Comprobado** |
| Pruebas | «Qué se verificó»: "las 16 pruebas pasan en `v1.7.2`; la prueba nueva falla contra `v1.7.1`" | `python3 -m unittest discover -s tests` en `v1.7.2`; después `git checkout v1.7.1 -- app/` y otra vez | `Ran 17 tests … OK` (son 17, no 16). Con el código de `v1.7.1`: `ERROR: test_toda_hora_valida_tiene_tarifa`, `KeyError: '08:00'` | **Comprobado** (el número está desactualizado: hallazgo 4) |
| Reversión | `desplegar.yml`: "volver atrás a mano = desplegar la versión anterior" | En local: `v1.7.2` con el volumen `reservas-datos`, reservar; borrar el contenedor y arrancar `v1.7.0` con el mismo volumen; listar. En Actions: `desplegar v1.7.1` y luego `desplegar v1.7.0` (4 de diciembre, 27 s) | La reserva sigue (sin tarifa: `v1.7.0` no la conoce). La tabla es la misma en las tres versiones | **Comprobado, con alcance**: entre `v1.7.0` y `v1.7.2`. Si una versión cambiara la tabla, revertir la imagen no la deshace |
| Telemetría | Paso 8: una línea JSON por petición, con `id_peticion`, `estado`, `duracion_ms` y `version`; dos alarmas | `docker logs reservas \| jq -c 'select(.estado >= 500)'`; `jq` sobre `ejemplos/registros.jsonl` | Las líneas JSON llegan, con su id y su versión (sirvieron para diagnosticar el hallazgo 1). Las alarmas y el correo viven en la cuenta | **Comprobado en local**; alarmas **no comprobadas**: sin acceso |

## Hallazgos, en orden de prioridad

| # | Hallazgo | Prioridad | Qué se hace |
|---|---|---|---|
| 1 | El arranque local del README no monta el volumen `/data`: toda reserva responde `500`. En AWS no pasa porque `desplegar.sh` sí lo monta (`RUTA_DATOS=/data`) | **Crítico**: impide ejecutar | Se corrige hoy |
| 2 | Las pruebas solo corren al publicar una etiqueta. Un cambio en `main` o en un pull request no se valida | **Alto**: validación | Pendiente: un flujo de pruebas en cada cambio a `main` y en cada pull request |
| 3 | «Qué se verificó» dice "En AWS: pendiente de ensayo", pero `gh run list` muestra los despliegues del 4 de diciembre. Y la copia del autor tiene cambios sin subir (el panel con el estado de las alarmas que se mostró en clase) | **Alto**: lo descrito no es lo ejecutado | Pendiente: actualizar la sección y subir el panel |
| 4 | `/salud` responde ok sin abrir la base: no detectó el hallazgo 1 | **Medio**: en AWS lo cubre `comprobacion.sh` (una reserva real) | Pendiente |
| 5 | «Antes de empezar» no lista Docker ni `jq`; el README dice 16 pruebas y son 17 | **Medio** | Lo de Docker y `jq` va con la corrección 1; el número, pendiente |

## Corrección incorporada

- **Qué se corrige:** el `docker run` de «Lo mismo sin nube» monta el volumen (`-v reservas-datos:/data`) y se agregan Docker y `jq` a los requisitos.
- **Dónde:** pull request en `demo-e8-aws` (en clase).
- **Prueba repetida, desde una entrada limpia:** clon nuevo, el README nuevo tal cual, `POST /reservas` → `201`.

## Versión candidata

- Etiqueta: `candidata-1` (no empieza por `v`: no publica una imagen nueva).
- Pendiente final viable: el flujo de pruebas en cada pull request (hallazgo 2).

## Lo que el revisor pudo comprobar sin ayuda

Todo lo que no vive en la cuenta de AWS. Sin el registro JSON no habría sabido por qué fallaba la reserva: la salud decía ok.
