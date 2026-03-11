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

