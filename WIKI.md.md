# Registraduría: Taller de Pruebas Unitarias y TDD

## Inicio

El taller consiste en implementar [`Registry.registerVoter(Person)`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java), el servicio de una
registraduría que decide si una persona queda habilitada como votante. Recibe un [`Person`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/model/Person.java)
(nombre, id, edad, género, si está viva) y aplica 7 reglas de negocio en orden, deteniéndose en
la primera que falla:

| Regla | Descripción | Resultado si falla |
|-------|-------------|---------------------|
| R1 | La persona no puede ser nula | `INVALID` |
| R2 | El id debe ser positivo (`id > 0`) | `INVALID` |
| R3 | La persona debe estar viva | `DEAD` |
| R4 | La edad debe ser biológicamente posible (`0 ≤ edad ≤ 120`) | `INVALID_AGE` |
| R5 | La persona debe ser mayor de edad (`edad ≥ 18`) | `UNDERAGE` |
| R6 | Solo una inscripción por id | `DUPLICATED` |
| R7 | Si cumple todo lo anterior | `VALID` |

Trabajé sobre el dominio puro, sin frameworks ni infraestructura, siguiendo TDD (Red → Green →
Refactor), con el patrón AAA, clases de equivalencia y valores límite, escenarios BDD, y medí la
calidad de las pruebas con cobertura (JaCoCo) y mutación (PIT), más pruebas basadas en
propiedades con jqwik.

**Integrante**: Amy Jeanine Nossa Ramírez (amynora@unisabana.edu.co)

---

## TDD: cómo fui llegando a las 7 reglas
Todo el código de esta sección vive en [`Registry.java`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java) y las pruebas en
[`RegistryTest.java`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java).

Partí del punto donde quedaba la guía después de la iteración 2 (solo se validaban persona nula
y persona viva). De ahí en adelante fui agregando una regla a la vez, siempre empezando por una
prueba que fallara.

**id inválido (R2).** Escribí `shouldRejectWhenIdIsZeroOrNegative` esperando `INVALID` para
`id = 0` y para `id = -5`, y falló porque `registerVoter` todavía no validaba el id en absoluto.
La arreglé con `if (p.getId() <= 0) return RegisterResult.INVALID;`, puesta **antes** que la
validación de si la persona está viva — el orden importa, y de hecho me equivoqué la primera vez
que la escribí (lo cuento más abajo, en la sección de defectos).

**edad fuera de rango (R4).** Dos pruebas nuevas, `shouldRejectInvalidAgeUnderZero` (edad -1) y
`shouldRejectInvalidAgeOver120` (edad 121), ambas devolviendo `VALID` cuando debían devolver
`INVALID_AGE`. La corrección fue una guarda con los dos límites, y de paso saqué los números
mágicos `0` y `120` a constantes (`MIN_AGE`, `MAX_AGE`) porque ya se estaban repitiendo en el
código y en las pruebas.

**menor de edad (R5).** `shouldRejectUnderageAt17` esperaba `UNDERAGE` y obtenía `VALID`.
Agregué la guarda de mayoría de edad con la constante `ADULT_AGE = 18`, y también
`shouldAcceptAdultAt18` para fijar el borde justo al otro lado (18 años sí debe pasar).

**id duplicado (R6).** Esta fue la más interesante de implementar. `shouldRejectDuplicatedId`
registra dos personas con el mismo id y espera `VALID` la primera vez y `DUPLICATED` la segunda;
antes de implementar la regla, ambas devolvían `VALID`, porque `Registry` no tenía memoria de
nada. La solución fue agregar un `Set<Integer> registeredIds`, pero como campo de **instancia**
y no estático — si fuera estático, una prueba dejaría "sucio" el registro para la siguiente y
el resultado dependería del orden en que corrieran las pruebas. El `@BeforeEach` que crea un
`Registry` nuevo antes de cada test es lo que garantiza que queden aisladas entre sí. Ese detalle
de diseño (instancia vs. estático) no fue un capricho de estilo, tiene consecuencias directas
sobre si las pruebas son independientes o no.

