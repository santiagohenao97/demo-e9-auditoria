# Práctica · ¿comprobado, no comprobado o contradicho?

Proyectos **inventados**. Para cada afirmación, decide el estado y por qué. Las respuestas están al final.

## a · "El servicio arranca con `docker compose up`."

El revisor clona el repositorio en una carpeta nueva y corre `docker compose up`. Falla con `variable DB_PASSWORD no definida`. El autor tiene un archivo `.env` en su carpeta que no está en el repositorio (y está bien que no esté).

## b · "La reversión está probada."

La evidencia es una captura de la terminal que dice `rollback ok`. No tiene fecha ni versión, y no se ve qué comando se corrió.

## c · "La infraestructura se crea con `terraform apply`."

El revisor no tiene la cuenta. `terraform validate` pasa. En el repositorio hay un plan guardado del 2 de diciembre, hecho con la `v0.3.0`. La versión que se entrega es la `v0.5.0`, que agregó una base de datos.

## d · "Las pruebas de aceptación pasan."

El revisor corre `npm test` en un clon de la `v0.5.0`, con Node 20: las dos pruebas de aceptación del Encuentro 2, en verde.

---

## ¿Qué corriges primero?

Seis hallazgos de una misma auditoría. Ordénalos.

1. El README dice "Python 3.10 o más"; el Dockerfile usa 3.12.
2. El token de administrador está escrito en `compose.yml`, desde el primer commit.
3. El README no dice que hay que crear el bucket del estado antes de `terraform init`.
4. "Sería bueno un panel con más gráficas" (sugerencia del revisor).
5. El README dice "la alarma está probada", pero nadie la ha visto sonar.
6. El diagrama de arquitectura muestra un componente que ya no existe.

---

## Respuestas

- **a · Contradicho.** El comando del README no arranca desde cero. Instrucción ausente: crear el `.env` (por ejemplo, desde un `.env.ejemplo` versionado, sin valores reales).
- **b · No comprobado.** Puede que sea cierto, pero nadie lo puede repetir ni ubicar. Falta versión, comando y fecha.
- **c · No comprobado.** El revisor no tiene acceso, y el plan guardado es de **otra versión**: describe una configuración distinta de la que se entrega (sin la base de datos).
- **d · Comprobado.** Versión, entrada y salida.

**Orden:** 2 (expone un secreto: crítico, y además hay que rotarlo; borrarlo no lo saca del historial) · 3 (impide ejecutar: crítico) · 5 (falsa garantía: alto) · 6 (confunde: medio) · 1 (confunde poco: medio o bajo) · 4 (es algo nuevo: después).
