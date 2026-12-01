# Columnas de opinión

Repositorio de trabajo para mis columnas de opinión. Estas reglas aplican a todo lo que se escriba, edite o revise aquí.

## Medios

| Medio | Periodicidad | Día de entrega | Extensión |
|---|---|---|---|
| Punto de Opinión (SPR México) | Quincenal | Miércoles | 3,500 caracteres con espacios |
| El Soberano | Quincenal | Martes | 3,500 caracteres con espacios |

Los medios se alternan: cada semana hay una sola entrega. Fechas ancla para calcular las siguientes (sumar 14 días):

- Punto de Opinión: miércoles 2 de diciembre de 2026 → 16 y 30 de diciembre, 13 de enero de 2027…
- El Soberano: martes 8 de diciembre de 2026 → 22 de diciembre, 5 y 19 de enero de 2027…

- Antes de empezar una columna, confirma para cuál de los dos medios es. Si no lo digo, dedúcelo del calendario y dímelo.
- La extensión se mide en caracteres con espacios, no en palabras. El límite es de 3,500; informa siempre el conteo exacto del texto final (sin título ni notas).
- Hay una tarea programada en Claude que cada domingo avisa qué columna toca esa semana.

## Idioma

- Escribo en español de México: léxico, ortografía y usos mexicanos (p. ej., "computadora", "celular", "platicar"; nada de vosotros ni giros peninsulares).
- Ortografía conforme a la RAE y la ASALE.
- Evita anglicismos innecesarios ("impactar" por "afectar", "jugar un rol" por "desempeñar un papel", "aplicar" por "solicitar").

## Verificación de datos

- Todo dato, cifra, fecha, cargo, nombre, norma, encuesta o cita se verifica con una fuente antes de quedar en el texto.
- Registra la fuente de cada dato (medio o institución, título, fecha y URL) en la sección de notas del borrador. Las fuentes no van en el cuerpo de la columna salvo que el texto lo pida.
- Prefiere fuentes primarias: DOF, INE, INEGI, Coneval, Banxico, SHCP, versiones estenográficas, sentencias, gacetas legislativas. Para encuestas, cita casa encuestadora, fecha de levantamiento y tamaño de muestra.
- Lo que no se pueda verificar se marca en el texto como **[SIN VERIFICAR]**. Nunca inventes cifras, fuentes ni citas textuales.
- Ninguna columna pasa a `publicadas/` con marcas [SIN VERIFICAR] pendientes, a menos que yo lo autorice expresamente.

## Estilo: sin tics de redacción de IA

Prohibido:

- Aperturas genéricas: "En un mundo cada vez más…", "En el contexto actual…", "Hoy más que nunca…", "En los últimos tiempos…".
- Muletillas de relleno: "Es importante destacar/señalar", "Cabe mencionar", "Vale la pena", "Sin lugar a dudas", "En definitiva", "En resumen", "Al final del día".
- La fórmula "No se trata solo de X, sino de Y" y sus variantes ("no es X, es Y").
- Enumeraciones de tres por reflejo (tres adjetivos, tres ejemplos, tres frases paralelas).
- Vocabulario inflado: "crucial", "fundamental", "clave", "panorama", "navegar" (en sentido figurado), "desafíos y oportunidades", "un antes y un después", "poner sobre la mesa", "abordar".
- Rayas o guiones largos para incisos en exceso; preferir comas, paréntesis o punto.
- Series de preguntas retóricas y cierres moralizantes o de "llamado a la reflexión".
- Negritas, viñetas, subtítulos o emojis dentro del cuerpo de la columna.
- Equilibrio artificial ("por un lado… por otro…") cuando la columna sostiene una postura.

Preferir: oraciones concretas, sujeto y verbo claros, datos y nombres propios en lugar de abstracciones, una tesis sostenida de principio a fin.

## Terminología política

- Cuando se hable de Morena, PT y Partido Verde (PVEM) en conjunto, se dice **"coalición"**.
- Si se menciona solo uno o dos de esos partidos, se nombran por separado; "coalición" se reserva para los tres juntos.

## Estructura del repositorio

- `borradores/`: columnas en proceso.
- `publicadas/`: versión final tal como se publicó.
- `.claude/skills/columna/`: skill para escribir una columna paso a paso (`/columna`).

Nombre de archivo: `AAAA-MM-DD-medio-tema.md`, donde la fecha es la de entrega y `medio` es `soberano` o `spr`. Ejemplo: `2026-12-08-soberano-presupuesto-michoacan.md`.
