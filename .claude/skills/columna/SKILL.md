---
name: columna
description: Guía paso a paso para escribir una columna de opinión para El Soberano o Punto de Referencia (SPR México), desde la tesis hasta la versión lista para entregar, con verificación de datos y revisión de estilo. Úsala cuando quiera escribir, planear o revisar una columna.
---

# Escribir una columna paso a paso

Sigue las reglas de `CLAUDE.md` en todo momento (español de México, verificación con fuente, [SIN VERIFICAR], sin tics de IA, "coalición" para Morena + PT + PVEM). Avanza un paso a la vez: al terminar cada paso, muéstrame el resultado y espera mi visto bueno antes de seguir, salvo que te pida hacerlo todo de corrido.

## Paso 1. Encargo

Confirma o pregunta:

- Medio: El Soberano o Punto de Referencia (SPR México).
- Fecha de entrega. Para El Soberano es miércoles y la periodicidad es quincenal; si no sabes qué miércoles toca, pregunta.
- Extensión (consulta la tabla de `CLAUDE.md`; si está "[POR DEFINIR]", pregúntame).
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

Redacta en prosa corrida, sin subtítulos, viñetas ni negritas en el cuerpo. Respeta la extensión. Marca en el texto **[SIN VERIFICAR]** todo lo que no esté confirmado en la tabla.

## Paso 6. Revisión

Revisa el borrador contra esta lista y reporta qué corregiste:

- [ ] Cada dato del texto aparece en la tabla de verificación con fuente.
- [ ] No quedan marcas [SIN VERIFICAR] sin resolver (o las señalo explícitamente).
- [ ] Ningún tic de la lista de `CLAUDE.md` (busca especialmente "no se trata solo de", tríadas, "crucial", "fundamental", "cabe señalar", rayas en exceso).
- [ ] "Coalición" usado solo para Morena + PT + PVEM juntos.
- [ ] Léxico de México, sin anglicismos innecesarios.
- [ ] La tesis se sostiene de principio a fin y la objeción principal está respondida.
- [ ] Extensión dentro del límite (da el conteo de palabras).

Señala también, con franqueza, el punto más débil del argumento.

## Paso 7. Título y entrega

- Propón tres títulos: uno informativo, uno con postura y uno con gancho. Breves.
- Entrega la versión final limpia (sin la tabla) lista para copiar al medio.
- Cuando confirme que se publicó, mueve el archivo a `publicadas/` y agrega al inicio medio, fecha de publicación y URL.
