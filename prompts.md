# Prompts IA documentados (mínimo 8)

1) Modelado de datos
- Objetivo: Refinar y validar el esquema JSON para persistencia en `localStorage`.
- Prompt:
  "Diseña un esquema JSON para una SPA financiera que maneje múltiples usuarios, movimientos (ingresos/gastos), categorías y presupuestos mensuales. Incluye campos necesarios para auditoría, versión del esquema y ejemplos de entrada."
- Resultado esperado: Estructura clara y ejemplos JSON de `users`, `movements`, `budgets`, `meta`.
- Análisis crítico: Verificar que incluye `userId` referencial, fechas ISO, y versión para migraciones. Asegurarse de no guardar información sensible sin protección.

2) Diseño de arquitectura
- Objetivo: Obtener recomendación modular para frontend SPA sin backend.
- Prompt:
  "Recomienda una arquitectura modular para una SPA financiera sin backend usando solo JavaScript nativo y localStorage. Propón módulos, responsabilidades y cómo manejar migraciones de esquema."
- Resultado esperado: Lista de módulos (storage, models, services, ui), explicación de responsabilidades y estrategia de migración.
- Análisis crítico: Confirmar separación de responsabilidades y si el patrón soporta pruebas unitarias.

3) Funciones de cálculo
- Objetivo: Definir funciones para cálculos financieros (balance, totales por categoría/periodo).
- Prompt:
  "Genera funciones en pseudocódigo para calcular: total ingresos, total gastos, balance, porcentaje por categoría y variación mensual. Considera inputs: lista de movimientos y rango de fechas."
- Resultado esperado: Pseudocódigo claro y casos de borde (sin movimientos, división por cero).
- Análisis crítico: Verificar manejo de tipos numéricos y redondeo.

4) Control de acceso por rol
- Objetivo: Definir reglas de acceso (Usuario vs Admin) en SPA sin backend.
- Prompt:
  "Describe un esquema seguro de control de vistas y permisos en una SPA sin backend donde el rol se guarda en localStorage. Indica limitaciones de seguridad y mitigaciones."
- Resultado esperado: Reglas claras y advertencias sobre no confiar en el cliente para seguridad real.
- Análisis crítico: Recordar que la seguridad completa requiere backend; aquí es simulado y debe documentarse.

5) Optimización de localStorage
- Objetivo: Minimizar lecturas/escrituras y mantener integridad.
- Prompt:
  "Proporciona técnicas para optimizar el uso de localStorage en una SPA (batch writes, esquema versionado, índices en memoria). Da ejemplos prácticos."
- Resultado esperado: Recomendaciones para `mutate()` único, caching en memoria y compacción de datos.
- Análisis crítico: Comprobar riesgos de concurrencia entre pestañas y proponer `storage` events para sincronización.

6) Refactorización
- Objetivo: Sugerir cómo refactorizar el módulo de UI para separar lógica de presentación.
- Prompt:
  "Propón un plan de refactorización para separar la lógica de negocio del módulo de UI en una SPA vanilla. Incluye pasos, pruebas necesarias y ejemplos de interfaces entre módulos."
- Resultado esperado: Plan paso a paso, contratos (functions) entre UI y servicios.
- Análisis crítico: Evaluar coste-beneficio y compatibilidad con código existente.

7) Mejora de rendimiento
- Objetivo: Reducir latencia y uso de CPU en páginas con muchos movimientos.
- Prompt:
  "Sugiere optimizaciones para listar grandes cantidades de movimientos en una SPA sin librerías: virtual scrolling, paginación, y uso de requestIdleCallback. Explica implementación básica."
- Resultado esperado: Técnicas aplicables y trade-offs.
- Análisis crítico: Determinar cuándo migrar a Web Worker o usar IndexedDB.

8) Generación de reportes
- Objetivo: Diseñar funciones para generar reportes consolidados y exportar a CSV.
- Prompt:
  "Escribe pseudocódigo para generar reportes consolidados por usuario y por categoría, y cómo exportarlos a CSV desde una SPA. Incluye encabezados y manejo de formatos numéricos."
- Resultado esperado: Pseudocódigo y ejemplo CSV.
- Análisis crítico: Revisar formato de fechas y codificación para compatibilidad (UTF-8), y considerar paginación en exportes grandes.


Cada prompt puede usarse con herramientas IA para iterar esquema y funciones, y debe integrarse en el proceso de diseño y QA.
