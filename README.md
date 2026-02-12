# Sistema de Gestión Financiera Multiperfil (Frontend)

Proyecto SPA sin backend. Persistencia completa en `localStorage`.

## Estructura de carpetas

- index.html
- Style.css
- src/
  - storage.js        (gestor único de localStorage)
  - models.js         (fábricas de datos)
  - auth.js           (login/logout/session)
  - users.js          (CRUD usuarios)
  - movements.js      (CRUD movimientos y cálculos)
  - budgets.js        (gestión presupuestos)
  - reports.js        (reportes consolidados)
  - ui.js             (render y control de vistas)
  - app.js            (entrada y ruteo simple)

## Justificación del framework CSS
He elegido **Bootstrap** por su madurez, componentes listos para producción y facilidad para construir una UI profesional y responsiva sin añadir JS externo complejo. Tailwind es más flexible pero requeriría más scaffolding para diseño visual inmediato.

## Modelado de datos (localStorage)
La aplicación guarda un único objeto JSON bajo la clave `sgfm_db_v1` con la forma:

{
  meta: { createdAt, version },
  users: [ { id, name, email, role, createdAt } ],
  movements: [ { id, userId, type, category, amount, date, note } ],
  budgets: [ { id, userId, year, month, amount } ]
}

## Patrón arquitectónico
Aplicación modular basada en ES modules, separación clara:
- storage: persistencia y esquema central
- models: creación/validación de entidades
- api modules: users, movements, budgets, reports
- auth: control de sesión y roles
- ui: render y flujo de vistas

Este patrón favorece testabilidad, mantenimiento y escalado.

## Flujo general
1. `app.js` inicializa `storage` y decide si hay sesión.
2. `ui.js` renderiza `login` o el dashboard según el rol.
3. Operaciones (CRUD) usan los módulos de dominio que actualizan `localStorage` vía `storage.mutate`.
4. `reports.js` consulta modelos para generar consolidado y detectar sobrepresupuesto.

## Buenas prácticas aplicadas
- Persistencia centralizada (un solo punto de verdad en localStorage).
- Separación de responsabilidades por módulos.
- Esquema JSON versionado (`sgfm_db_v1`) para migraciones futuras.
- Uso de ES modules para encapsulación.
- UI responsive con Bootstrap.

## Recomendaciones de mejora
- Añadir tests unitarios (Jest o similar) para lógica financiera.
- Extraer visualizaciones a canvas/SVG o librería (Chart.js) para gráficos reales.
- Cifrar o proteger localStorage si se requiere sensibilidad.
- Add export/import de datos (JSON) para backup.

## Cómo probar
Abrir `index.html` en un navegador moderno. Usuarios de ejemplo:
- admin@sgf.local (Administrador Financiero)
- demo@sgf.local (Usuario)


