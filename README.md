# Proyecto Resolución Lógica

**Motor de resolución con unificación**

## Diagrama del proceso

```mermaid
flowchart TD
    A[Reglas en texto] --> B[Traducción a forma normal conjuntiva]
    Q[Consulta] --> N[Negar la consulta]
    B --> C[Conjunto de cláusulas]
    N --> C
    C --> D[Resolver cada par de cláusulas<br/>unificando literales opuestos]
    D --> E{¿Cláusula vacía?}
    E -- sí --> V[Teorema verdadero]
    E -- no --> F{¿Hay cláusulas nuevas?}
    F -- sí --> C
    F -- no --> FALSO[No se puede demostrar]
```

Demostrador de teoremas para lógica de primer orden por **refutación**: se niega la consulta, se agrega a la base de conocimiento y se aplica resolución hasta obtener la cláusula vacía.

## Qué implementa

- Representación de literales (`Hombre(x)`, `~Odia(Marco, Cesar)`).
- Algoritmo de **unificación** con sustituciones.
- Traducción de reglas a forma normal conjuntiva (implicaciones y disyunciones).
- Bucle de resolución con detección de cláusulas repetidas y límite de iteraciones.

## Formato de entrada

| Tipo | Ejemplo |
|------|---------|
| Hecho | `Posee(Nono, M1)` |
| Implicación | `Misil(x) & Posee(Nono,x) => Vende(West,x,Nono)` |
| Disyunción | `Romano(x) \| Griego(x)` |

Las variables empiezan en minúscula y las constantes en mayúscula.

## Ejecución

Abre `motor_resolucion.ipynb` en Jupyter y ejecuta la celda. Ingresa las reglas una por una, escribe `FIN` y luego la consulta (por ejemplo `Criminal(West)`).


---

Proyecto del curso de Inteligencia Artificial, Pontificia Universidad Javeriana.
**Grupo Axiom:** Sophie Mejía · Santiago Ibáñez · Joel Martínez · Esteban Blanco
