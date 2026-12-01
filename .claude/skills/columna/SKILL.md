---
name: columna
description: Guía paso a paso para escribir una columna de opinión para El Soberano o Punto de Opinión (SPR México), desde la tesis hasta la versión lista para entregar, con verificación de datos y revisión de estilo. Úsala cuando quiera escribir, planear o revisar una columna.
---

# Escribir una columna paso a paso

Sigue las reglas de `CLAUDE.md` en todo momento (español de México, verificación con fuente, [SIN VERIFICAR], sin tics de IA, "coalición" para Morena + PT + PVEM). Avanza un paso a la vez: al terminar cada paso, muéstrame el resultado y espera mi visto bueno antes de seguir, salvo que te pida hacerlo todo de corrido.

## Paso 1. Encargo

Confirma o pregunta:

- Medio y fecha de entrega. Calcúlalos con las fechas ancla de `CLAUDE.md` (Punto de Opinión: miércoles; El Soberano: martes; cada medio cada 14 días, alternados) y confírmamelos.
- Extensión: 3,500 caracteres con espacios para ambos medios.
- Tema y, si ya la tengo, mi postura.

Crea el archivo en `borradores/AAAA-MM-DD-medio-tema.md`.

## Paso 2. Tesis

Propón la tesis en una sola oración que se pueda discutir (no un tema, una afirmación). Si te doy solo un tema, ofréceme dos o tres tesis posibles con postura distinta y dime cuál se sostiene mejor con la evidencia disponible.

Agrega: a quién le habla la columna y qué debería pensar o hacer el lector al terminar.

## Paso 3. Investigación y verificación

Busca y verifica los datos que sostienen la tesis. Registra todo en una tabla al final del borrador:

```markdown
## Notas de verificación

| Dato | Fuente (institución o medio, título, fecha) | URL | Estado |
|---|---|---|---|
| … | … | … | Verificado / [SIN VERIFICAR] |
```

- Prioriza fuentes primarias (DOF, INE, INEGI, Coneval, Banxico, gacetas legislativas, versiones estenográficas).
- Busca también el mejor argumento en contra de la tesis: la columna debe poder responderlo.
- Si un dato central no se puede verificar, dímelo antes de redactar; puede cambiar la tesis.

## Paso 4. Estructura

Propón un esquema breve:

1. Entrada: un hecho, escena o dato concreto y reciente; nada de aperturas genéricas.
2. Tesis explícita en los primeros párrafos.
3. Desarrollo: argumentos con evidencia, cada uno en su párrafo.
4. Objeción principal y respuesta.
5. Cierre: una consecuencia, propuesta o pregunta concreta; sin moraleja.

## Paso 5. Borrador

Redacta en prosa corrida, sin subtítulos, viñetas ni negritas en el cuerpo. Apunta a 3,300–3,500 caracteres con espacios; mide con `wc -m` sobre el cuerpo del texto (sin título ni notas). Marca en el texto **[SIN VERIFICAR]** todo lo que no esté confirmado en la tabla.

## Paso 6. Revisión

Revisa el borrador contra esta lista y reporta qué corregiste:

- [ ] Cada dato del texto aparece en la tabla de verificación con fuente.
- [ ] No quedan marcas [SIN VERIFICAR] sin resolver (o las señalo explícitamente).
- [ ] Ningún tic de la lista de `CLAUDE.md` (busca especialmente "no se trata solo de", tríadas, "crucial", "fundamental", "cabe señalar", rayas en exceso).
- [ ] "Coalición" usado solo para Morena + PT + PVEM juntos.
- [ ] Léxico de México, sin anglicismos innecesarios.
- [ ] La tesis se sostiene de principio a fin y la objeción principal está respondida.
- [ ] Máximo 3,500 caracteres con espacios (da el conteo exacto, sin título ni notas).

Señala también, con franqueza, el punto más débil del argumento.

## Paso 7. Título y entrega

- Propón tres títulos: uno informativo, uno con postura y uno con gancho. Breves.
- Entrega la versión final limpia (sin la tabla) lista para copiar al medio.
- Cuando confirme que se publicó, mueve el archivo a `publicadas/` y agrega al inicio medio, fecha de publicación y URL.
