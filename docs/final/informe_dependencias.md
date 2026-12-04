# npm audit report

cross-spawn  7.0.0 - 7.0.6
Severity: critical
cross-spawn: Command injection on Windows when spawning batch files - https://github.com/advisories/GHSA-ghv9-86vm-4v8m
fix available via `npm audit fix`
node_modules/cross-spawn

1 critical severity vulnerability

To address all issues, run:
  npm audit fix

# Informe de dependencias

## Resumen

Se ejecutó `npm audit` para revisar las dependencias del proyecto.

La instrucción menciona 27 vulnerabilidades relacionadas con dependencias de desarrollo como Jest y ESLint. Sin embargo, la ejecución actual de `npm audit` reporta una sola vulnerabilidad crítica en una dependencia transitiva, lo que sugiere que varias dependencias fueron actualizadas previamente.

## Tabla de dependencias

| Paquete | Severidad | Tipo | Decisión |
|----------|----------|----------|----------|
| cross-spawn | Crítica | Desarrollo (dependencia transitiva) | Actualizar en una revisión controlada mediante `npm audit fix` |

## Detalle

### cross-spawn

- Severidad: Crítica
- Rango afectado: 7.0.0 - 7.0.6
- Riesgo:
  - Command injection on Windows when spawning batch files.
  - Argument injection on Windows via backslashes before a double quote.
- Recomendación de npm:
  ```bash
  npm audit fix
  ```

## Evidencia

Resultado obtenido con:

```bash
npm audit
```

```text
1 critical severity vulnerability

To address all issues, run:
npm audit fix
```
![alt text](image-1.png)

# Informe de dependencias

## Resumen

Se ejecutó `npm audit` para evaluar el estado de seguridad de las dependencias del proyecto.

La evidencia obtenida reporta una vulnerabilidad crítica asociada al paquete `cross-spawn`. Aunque la instrucción hace referencia a 27 vulnerabilidades relacionadas con dependencias de desarrollo como Jest y ESLint, la ejecución actual de `npm audit` muestra únicamente una vulnerabilidad activa, lo que indica que parte de las dependencias ya fueron actualizadas o que el árbol de dependencias es diferente al utilizado como referencia.

## Tabla de dependencias

| Paquete | Severidad | Tipo | Decisión |
|----------|----------|----------|----------|
| cross-spawn | Crítica | Desarrollo (dependencia transitiva) | Actualizar posteriormente mediante una revisión controlada con `npm audit fix` |

## Detalle de la vulnerabilidad

### cross-spawn

- Versión afectada: 7.0.0 - 7.0.6
- Severidad: Crítica
- Impacto:
  - Command injection on Windows when spawning batch files.
  - Argument injection on Windows via backslashes before a double quote.
- Recomendación de npm:
  ```bash
  npm audit fix
  ```

## Evidencia

Comando ejecutado:

```bash
npm audit
```

Resultado resumido:

```text
1 critical severity vulnerability

To address all issues, run:
npm audit fix
```

## Conclusión

La vulnerabilidad detectada corresponde a una dependencia transitiva utilizada durante el proceso de desarrollo. No se utilizó `npm audit fix --force`, siguiendo las instrucciones de la actividad y evitando modificaciones automáticas potencialmente incompatibles con el proyecto.