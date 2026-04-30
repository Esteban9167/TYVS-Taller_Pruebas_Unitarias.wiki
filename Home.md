# Taller de Pruebas Unitarias — TDD con Clean Architecture

**Curso:** Testing y Validación de Software · Universidad de La Sabana  
**Integrantes:** Juanita Parra· Alejandro Parra · Esteban Sequeda 

---

## 1. Resumen del dominio

El sistema modela la inscripción de votantes para una registraduría electoral.  
La clase principal es `Registry` con el método `registerVoter(Person)`.

**Reglas de negocio:**

- Persona `null` → `INVALID`
- Persona no viva → `DEAD`
- Edad `< 0` o `> 120` → `INVALID_AGE`
- Edad `< 18` → `UNDERAGE`
- Documento repetido → `DUPLICATED`
- Persona válida y única → `VALID`

**Código fuente:**  
[`Registry.java`](https://github.com/Esteban9167/TYVS-Taller_Pruebas_Unitarias/blob/master/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java) · [`RegistryTest.java`](https://github.com/Esteban9167/TYVS-Taller_Pruebas_Unitarias/blob/master/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)

---

## 2. Historia TDD — Red → Green → Refactor

### Ciclo 1 — Registro válido

**RED** — Se escribe `shouldReturnValidWhenPersonIsAdultAndDocumentIsUnique`. Falla porque el método no tiene lógica real.

**GREEN** — Se implementa el retorno mínimo de `VALID` cuando la persona cumple todas las condiciones.

**REFACTOR** — Se ordena el método dejando el flujo feliz al final para mejorar legibilidad.

---

### Ciclo 2 — Persona muerta

**RED** — Se escribe `shouldReturnDeadWhenPersonIsNotAlive`. Falla porque no se valida `alive`.

**GREEN** — Se agrega `if (!p.isAlive()) return RegisterResult.DEAD;`

**REFACTOR** — Se mueve esta validación justo después del chequeo de `null`, evitando evaluaciones innecesarias.

---

### Ciclo 3 — Edad y duplicados

**RED** — Se crean las pruebas:
- `shouldReturnUnderageWhenAgeIsBelow18`
- `shouldReturnInvalidAgeWhenAgeIsNegative`
- `shouldReturnInvalidAgeWhenAgeExceeds120`
- `shouldReturnDuplicatedWhenDocumentAlreadyRegistered`
- `shouldReturnValidWhenAgeIsExactly18`
- `shouldReturnValidWhenAgeIsExactly120`

Todas fallan porque no existen validaciones de edad ni control de duplicados.

**GREEN** — Se implementa validación de rango de edad y se agrega un `Set<Integer>` para controlar IDs registrados.

**REFACTOR** — Se extraen constantes `MIN_VOTING_AGE = 18` y `MAX_AGE = 120`. Las validaciones quedan en orden: `null` → vida → rango de edad → mayoría → duplicado → registro exitoso.

---

## 3. Patrón AAA

Todas las pruebas siguen la estructura Arrange · Act · Assert:

```java
@Test
public void shouldReturnValidWhenPersonIsAdultAndDocumentIsUnique() {
    // Arrange
    Registry registry = new Registry();
    Person person = new Person("Ana", 1, 30, Gender.FEMALE, true);

    // Act
    RegisterResult result = registry.registerVoter(person);

    // Assert
    Assert.assertEquals(RegisterResult.VALID, result);
}
```

Esto hace que cada prueba sea fácil de leer: se sabe qué se prepara, qué se ejecuta y qué se verifica.

---

## 4. Clases de Equivalencia y Valores Límite

| # | Entrada | Resultado esperado | Test |
|---|---|---|---|
| 1 | edad=30, vivo=true, id único | `VALID` | `shouldReturnValidWhenPersonIsAdultAndDocumentIsUnique` |
| 2 | vivo=false | `DEAD` | `shouldReturnDeadWhenPersonIsNotAlive` |
| 3 | edad=17 | `UNDERAGE` | `shouldReturnUnderageWhenAgeIsBelow18` |
| 4 | edad=18 (límite inferior) | `VALID` | `shouldReturnValidWhenAgeIsExactly18` |
| 5 | edad=120 (límite superior) | `VALID` | `shouldReturnValidWhenAgeIsExactly120` |
| 6 | edad=121 | `INVALID_AGE` | `shouldReturnInvalidAgeWhenAgeExceeds120` |
| 7 | edad=-1 | `INVALID_AGE` | `shouldReturnInvalidAgeWhenAgeIsNegative` |
| 8 | mismo id registrado 2 veces | `DUPLICATED` | `shouldReturnDuplicatedWhenDocumentAlreadyRegistered` |
| 9 | person=null | `INVALID` | `shouldReturnInvalidWhenPersonIsNull` |

Los valores **17/18** y **120/121** son los bordes críticos donde suelen ocurrir errores de lógica condicional.

---

## 5. Escenarios BDD

```
Escenario 1 — Registro exitoso
  Dado que hay una persona viva, con 30 años y documento único
  Cuando se intenta registrar
  Entonces el resultado es VALID

Escenario 2 — Persona fallecida
  Dado que la persona tiene alive=false
  Cuando se intenta registrar
  Entonces el resultado es DEAD

Escenario 3 — Menor de edad
  Dado que la persona tiene 17 años
  Cuando se intenta registrar
  Entonces el resultado es UNDERAGE

Escenario 4 — Límite inferior válido
  Dado que la persona tiene exactamente 18 años
  Cuando se intenta registrar
  Entonces el resultado es VALID

Escenario 5 — Edad fuera de rango
  Dado que la persona tiene 121 años
  Cuando se intenta registrar
  Entonces el resultado es INVALID_AGE

Escenario 6 — Duplicado
  Dado que ya existe un registro con id=200
  Cuando se intenta registrar otra persona con el mismo id
  Entonces el resultado es DUPLICATED

Escenario 7 — Entrada nula
  Dado que la referencia a la persona es null
  Cuando se intenta registrar
  Entonces el resultado es INVALID
```

---

## 6. Cobertura — JaCoCo

Generado con `mvn clean verify`. Reporte en `target/site/jacoco/index.html`.

![Reporte JaCoCo](https://github.com/Esteban9167/TYVS-Taller_Pruebas_Unitarias/blob/master/img/jacoco-global.png?raw=true)

| Paquete | Instrucciones | Ramas |
|---|---|---|
| `domain.model` | 93% | n/a |
| `domain.service` | 100% | 100% |
| **Total** | **95%** | **100%** |

Las instrucciones no cubiertas en `domain.model` corresponden a getters de `Person` que no son invocados directamente en las pruebas del dominio (como `getName()` y `getGender()`), lo cual no afecta la validación de las reglas de negocio.

---

## 7. Gestión de Defectos

Archivo completo: [`defectos.md`](https://github.com/Esteban9167/TYVS-Taller_Pruebas_Unitarias/blob/master/defectos.md)

| ID | Caso | Resultado esperado | Resultado obtenido | Estado |
|---|---|---|---|---|
| 01 | edad=-1 | `INVALID_AGE` | `VALID` | Cerrado ✅ |
| 02 | alive=false | `DEAD` | `VALID` | Cerrado ✅ |
| 03 | id duplicado | `DUPLICATED` | `VALID` | Cerrado ✅ |

Los tres defectos fueron detectados por las pruebas en fase RED y corregidos en la fase GREEN del ciclo TDD correspondiente.
