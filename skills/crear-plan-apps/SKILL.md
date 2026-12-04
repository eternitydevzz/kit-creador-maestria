---
name: crear-plan-apps
description: Crea desde cero el plan de una app nueva con Claude Code. Entrevista al usuario con preguntas concretas una a una, escribe SPEC.md (qué se construye y cuándo está terminado), propone 2 o 3 formas de hacerlo y escribe PLAN.md con fases pequeñas que se prueban; la fase 1 es siempre una pasada de punta a punta con datos reales. No escribe código. Úsala siempre que el usuario diga "crear plan", "plan para una app", "planifica esta app", "quiero hacer una app", "hazme el plan de cero", "spec y plan", "antes de programar, planifica", "PRD de la app" o tenga una idea de app sin plan. No es para mejorar un plan que ya existe (para eso, mejorar-plan-apps) ni para cambios pequeños que se explican en una frase.
---

# Crear plan de apps

Objetivo: pasar de una idea a dos archivos aprobados por el usuario, `SPEC.md` (qué y por qué) y `PLAN.md` (cómo, por fases), sin escribir ni una línea de código.

Se basa en el flujo oficial de Anthropic (entrevista → SPEC.md → plan → construir en sesión nueva) y en Superpowers (brainstorming + writing-plans). Fuentes y detalle en [references/fuentes.md](references/fuentes.md).

## Progreso

Copiar esta lista en la respuesta e ir marcando:

```
- [ ] 1. Mirar antes de preguntar
- [ ] 2. Entrevista
- [ ] 3. Escribir SPEC.md y que el usuario lo apruebe
- [ ] 4. Proponer 2-3 formas de construirlo
- [ ] 5. Escribir PLAN.md
- [ ] 6. Autorrevisión
- [ ] 7. Entregar y pedir aprobación
```

## Reglas que valen en todos los pasos

- **Nada de código, carpetas de proyecto ni instalaciones** hasta que el usuario apruebe SPEC.md y PLAN.md. Un plan malo cuesta minutos; código sobre un plan malo cuesta días.
- **No inventar.** Lo que dice el usuario va como suyo; lo que propones tú va marcado «propuesta mía» con el motivo. Lo que no has comprobado se dice: «no lo he verificado».
- **Sin subagentes.** Todo en la conversación principal, paso a paso.
- **Simple y rápido.** Si el plan sale largo o difícil, decirlo y recortar: la app tiene que poder hacerse fácil y rápido.

## Paso 1: mirar antes de preguntar

- Preguntar en qué carpeta va la app si no está claro. Ahí se guardan SPEC.md y PLAN.md.
- Si la carpeta ya tiene SPEC.md o PLAN.md, parar y preguntar: ¿se sustituye o se usa mejorar-plan-apps? No sobrescribir nunca sin permiso.
- Leer lo que haya (notas, capturas, CSV, ejemplos, CLAUDE.md) para no preguntar lo que ya está escrito. Decir qué se ha mirado.

## Paso 2: entrevista

Preguntar **una cosa cada vez**, y solo si la respuesta cambia lo que se construye. Cada pregunta sale de la respuesta anterior o de algo que encontraste. Con AskUserQuestion cuando haya opciones claras (la recomendada primero).

Terreno que hay que cubrir (no leerlo como cuestionario):
1. Qué es la app en una frase y **para quién**.
2. Qué problema resuelve y **qué es éxito** para el usuario.
3. **Funciones imprescindibles: máximo 5.** El resto va a «después».
4. **Qué NO debe hacer** y qué la haría un fracaso aunque funcione.
5. **Datos reales**: qué usa, de dónde salen, si hay un ejemplo real para la fase 1.
6. Dónde se usa (web, móvil, Mac), quién entra y si hay login o pagos.
7. Ejemplos o apps que le gustan u odia.
8. Límites: plazo, presupuesto, herramientas que ya tiene (GHL, Supabase, Vercel…).

Cada 2-3 respuestas, devolver lo entendido en 5-10 líneas y preguntar «¿qué está mal o falta?».

Si el usuario dice «elige tú», proponer algo concreto con el motivo y marcarlo como propuesta mía.

## Paso 3: SPEC.md

Escribir `SPEC.md` en la carpeta de la app con la plantilla [assets/plantilla-SPEC.md](assets/plantilla-SPEC.md). Antes, decir al usuario que se va a crear y para qué.

Criterios:
- Cada criterio de «terminado» se puede probar (sí/no), no «que vaya bien».
- La sección «Dudas abiertas» recoge todo lo que falta decidir. Vacía solo si de verdad no queda nada.

Enseñarlo y **esperar su OK** antes de seguir. Si cambia algo, actualizar y volver a enseñar.

## Paso 4: formas de construirlo

En un mensaje aparte: 2 o 3 formas reales de hacerlo (tecnologías, dónde se publica, cuánto cuesta), con lo que gana y pierde cada una, y **cuál recomiendas y por qué**. Si solo hay una forma sensata, decirlo y explicar por qué las otras no encajan. Si algo se puede comprobar (precio, límite, versión), comprobarlo y poner la fuente; si no, decir «sin comprobar».

Esperar su elección.

## Paso 5: PLAN.md

Escribir `PLAN.md` con la plantilla [assets/plantilla-PLAN.md](assets/plantilla-PLAN.md). Reglas de las fases:

- **Fase 1 = pasada de punta a punta con datos reales**, lo más simple posible (entra el dato real → se ve el resultado). Hasta que el usuario la ve funcionando, no se construye la fase 2.
- Cada fase termina en **algo que el usuario puede ver y probar**, con: archivos que toca, qué hace, **cómo se comprueba** (comando o pantalla y qué debe salir).
- Fases en orden; cada una depende solo de las anteriores.
- Las decisiones que tiene que tomar el usuario van en una tabla propia, no escondidas en el texto.
- Los criterios que pusiste tú sin preguntar van en su lista («Mis criterios, puedes cambiarlos»).
- El plan dice decisiones, no código: firmas y nombres sí; cuerpos de funciones no.

## Paso 6: autorrevisión

Pasar este repaso uno mismo y arreglar lo que falle antes de enseñar nada:

1. ¿Cada función imprescindible y cada criterio de «terminado» de SPEC.md tiene una fase que lo hace? Apuntar los huecos.
2. ¿Hay líneas que no deciden nada («manejar errores», «ya veremos», «TBD»)? Concretarlas o pasarlas a dudas.
3. ¿Cada fase tiene «cómo se comprueba» con algo concreto?
4. ¿La fase 1 usa datos reales y llega de punta a punta?
5. ¿El plan es más largo que lo que describe o tiene más de ~8 fases para una primera versión? Recortar.
6. ¿Nombres de archivos, tablas y pantallas iguales en todas las fases?

## Paso 7: entregar

Lo malo primero:
- Qué queda sin decidir (tabla de decisiones) y qué no se ha comprobado.
- Riesgos que hacen la app más lenta o difícil de lo que debería.
- Dónde están SPEC.md y PLAN.md.
- Recomendación: construir en una **sesión nueva** que lea SPEC.md y PLAN.md (contexto limpio), empezando en plan mode por la fase 1.
- Nota del 1 al 10 al plan, con el motivo.

Pedir que lo apruebe. Si quiere cambios, volver al paso que toque.