---

## Patrón AAA

Así se ve una de las pruebas (ver el archivo completo en [`RegistryTest.java`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)),
siguiendo Arrange–Act–Assert:

```java
@Test
void shouldRejectDuplicatedId() {
    // Arrange: dos personas con el mismo id
    Person primeraVez = new Person("Carlos", 200, 30, Gender.MALE, true);
    Person segundaVez = new Person("Carla", 200, 25, Gender.FEMALE, true);

    // Act
    RegisterResult primerResultado = registry.registerVoter(primeraVez);
    RegisterResult segundoResultado = registry.registerVoter(segundaVez);

    // Assert
    assertEquals(RegisterResult.VALID, primerResultado);
    assertEquals(RegisterResult.DUPLICATED, segundoResultado);
}
```

Mantuve esta estructura en todas las pruebas del proyecto: los tres bloques comentados, una sola
acción bajo prueba por método (salvo cuando el propio caso, como el del duplicado, necesita dos
llamadas para manifestarse), y nombres de variables que dicen qué representan (`primeraVez`,
`segundaVez`) en vez de `p1`, `p2`.

---

## Clases de equivalencia y valores límite
Los tests de esta tabla están todos en [`RegistryTest.java`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java):

| Caso | Entrada representativa | Resultado esperado | Test |
|------|--------------------------|----------------------|--------------------|
| Persona nula | `null` | `INVALID` | `shouldReturnInvalidWhenPersonIsNull` |
| Id ≤ 0 | `id=0`, `id=-5` | `INVALID` | `shouldRejectWhenIdIsZeroOrNegative` |
| Persona muerta | `alive=false`, edad 40 | `DEAD` | `shouldRejectDeadPerson` |
| Edad < 0 (borde) | `edad=-1` | `INVALID_AGE` | `shouldRejectInvalidAgeUnderZero` |
| Edad > 120 (borde) | `edad=121` | `INVALID_AGE` | `shouldRejectInvalidAgeOver120` |
| Menor de edad (borde) | `edad=17` | `UNDERAGE` | `shouldRejectUnderageAt17` |
| Adulto (borde inferior) | `edad=18` | `VALID` | `shouldAcceptAdultAt18` |
| Adulto (borde superior) | `edad=120` | `VALID` | `shouldAcceptMaxAge120` |
| Id duplicado | mismo id dos veces | `VALID` luego `DUPLICATED` | `shouldRejectDuplicatedId` |
| Prioridad de reglas | muerta y menor (15 años) | `DEAD`, no `UNDERAGE` | `shouldPrioritizeDeadOverUnderage` |

Cada rango lo probé en sus dos extremos (17/18, 120/121) porque ahí es donde se esconden los
errores de "me pasé por uno" (`>` en vez de `>=`), que es justo lo que las pruebas de mutación
de la siguiente sección están pensadas para detectar.

---

## Escenarios BDD (Given–When–Then)
Mismos tests que en la sección anterior, en [`RegistryTest.java`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java):


| Test | Escenario |
|---|---|
| `shouldReturnInvalidWhenPersonIsNull` | Given la persona es `null`, When intento registrarla, Then el resultado es `INVALID` |
| `shouldRejectWhenIdIsZeroOrNegative` | Given la persona tiene id ≤ 0, edad 25 y está viva, When intento registrarla, Then el resultado es `INVALID` |
| `shouldRejectInvalidAgeUnderZero` | Given la persona tiene edad -1, está viva y su id es válido, When intento registrarla, Then el resultado es `INVALID_AGE` |
| `shouldRejectInvalidAgeOver120` | Given la persona tiene 121 años, está viva y su id es válido, When intento registrarla, Then el resultado es `INVALID_AGE` |
| `shouldRejectUnderageAt17` | Given la persona tiene 17 años, está viva y su id es válido, When intento registrarla, Then el resultado es `UNDERAGE` |
| `shouldAcceptAdultAt18` | Given la persona tiene 18 años, está viva y su id es válido, When intento registrarla, Then el resultado es `VALID` |
| `shouldAcceptMaxAge120` | Given la persona tiene 120 años, está viva y su id es válido, When intento registrarla, Then el resultado es `VALID` |
| `shouldRejectDuplicatedId` | Given un id ya fue registrado con éxito, When intento registrar otra persona con el mismo id, Then el resultado es `DUPLICATED` |
| `shouldPrioritizeDeadOverUnderage` | Given una persona no viva y menor de edad (15 años), When intento registrarla, Then el resultado es `DEAD`, porque la regla de "viva" se evalúa antes que la de mayoría de edad |

