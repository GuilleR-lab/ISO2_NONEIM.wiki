# Plan de Mantenimiento

## 1. Introducción

Este documento recoge el plan de mantenimiento del sistema de alquiler de 
viviendas desarrollado por NONEIM. El objetivo es garantizar la calidad, 
estabilidad y evolución del software tras su entrega.

## 2. Tipos de Mantenimiento

### 2.1 Mantenimiento Correctivo
Corrección de errores detectados durante las pruebas o en producción.

**Herramientas utilizadas:**
- **SpotBugs** — detecta bugs potenciales en el código Java
- **PMD** — detecta código problemático y malas prácticas
- **JUnit** — los tests automatizados alertan de regresiones

**Proceso:**
1. SpotBugs o PMD detectan un problema al ejecutar `mvn verify`
2. Se abre una issue en GitHub describiendo el bug
3. Se corrige en una rama separada
4. Se verifica que los tests siguen pasando
5. Se hace merge a la rama principal

### 2.2 Mantenimiento Perfectivo
Mejora de la calidad del código sin cambiar su funcionalidad.

**Acciones realizadas:**
- Resolución de issues detectadas por SonarQube (134 → 12 issues)
- Adición de mensajes descriptivos en todas las assertions de los tests
- Eliminación de imports no utilizados en los tests

### 2.3 Mantenimiento Adaptativo
Adaptación del sistema a cambios en el entorno o requisitos.

**Acciones previstas:**
- Actualización de dependencias de Spring Boot cuando salgan nuevas versiones
- Adaptación a nuevos requisitos funcionales del cliente

## 3. Herramientas de Análisis Estático

| Herramienta | Versión | Propósito | Comando |
|-------------|---------|-----------|---------|
| PMD | 7.0.0 | Detección de malas prácticas | `mvn pmd:pmd` |
| SpotBugs | 4.8.3.1 | Detección de bugs potenciales | `mvn spotbugs:spotbugs` |
| JaCoCo | 0.8.12 | Cobertura de tests | `mvn test` |
| SonarQube | 10.4.1 | Análisis de calidad global | `mvn sonar:sonar` |

## 4. Resultados del Análisis

### PMD
- **Violaciones detectadas:** 0
- **Conclusión:** El código cumple las reglas de estilo y buenas prácticas de PMD

### SpotBugs
- **Bugs detectados:** 0
- **Conclusión:** No se detectaron bugs potenciales en el código

### SonarQube
- **Issues iniciales:** 134
- **Issues tras mantenimiento perfectivo:** 12
- **Issues restantes:** Corresponden a complejidad ciclomática alta en 
controladores, pendientes de refactorizar

## 5. Proceso de Ejecución del Plan

Para ejecutar el análisis completo de mantenimiento:

```bash
mvn verify
```

Esto ejecuta en orden:
1. Compilación del proyecto
2. Tests unitarios (JUnit + JaCoCo)
3. Análisis PMD
4. Análisis SpotBugs

Los informes quedan en `target/` para su revisión.

## 6. Periodicidad

- **En cada commit** — los tests se ejecutan automáticamente
- **En cada entrega** — se ejecuta el análisis completo con SonarQube
- **Mensualmente** — revisión de dependencias y actualización si procede