<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Registraduría — Taller de Pruebas Unitarias y TDD</h1>
<h2>Inicio</h2>
<p>El taller consiste en implementar <code>Registry.registerVoter(Person)</code>, el servicio de una
registraduría que decide si una persona queda habilitada como votante. Recibe un <code>Person</code>
(nombre, id, edad, género, si está viva) y aplica 7 reglas de negocio en orden, deteniéndose en
la primera que falla:</p>

# | Regla | Resultado si falla
-- | -- | --
R1 | La persona no puede ser nula | INVALID
R2 | El id debe ser positivo (id > 0) | INVALID
R3 | La persona debe estar viva | DEAD
R4 | La edad debe ser biológicamente posible (0 ≤ edad ≤ 120) | INVALID_AGE
R5 | La persona debe ser mayor de edad (edad ≥ 18) | UNDERAGE
R6 | Solo una inscripción por id | DUPLICATED
R7 | Si cumple todo lo anterior | VALID


<p>Cada una corrió 1000 casos generados aleatoriamente por jqwik y en ninguna de mis ejecuciones
falló ninguna, así que no tengo un contraejemplo reducido (shrunk) real que mostrar — lo cual
tiene sentido, porque las mismas reglas ya estaban cubiertas por las pruebas de ejemplo y por la
implementación corregida.</p>
<hr>
<h2>Gestión de defectos</h2>
<p>Documenté 5 defectos en <code>defectos.md</code>, todos resueltos, que fui encontrando al ir extendiendo la
implementación desde la iteración 2 hasta las 7 reglas completas. El más interesante fue el que
tiene que ver con el orden de evaluación: al agregar la validación del id, la puse después de la
validación de "persona viva" en vez de antes, así que una persona con id inválido y además
muerta devolvía <code>DEAD</code> en vez de <code>INVALID</code>. No lo encontré con una entrada rara, sino releyendo
con calma la tabla de reglas del enunciado para ver en qué orden debían ir.</p>
<hr>
<h2>Reflexión final</h2>
<p><strong>¿Qué me faltó cubrir?</strong> No agregué una prueba para "la misma persona registrada tres veces",
porque el comportamiento en la tercera llamada es idéntico al de la segunda (cae en la misma
rama <code>DUPLICATED</code>) y no aporta un caso nuevo. Tampoco probé concurrencia: <code>Registry</code> no es
thread-safe (<code>HashSet</code> no lo es), pero el taller pide el dominio de negocio en un solo hilo, así
que lo dejé fuera a propósito.</p>
<p><strong>¿Qué me enseñó esto sobre TDD?</strong> Que las pruebas no reemplazan leer bien el enunciado. El
defecto del orden de evaluación no lo atrapó una prueba con datos exóticos, sino detenerme a
releer la tabla de reglas antes de decidir dónde insertar la nueva validación. TDD me ayudó a
confirmar que la corrección funcionaba, pero quien encontró el problema fui yo leyendo la
especificación con cuidado.</p>
<p><strong>¿Cómo mejoraría <code>Registry</code>?</strong> Separaría la validación pura (una función que solo decide el
resultado) del efecto secundario de guardar el id en <code>registeredIds</code>, para poder probar las
reglas sin depender del estado del <code>Set</code>. Y cambiaría el <code>Set&lt;Integer&gt;</code> por una interfaz
inyectada por constructor, para poder probar <code>Registry</code> con un doble de prueba y, más adelante,
cambiar cómo se almacenan los ids sin tocar la lógica de negocio.</p></body></html><!--EndFragment-->
</body>
</html>