---

## Resultados: cobertura y mutación

Corrí `mvn clean verify` en mi computador desde la carpeta `registraduria/` para generar el
reporte de JaCoCo:

<img width="919" height="215" alt="jacoco-cobertura" src="https://github.com/user-attachments/assets/69e62ef5-6d88-4a17-a871-ce6785771a6e" />


| Paquete | Cobertura de instrucciones | Cobertura de ramas |
|---|---|---|
| `domain.model` | 93% | n/a |
| `domain.service` | 100% | 100% |
| **Total** | **95%** (6 de 148 instrucciones sin cubrir) | **100%** (0 de 14 ramas sin cubrir) |

`domain.service` es donde está [`Registry`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java), toda la lógica de negocio, y quedó al 100% en ambas
columnas. El 93% de `domain.model` son un par de getters de `Person` que ninguna prueba llama
directamente explico por qué más abajo. En todo caso, 95% global está bastante por encima del
80% mínimo que pide el taller.

Después corrí las pruebas de mutación:

```
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

<img width="822" height="287" alt="pit-resumen" src="https://github.com/user-attachments/assets/511eaba2-bf3d-450e-949a-f277cafe4a6d" />


| Paquete | Cobertura de líneas | Mutation score |
|---|---|---|
| `domain.model` (`Person.java`) | 83% (10/12) | 67% (4/6) |
| `domain.service` (`Registry.java`) | 100% (16/16) | 100% (18/18) |
| **Total** | 93% (26/28) | **92%** (22/24) |

92% de mutation score global, muy por encima del 60% mínimo, y 100% justo en la parte que
importa (la lógica de negocio de `Registry`).

**Los dos mutantes que sobrevivieron** están en [`Person.java`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/model/Person.java), en los getters `getName()` (línea
19) y `getGender()` (línea 31): PIT les cambió el valor de retorno (a `""` y a `null`
respectivamente) y ningún test lo notó.

<img width="485" height="482" alt="pit-person-mutantes" src="https://github.com/user-attachments/assets/7bbadb6b-cc81-4499-9d82-805df2c78d46" />

La razón es sencilla: ninguna de las 7 reglas de negocio usa el nombre ni el género de la
persona, `Registry` solo mira `id`, `age` y `alive`. Como ningún test llama a `getName()` ni a
`getGender()` para comprobar lo que devuelven, PIT no tiene manera de detectar si esos valores se
rompen. En cambio `getId()` y `getAge()` sí están cubiertos y sus mutantes murieron, porque
`Registry` depende de esos dos.

¿Qué prueba mataría esos dos mutantes? Una prueba directa sobre `Person`, sin pasar por
`Registry`:

```java
@Test
void gettersDevuelvenLosValoresConLosQueSeConstruyoLaPersona() {
    Person p = new Person("Ana", 1, 30, Gender.FEMALE, true);
    assertEquals("Ana", p.getName());
    assertEquals(Gender.FEMALE, p.getGender());
}
```

No la agregué porque el alcance del taller es probar `Registry.registerVoter`, no `Person` como
clase aparte, pero dejo el mutante identificado y su causa acá.

**Cobertura vs. mutación**: la cobertura de instrucciones (95%) queda un poco más alta que el
mutation score (92%), y la diferencia son exactamente esos mismos dos getters. JaCoCo cuenta la
línea como cubierta apenas se ejecuta (y sí se ejecuta, al construir cada `Person`), pero como
ninguna prueba hace una aserción sobre lo que devuelven, PIT los marca como "ejecutados pero no
verificados". Ahí se nota la diferencia entre las dos métricas: JaCoCo mide si el código corrió,
PIT mide si las aserciones son lo bastante exigentes como para notar si ese código se rompe. Una
brecha de 3 puntos, concentrada en dos getters sin lógica, no me parece preocupante.

---

## Pruebas basadas en propiedades (jqwik)

Además de las tres propiedades de referencia (persona no viva siempre rechazada, determinismo,
totalidad), agregué seis más, todas en [`RegistryPropertiesTest.java`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java):

| Propiedad | Qué verifica |
|---|---|
| `todoIdNoPositivoEsRechazado` | Todo id ≤ 0 siempre es `INVALID` |
| `todaEdadNegativaEsInvalida` | Toda edad < 0 siempre es `INVALID_AGE` |
| `todaEdadMayorA120EsInvalida` | Toda edad > 120 siempre es `INVALID_AGE` |
| `todoMenorDeEdadEsRechazado` | Toda edad entre 0 y 17, viva, id válido, siempre es `UNDERAGE` |
| `todoAdultoValidoSeRegistra` | Toda edad entre 18 y 120, viva, id válido, siempre es `VALID` |
| `elResultadoSiemprePerteneceAlEnumDeResultados` | El resultado nunca cae fuera del enum `RegisterResult` |

Cada una corrió 1000 casos generados aleatoriamente por jqwik y en ninguna de mis ejecuciones
falló ninguna, así que no tengo un contraejemplo reducido (shrunk) real que mostrar — lo cual
tiene sentido, porque las mismas reglas ya estaban cubiertas por las pruebas de ejemplo y por la
implementación corregida.

---

## Gestión de defectos

Documenté 5 defectos en [`defectos.md`](https://github.com/amyjeanine/TYVS-Taller_Pruebas_Unitarias/blob/main/defectos.md), todos resueltos, que fui encontrando al ir extendiendo la implementación desde la iteración 2 hasta las 7 reglas completas. El más interesante fue el que
tiene que ver con el orden de evaluación: al agregar la validación del id, la puse después de la
validación de "persona viva" en vez de antes, así que una persona con id inválido y además
muerta devolvía `DEAD` en vez de `INVALID`. No lo encontré con una entrada rara, sino releyendo
con calma la tabla de reglas del enunciado para ver en qué orden debían ir.

---

## Reflexión final

**¿Qué me faltó cubrir?** No agregué una prueba para "la misma persona registrada tres veces",
porque el comportamiento en la tercera llamada es idéntico al de la segunda (cae en la misma
rama `DUPLICATED`) y no aporta un caso nuevo. Tampoco probé concurrencia: `Registry` no es
thread-safe (`HashSet` no lo es), pero el taller pide el dominio de negocio en un solo hilo, así
que lo dejé fuera a propósito.

**¿Qué me enseñó esto sobre TDD?** Que las pruebas no reemplazan leer bien el enunciado. El
defecto del orden de evaluación no lo atrapó una prueba con datos exóticos, sino detenerme a
releer la tabla de reglas antes de decidir dónde insertar la nueva validación. TDD me ayudó a
confirmar que la corrección funcionaba, pero quien encontró el problema fui yo leyendo la
especificación con cuidado.

**¿Cómo mejoraría `Registry`?** Separaría la validación pura (una función que solo decide el
resultado) del efecto secundario de guardar el id en `registeredIds`, para poder probar las
reglas sin depender del estado del `Set`. Y cambiaría el `Set<Integer>` por una interfaz
inyectada por constructor, para poder probar `Registry` con un doble de prueba y, más adelante,
cambiar cómo se almacenan los ids sin tocar la lógica de negocio.