# Taller de Pruebas Unitarias — TDD con Clean Architecture

> **Curso:** Testing y Validación de Software · **Universidad de La Sabana**
> **Integrantes:** _(reemplaza con tus nombres)_

---

## Tabla de contenidos

1. [Resumen del dominio](#1-resumen-del-dominio)
2. [TDD — Red → Green → Refactor](#2-tdd--red--green--refactor)
3. [Patrón AAA — Arrange · Act · Assert](#3-patrón-aaa--arrange--act--assert)
4. [Clases de Equivalencia y Valores Límite](#4-clases-de-equivalencia-y-valores-límite)
5. [Escenarios BDD — Given · When · Then](#5-escenarios-bdd--given--when--then)
6. [Resultados de Cobertura — JaCoCo](#6-resultados-de-cobertura--jacoco)
7. [Gestión de Defectos](#7-gestión-de-defectos)
8. [Reflexión Final](#8-reflexión-final)

---

## 1. Resumen del dominio

El sistema modela el proceso de inscripción de votantes para una **registraduría electoral**.

### Reglas de negocio

- Solo se registran personas **vivas**.
- Solo se registran personas con **edad entre 18 y 120 años**.
- **No se permiten duplicados** (mismo número de documento).
- Una persona `null` o con `id ≤ 0` se considera entrada **inválida**.

### Estructura del proyecto (Clean Architecture por paquetes)

```
src/
 ├─ main/java/edu/unisabana/tyvs/
 │   ├─ domain/
 │   │   ├─ model/          → Person.java, Gender.java, RegisterResult.java
 │   │   └─ service/        → Registry.java
 └─ test/java/edu/unisabana/tyvs/
     └─ domain/
         └─ service/        → RegistryTest.java
```

### Modelos principales

| Clase / Enum | Valores |
|---|---|
| `RegisterResult` | `VALID`, `DUPLICATED`, `INVALID`, `DEAD`, `UNDERAGE`, `INVALID_AGE` |
| `Gender` | `MALE`, `FEMALE`, `UNIDENTIFIED` |
| `Person` | `name`, `id`, `age`, `gender`, `alive` |

---

## 2. TDD — Red → Green → Refactor

Cada iteración sigue el ciclo: escribir una prueba que **falla** (🔴), implementar el **mínimo** para que pase (🟢), y luego **refactorizar** sin romper nada (🔵).

---

### Iteración 1 — Persona válida

#### 🔴 RED — prueba que falla

```java
@Test
public void shouldRegisterValidPerson() {
    Registry registry = new Registry();
    Person person = new Person("Ana", 1, 30, Gender.FEMALE, true);

    RegisterResult result = registry.registerVoter(person);

    Assert.assertEquals(RegisterResult.VALID, result);
}
```

> La prueba falla porque `Registry.registerVoter` aún no existe (o devuelve `null`).

#### 🟢 GREEN — implementación mínima

```java
public RegisterResult registerVoter(Person p) {
    return RegisterResult.VALID;
}
```

#### 🔵 REFACTOR

Sin duplicación aún. El código queda como está.

---

### Iteración 2 — Persona muerta

#### 🔴 RED — prueba que falla

```java
@Test
public void shouldRejectDeadPerson() {
    Registry registry = new Registry();
    Person dead = new Person("Carlos", 2, 40, Gender.MALE, false);

    RegisterResult result = registry.registerVoter(dead);

    Assert.assertEquals(RegisterResult.DEAD, result);
}
```

> Falla porque el método devuelve siempre `VALID`.

#### 🟢 GREEN — implementación mínima

```java
public RegisterResult registerVoter(Person p) {
    if (!p.isAlive()) return RegisterResult.DEAD;
    return RegisterResult.VALID;
}
```

#### 🔵 REFACTOR

```java
public RegisterResult registerVoter(Person p) {
    if (p == null)       return RegisterResult.INVALID;
    if (!p.isAlive())    return RegisterResult.DEAD;
    return RegisterResult.VALID;
}
```

---

### Iteración 3 — Menor de edad

#### 🔴 RED — prueba que falla

```java
@Test
public void shouldRejectUnderageAt17() {
    Registry registry = new Registry();
    Person minor = new Person("Luis", 3, 17, Gender.MALE, true);

    RegisterResult result = registry.registerVoter(minor);

    Assert.assertEquals(RegisterResult.UNDERAGE, result);
}
```

#### 🟢 GREEN — implementación mínima

```java
if (p.getAge() < MIN_AGE) return RegisterResult.UNDERAGE;
```

#### 🔵 REFACTOR

```java
private static final int MIN_AGE = 18;
private static final int MAX_AGE = 120;

public RegisterResult registerVoter(Person p) {
    if (p == null)              return RegisterResult.INVALID;
    if (p.getId() <= 0)         return RegisterResult.INVALID;
    if (!p.isAlive())           return RegisterResult.DEAD;
    if (p.getAge() < MIN_AGE)   return RegisterResult.UNDERAGE;
    if (p.getAge() > MAX_AGE)   return RegisterResult.INVALID_AGE;
    if (registered.contains(p.getId())) return RegisterResult.DUPLICATED;
    registered.add(p.getId());
    return RegisterResult.VALID;
}
```

---

### Iteración 4 — Duplicado

#### 🔴 RED — prueba que falla

```java
@Test
public void shouldRejectDuplicateVoter() {
    Registry registry = new Registry();
    Person p1 = new Person("María", 777, 25, Gender.FEMALE, true);
    Person p2 = new Person("María", 777, 25, Gender.FEMALE, true);
    registry.registerVoter(p1);

    RegisterResult result = registry.registerVoter(p2);

    Assert.assertEquals(RegisterResult.DUPLICATED, result);
}
```

#### 🟢 GREEN

Se agrega un `Set<Integer> registered` en `Registry` y se valida antes de registrar.

#### 🔵 REFACTOR

Se extrae la lógica de duplicados al método privado `isAlreadyRegistered(int id)`.

---

### Iteración 5 — Edad inválida (> 120)

#### 🔴 RED

```java
@Test
public void shouldRejectInvalidAgeOver120() {
    Registry registry = new Registry();
    Person p = new Person("Anciano", 5, 121, Gender.MALE, true);

    RegisterResult result = registry.registerVoter(p);

    Assert.assertEquals(RegisterResult.INVALID_AGE, result);
}
```

#### 🟢 GREEN

```java
if (p.getAge() > MAX_AGE) return RegisterResult.INVALID_AGE;
```

#### 🔵 REFACTOR

Constante `MAX_AGE = 120` ya extraída. Sin cambios adicionales.

---

## 3. Patrón AAA — Arrange · Act · Assert

Cada método de prueba se divide en tres bloques claramente comentados:

```java
@Test
public void shouldAcceptAdultAt18() {

    // --- Arrange: preparar datos y objetos ---
    Registry registry = new Registry();
    Person adult = new Person("Joven", 10, 18, Gender.MALE, true);

    // --- Act: ejecutar la acción bajo prueba ---
    RegisterResult result = registry.registerVoter(adult);

    // --- Assert: verificar el resultado esperado ---
    Assert.assertEquals(RegisterResult.VALID, result);
}
```

**¿Por qué usar AAA?**

- Hace evidente qué se prepara, qué se ejecuta y qué se verifica.
- Facilita que otros desarrolladores entiendan el propósito de cada prueba.
- Evita pruebas que son "cajas negras" difíciles de mantener.

---

## 4. Clases de Equivalencia y Valores Límite

| # | Clase | Entrada representativa | Resultado esperado | Test que lo cubre |
|---|---|---|---|---|
| 1 | Persona válida | edad=30, vivo=true, id=1 | `VALID` | `shouldRegisterValidPerson` |
| 2 | Persona muerta | vivo=false | `DEAD` | `shouldRejectDeadPerson` |
| 3 | Menor de edad (límite inferior) | edad=17, vivo=true | `UNDERAGE` | `shouldRejectUnderageAt17` |
| 4 | Límite válido inferior | edad=18, vivo=true | `VALID` | `shouldAcceptAdultAt18` |
| 5 | Límite válido superior | edad=120, vivo=true | `VALID` | `shouldAcceptMaxAge120` |
| 6 | Edad inválida superior | edad=121, vivo=true | `INVALID_AGE` | `shouldRejectInvalidAgeOver120` |
| 7 | Edad negativa | edad=-1, vivo=true | `INVALID_AGE` | `shouldRejectNegativeAge` |
| 8 | Persona duplicada | mismo id registrado 2 veces | `DUPLICATED` | `shouldRejectDuplicateVoter` |
| 9 | Persona nula | `null` | `INVALID` | `shouldReturnInvalidWhenPersonIsNull` |
| 10 | ID inválido | id=0 o id=-5 | `INVALID` | `shouldRejectWhenIdIsZeroOrNegative` |

### Justificación de valores límite

Los valores **17 / 18** y **120 / 121** son los bordes entre clases, donde suelen concentrarse los errores de lógica condicional (`<` vs `<=`). Probar exactamente esos bordes garantiza que las condiciones están escritas correctamente.

---

## 5. Escenarios BDD — Given · When · Then

Los siguientes escenarios expresan las reglas de negocio en lenguaje natural, alineando requisitos con validación automatizada.

---

**Escenario 1 — Registro exitoso**
```
Dado que existe una persona viva, con 30 años y un id único
Cuando intento registrarla como votante
Entonces el resultado debe ser VALID
```

---

**Escenario 2 — Persona fallecida**
```
Dado que existe una persona marcada como fallecida
Cuando intento registrarla como votante
Entonces el resultado debe ser DEAD
```

---

**Escenario 3 — Menor de edad (valor límite)**
```
Dado que existe una persona viva con 17 años
Cuando intento registrarla como votante
Entonces el resultado debe ser UNDERAGE
```

---

**Escenario 4 — Justo en el límite de edad válida**
```
Dado que existe una persona viva con exactamente 18 años
Cuando intento registrarla como votante
Entonces el resultado debe ser VALID
```

---

**Escenario 5 — Edad superior al límite**
```
Dado que existe una persona viva con 121 años
Cuando intento registrarla como votante
Entonces el resultado debe ser INVALID_AGE
```

---

**Escenario 6 — Votante duplicado**
```
Dado que una persona con id=777 ya está registrada
Cuando intento registrar nuevamente otra persona con id=777
Entonces el resultado debe ser DUPLICATED
```

---

**Escenario 7 — Entrada nula**
```
Dado que la referencia a la persona es null
Cuando intento registrarla como votante
Entonces el resultado debe ser INVALID
```

---

**Escenario 8 — ID inválido**
```
Dado que una persona tiene id=0
Cuando intento registrarla como votante
Entonces el resultado debe ser INVALID
```

---

## 6. Resultados de Cobertura — JaCoCo

Ejecutar el reporte con:

```bash
mvn clean verify
# El reporte se genera en: target/site/jacoco/index.html
```

### Captura del reporte

> 📸 _(Adjunta aquí una captura de pantalla de `target/site/jacoco/index.html`)_

### Análisis de cobertura

| Paquete | Cobertura de instrucciones | Cobertura de ramas |
|---|---|---|
| `domain.model` | _X %_ | _X %_ |
| `domain.service` | _X %_ | _X %_ |
| **Global** | **≥ 80 %** | **≥ 80 %** |

### Líneas no cubiertas (si aplica)

> _(Describe aquí qué líneas quedaron sin cubrir y por qué. Ejemplo: constructores privados de utilidad, ramas de error que requieren mocking de infraestructura, etc.)_

---

## 7. Gestión de Defectos

Archivo [`defectos.md`](defectos.md) en la raíz del repositorio.

### Defecto 01

| Campo | Detalle |
|---|---|
| **Caso** | Registrar persona con edad `-1` |
| **Resultado esperado** | `INVALID_AGE` |
| **Resultado obtenido** | `VALID` |
| **Causa probable** | Falta de validación del límite inferior de edad (`edad < 0`) |
| **Estado** | Cerrado ✅ |

### Defecto 02 _(ejemplo simulado)_

| Campo | Detalle |
|---|---|
| **Caso** | Registrar persona con `id = 0` |
| **Resultado esperado** | `INVALID` |
| **Resultado obtenido** | `VALID` |
| **Causa probable** | La condición usaba `id < 0` en lugar de `id <= 0` |
| **Estado** | Cerrado ✅ |

---

## 8. Reflexión Final

### ¿Qué escenarios no se cubrieron y por qué?

> _(Ejemplo: no se probó el comportamiento con `Gender.UNIDENTIFIED` porque las reglas de negocio actuales no dependen del género. Tampoco se probaron nombres vacíos o con caracteres especiales, ya que `Person` no valida el campo `name`.)_

### ¿Qué defectos reales detectaron los tests?

> _(Ejemplo: las pruebas de valores límite `edad = -1` e `id = 0` detectaron condiciones incorrectas en la primera versión de `Registry`. Sin TDD, esos errores habrían pasado desapercibidos hasta integración.)_

### ¿Cómo mejorarías `Registry` para facilitar su prueba?

> _(Ejemplo: inyectar el repositorio de IDs como dependencia — `Registry(Set<Integer> store)` — para poder aislar las pruebas de duplicados sin depender de estado interno. También se podría separar la validación en un `VoterValidator` con método único `validate(Person)`.)_

---

> _Wiki generada como parte del Taller de Pruebas Unitarias · Maestría en Ingeniería de Software · Universidad de La Sabana · 2025_
