# Defensa de <nombre del proyecto> · tres minutos

Para ensayarla hoy y presentarla en el Encuentro 10. **No es una lista de herramientas**: es razonamiento y evidencia. Cada afirmación lleva al lado la evidencia que la sostiene.

| Pieza | Tiempo | Lo que dices | La evidencia que muestras |
|---|---|---|---|
| **Necesidad** | 30 s | Quién se afecta y qué falla sin tu solución. | El brief o el criterio de aceptación (Encuentro 2) |
| **Flujo** | 30 s | Cómo llega un cambio al servicio: del commit a la versión que corre. | La etiqueta y la ejecución de CI que la validó |
| **Falla** | 45 s | Una falla controlada, y la señal o la prueba que la vio. | El registro, la alarma o la prueba en rojo, con fecha y versión |
| **Recuperación** | 45 s | Cómo volviste atrás y cómo compruebas que funcionó. | La ejecución de la reversión y la operación que volvió a funcionar |
| **Una limitación** | 15 s | Lo que todavía no está probado o no se observa. | La sección «Qué no demuestra» de tu README |
| **Una decisión sobre recursos** | 15 s | Qué creas, qué destruyes, qué cuesta y por qué. | El `destroy`, el tamaño elegido, lo que corre solo en local |

## Ejemplo (el servicio de reservas del curso)

> "Una reserva podía fallar sin que nadie se enterara. Cada cambio llega por una etiqueta: la integración continua corre las pruebas y publica la imagen, y un flujo la despliega y la comprueba con una reserva real. Desplegué una versión con un error a propósito: la alarma de errores avisó en unos minutos y revertir tomó 27 segundos; después, la misma reserva respondió 201. Lo que no veo: el disco del servidor. Y el balanceador cobra por hora: lo destruyo después de cada prueba."

## Ensayo en parejas

1. Defiendes en tres minutos. El revisor toma el tiempo y **no interrumpe**.
2. El revisor hace **una pregunta técnica** (por ejemplo: "¿qué pasa con los datos si revierto?") y **una pregunta de uso** (por ejemplo: "¿cómo sé, como usuario, que mi reserva quedó?").
3. Respondes con evidencia. Si no la tienes, dices "no lo he comprobado" y qué harías para comprobarlo. **No inventes una garantía.**
4. El revisor dice qué afirmación le pareció mejor sostenida y cuál le faltó evidencia.

## Plan B para el Encuentro 10

Si la nube o la conexión fallan durante la defensa:

- [ ] Salidas guardadas, con fecha y versión: el despliegue, la falla y la reversión.
- [ ] Los enlaces a las ejecuciones de GitHub Actions.
- [ ] La versión candidata corriendo en local (Docker), con su README.
