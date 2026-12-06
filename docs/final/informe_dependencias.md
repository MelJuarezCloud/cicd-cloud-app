# Informe de dependencias

## Resumen

Se ejecutó `npm audit` para evaluar el estado de seguridad de las dependencias utilizadas en el proyecto.

Durante la instalación de dependencias en la Fase 3, npm informó 27 vulnerabilidades. La ejecución de `npm audit` del 04/12/2026 reporta 1 vulnerabilidad crítica asociada al paquete `cross-spawn`. No se pudo determinar la causa de la diferencia; se registra el dato tal como lo muestra npm.

## Datos de auditoría

- Fecha: 04/12/2026
- npm: 11.19.1
- Rama auditada: feature/t03-informe-dependencias
- Node: v24.22.2
- Commit auditado: 646b248

## Tabla de dependencias

| Paquete | Severidad | Tipo | Decisión |
|----------|----------|----------|----------|
| cross-spawn | Crítica | Dependencia transitiva de desarrollo | Revisar y actualizar mediante `npm audit fix` en una actualización controlada. |

## Detalle de la vulnerabilidad

### cross-spawn

- Versión afectada: 7.0.0 - 7.0.6
- Severidad: Crítica
- Impacto:
  - Command injection on Windows when spawning batch files.
  - Argument injection on Windows mediante el uso de barras invertidas antes de comillas dobles.
- Recomendación de npm:

```bash
npm audit fix
```

## Evidencia

### Comando ejecutado

```bash
npm audit
```

### Resultado obtenido

```text
cross-spawn 7.0.0 - 7.0.6
Severity: critical
cross-spawn: Command injection on Windows when spawning batch files
https://github.com/advisories/GHSA-ghv9-86vm-4v8m

fix available via npm audit fix

node_modules/cross-spawn

1 critical severity vulnerability

To address all issues, run:
npm audit fix
```

### Resultado de npm audit --omit=dev

**Comando ejecutado:**

```bash
npm audit --omit=dev
```

**Resultado:**

```text
found 0 vulnerabilities
```


## Conclusión

La auditoría realizada permitió identificar una vulnerabilidad crítica asociada a la dependencia transitiva `cross-spawn`, reportada por `npm audit`. Asimismo, la ejecución de `npm audit --omit=dev` mostró el resultado `found 0 vulnerabilities`, lo que indica que no existen vulnerabilidades en las dependencias de producción y que el hallazgo está relacionado con dependencias utilizadas durante el desarrollo. No se ejecutó `npm audit fix --force`, siguiendo las instrucciones de la actividad y evitando cambios automáticos que pudieran afectar la estabilidad o compatibilidad del proyecto. Los resultados fueron documentados como evidencia del estado actual de las dependencias y servirán como referencia para futuras tareas de mantenimiento.
