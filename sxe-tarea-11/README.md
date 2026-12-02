# Tarea 11. Configuración y carga de datos — ParguelaPlus S.L.

**Módulo:** Sistemas de Xestión Empresarial (SXE) — CFGS DAM 2  
**Curso:** 2026-2027  
**Entorno:** Odoo 19 Community Edition (Docker)

---

## Estructura del repositorio

```text
sxe-tarea-11/
├── README.md
├── docker-compose.yml
├── .env.example
├── .gitignore
├── addons/
│   └── .gitkeep
├── config/
│   └── odoo.conf
├── capturas/
│   ├── 01-dependencias-facturacion.png
│   ├── 02-datos-empresa.png
│   ├── 03-ajustes-facturacion.png
│   ├── 04-diario-banco.png
│   ├── 05-funciones-contables.png
│   ├── 06-lista-contactos.png
│   ├── 07-lista-productos.png
│   ├── 08-categoria-hardware.png
│   ├── 09-producto-ed001-impuestos.png
│   ├── 10-producto-ed001-proveedor.png
│   ├── 11-lista-facturas-emitidas.png
│   ├── 12-factura-recargo-equivalencia.png
│   ├── 13-factura-intracomunitaria.png
│   ├── 14-factura-pdf.png
│   ├── 15-lista-facturas-recibidas.png
│   ├── 16-factura-proveedor-irpf.png
│   └── 17-modulo-proyectos.png
└── datos/
    ├── importacion/
    │   ├── clientes.csv
    │   ├── proveedores.csv
    │   ├── personas_contacto.csv
    │   └── productos.csv
    └── exportacion/
        ├── clientes.xlsx
        ├── clientes_gestoria.xlsx
        ├── proveedores.xlsx
        ├── personas_contacto.xlsx
        ├── productos.xlsx
        ├── facturas_emitidas.xlsx
        └── facturas_recibidas.xlsx
```

---

## 1. Ejercicio 1. Dependencias

Tras activar el **modo desarrollador** en la base de datos `real`, se consultó la ficha técnica del módulo **Facturación (`account`)** antes y después de su instalación, filtrando por módulos _Instalados_ sin restricción de aplicaciones.

- **Módulo principal instalado:** `account` (Facturación).
- **Dependencias y módulos instalados automáticamente al instalar solo Facturación:**
  - `base` (Módulo base de Odoo)
  - `web` (Interfaz web de Odoo)
  - `base_setup` (Configuración inicial)
  - `bus` (Mensajería interna en tiempo real)
  - `web_tour` (Guías interactivas)
  - `mail` (Discuss / Chatter y notificaciones)
  - `onboarding` (Asistentes de bienvenida)
  - `product` (Productos y listas de precios)
  - `analytic` (Contabilidad analítica)
  - `portal` (Portal de clientes)
  - `digest` (Resúmenes periódicos por correo)
  - `uom` (Unidades de medida)
  - `l10n_es` (Localización fiscal española, activada al configurar el país de la empresa)

![Dependencias del módulo Facturación](capturas/01-dependencias-facturacion.png)

_(Nota: Posteriormente se instalaron exclusivamente las aplicaciones necesarias para el supuesto: **Contactos**, **Ventas**, **Compras** e **Inventario**)._

---

## 2. Ejercicio 2. Configuración

### Datos de la empresa

En _Ajustes → Usuarios y compañías → Compañías_, se configuró la ficha de **ParguelaPlus S.L.** con los datos de la hoja `Empresa`:

- **Nombre:** ParguelaPlus S.L.
- **NIF:** `ESB36102341` (con el prefijo de país `ES`)
- **Dirección:** Rúa Venezuela 45, bajo — 36203 Vigo, Pontevedra (España)
- **Contacto:** `+34 986 555 100` | `info@parguelaplus.example` | `https://parguelaplus.example`
- **Moneda:** `EUR` y logotipo corporativo cargado.

![Datos de la empresa ParguelaPlus S.L.](capturas/02-datos-empresa.png)

### Ajustes de facturación

En _Facturación → Configuración → Ajustes_ se verificó la localización fiscal **España - PyMEs (2008)** y los impuestos predeterminados al **21% B** tanto en ventas como en compras sobre precios con impuestos no incluidos:

![Ajustes de facturación y localización fiscal](capturas/03-ajustes-facturacion.png)

### Diario de banco

En _Facturación → Configuración → Diarios_, se configuró el diario **Banco (`BNK1`)** con el IBAN corporativo **BBVA** (`ES43 2080 5000 6830 1234 5678`):

![Configuración del diario de banco con IBAN](capturas/04-diario-banco.png)

### Funciones contables completas

Con el modo desarrollador activo, se habilitó el permiso técnico **Mostrar características de contabilidad completas** (_Show Full Accounting Features_) en el usuario administrador para desbloquear el Plan General Contable, los asientos contables y las cuentas en categorías y productos:

![Activación de características de contabilidad completas](capturas/05-funciones-contables.png)

---

## 3. Ejercicio 3. Importación

Todos los ficheros preparados en formato CSV UTF-8 con sus correspondientes **ID externos** (`parguela_...`) se encuentran en `datos/importacion/`.

### Orden de carga seguido

Para respetar las dependencias relacionales en Odoo (`res.partner` y `product.template`), se siguió estrictamente este orden:

1. **Etiquetas de contacto (`res.partner.category`):** Creación previa de las etiquetas de clasificación (`Cliente`, `Proveedor`, `Mayorista`, `Minorista`, `VIP`, `Administración pública`, `Intracomunitario`, `Hardware`, `Software`, `Servicios`, `Servicios profesionales`, `Alquiler`, `Educación`).
2. **Empresas y autónomos (`res.partner`):** Importación de los **8 clientes** y **5 proveedores** (`clientes.csv` y `proveedores.csv`), diferenciando sociedades (`is_company = True`) de autónomos (`is_company = False`, como _Marta Gómez Fernández_).
3. **Personas de contacto (`res.partner`):** Importación de las **12 personas de contacto** (`personas_contacto.csv`) vinculadas a sus empresas mediante `parent_id/id`.
4. **Categorías de producto (`product.category`):** Creación de las categorías (_Hardware_, _Periféricos_, _Redes_, _Formación_, _Software_ y _Servicios_) asignando las cuentas del Plan General Contable español (`700000 Ventas de mercaderías` o `705000 Prestaciones de servicios` en ingresos, y `600000 Compras de mercaderías` en gastos).
5. **Productos (`product.template`):** Importación de las **14 referencias** (`productos.csv`, de `HW-001` a `KIT-001`) con sus precios de venta, costes, impuestos (`taxes_id/id` y `supplier_taxes_id/id`) y proveedores habituales (`seller_ids/partner_id/id`).
6. **Ajustes manuales posteriores:**
   - Configuración de la unidad de medida en **Horas** para el servicio `SV-001` (_Hora de soporte técnico_).
   - Composición del pack **`KIT-001`** (_Pack puesto de trabajo_) con sus componentes.
   - Asignación de posiciones fiscales especiales: **Recargo de Equivalencia** (con _Detectar automáticamente_ activo) a _Ferretería O Castro_, y **Régimen Intracomunitario** a _Tecnologias do Minho Lda._ (Portugal).

### Errores encontrados en los datos de origen y cómo se resolvieron

- **NIF españoles sin prefijo de país:** En la hoja de cálculo original los NIF aparecían sin el código ISO. Se antepuso `ES` a todos los registros nacionales (ej. `B36102341` → `ESB36102341`) para superar la validación VIES/NIF de Odoo.
- **Diferenciación entre empresas y autónomos:** El fichero original mezclaba sociedades y personas físicas. Se identificó a _Marta Gómez Fernández_ como persona física (`is_company = False`) para que Odoo aplicase correctamente el tratamiento de profesional autónomo.
- **Separador decimal y codificación:** Se convirtieron las comas decimales de los precios y costes a punto decimal (`.`) y se guardaron los CSV en **UTF-8** para evitar caracteres corruptos en tildes y eñes (`Rúa`, `Coruña`, `Moaña`, `Autónomo`).
- **Impuestos distintos según tipo de producto:** Se separaron los ID externos de IVA del 21% de bienes (`21% B`) frente al 21% de servicios (`21% S`) y el 4% superreducido (`4% B`) para el manual impreso `ED-001`.

### Evidencias de la importación

![Lista de contactos importados](capturas/06-lista-contactos.png)

![Catálogo de productos importados](capturas/07-lista-productos.png)

![Categoría Hardware con cuentas contables](capturas/08-categoria-hardware.png)

![Producto ED-001 con IVA superreducido 4%](capturas/09-producto-ed001-impuestos.png)

![Proveedor habitual configurado en ED-001](capturas/10-producto-ed001-proveedor.png)

---

## 4. Ejercicio 4. Numeración

Para cumplir con el Reglamento de Facturación español (RD 1619/2012) y continuar la serie histórica de ParguelaPlus sin huecos:

1. Antes de confirmar la primera factura, se realizó un duplicado de seguridad de la base de datos (`real_antes_facturas`) desde el gestor de Odoo.
2. En el borrador de la primera factura de octubre, se introdujo manualmente el número **`F2026-0101`** antes de confirmarla.
3. A partir de ese patrón, Odoo generó de forma automática y correlativa las facturas **`F2026-0102`**, **`F2026-0103`**, **`F2026-0104`**, **`F2026-0105`** y **`F2026-0106`**, dejando la secuencia lista para emitir la `F2026-0107`.

![Listado correlativo de facturas emitidas F2026-0101 a F2026-0106](capturas/11-lista-facturas-emitidas.png)

---

## 5. Ejercicio 5. Facturas

### Copia de seguridad previa

- **Duplicado de base de datos realizado:** `real_antes_facturas` (creado en `http://localhost:8069/web/database/manager` justo antes de confirmar `F2026-0101` para garantizar la reversibilidad en caso de error de secuencia).

### Facturas emitidas (`F2026-0101` a `F2026-0106`)

- **Base imponible acumulada:** `9.140,00 €` | **Total facturado:** `10.507,25 €`.
- **Recargo de equivalencia (`F2026-0103` — Ferretería O Castro):** Aplicación automática del IVA 21% (`52,29 €`) más recargo de equivalencia del 5,2% (`12,95 €`) sobre base de `249,00 €`, totalizando **`314,24 €`**:

![Factura emitida con recargo de equivalencia F2026-0103](capturas/12-factura-recargo-equivalencia.png)

- **Operación intracomunitaria (`F2026-0104` — Tecnologias do Minho Lda.):** Aplicación automática de exención `0% UE B` por entrega intracomunitaria a Portugal sobre base de `2.650,50 €` (con 5% de descuento en línea), totalizando **`2.650,50 €`**:

![Factura emitida intracomunitaria F2026-0104](capturas/13-factura-intracomunitaria.png)

- **Documento impreso en PDF (`F2026-0101` — Distribuciones Atlántico S.L.):** Diseño corporativo configurado mostrando logotipo, NIF `ESB36102341`, dirección fiscal en Vigo y cuenta bancaria BBVA para el pago:

![Factura emitida F2026-0101 en formato PDF](capturas/14-factura-pdf.png)

### Facturas recibidas (`FACTU/2026/10/0001` a `0005`)

- **Base imponible acumulada:** `8.542,00 €` | **Total a pagar:** `10.089,32 €`.
- Se registraron las **5 facturas de proveedor** conservando en el campo _Referencia_ el número original de cada emisor (`ID-77812`, `LA/2026/0458`, `TV-26-10-0093`, `MG-2026-041` y `AL-2026-10`):

![Listado de facturas de proveedor con referencias](capturas/15-lista-facturas-recibidas.png)

- **Factura con retención de IRPF (`FACTU/2026/10/0004` — Marta Gómez Fernández):** Sobre una base imponible de `250,00 €` (`Ref. MG-2026-041`), se aplicó simultáneamente **IVA soportado al 21%** (`+52,50 €`) y **retención IRPF del 15%** (`-37,50 €`), resultando un total a pagar de **`265,00 €`**:

![Detalle de factura de proveedor con IVA y retención IRPF](capturas/16-factura-proveedor-irpf.png)

---

## 6. Ejercicio 6. Exportación y verificación

Se exportaron los datos desde las vistas de lista de Odoo en formato `.xlsx` (marcando la opción _Exportación compatible con la importación_ para incluir los ID externos) y se guardaron en `datos/exportacion/`.

### Tabla comparativa entre hoja de origen y Odoo

| Modelo                   | Filas en la hoja | Registros en Odoo | Diferencia y causa                                                                                                                                                                      |
| :----------------------- | :--------------: | :---------------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Clientes**             |        8         |         8         | `0` — Coincidencia exacta (`clientes.xlsx`).                                                                                                                                            |
| **Proveedores**          |        5         |         5         | `0` — Coincidencia exacta (`proveedores.xlsx`).                                                                                                                                         |
| **Personas de contacto** |        12        |        12         | `0` — Coincidencia exacta vinculadas a sus empresas (`personas_contacto.xlsx`).                                                                                                         |
| **Productos**            |        14        |  14 (+3 sistema)  | `+3` en vista global correspondientes a los productos DUA (`DUA4`, `DUA10`, `DUA21`) creados por la localización española; los 14 de ParguelaPlus coinciden al 100% (`productos.xlsx`). |
| **Facturas emitidas**    |        6         |         6         | `0` — Coincidencia exacta en número y suma total (`10.507,25 €` en `facturas_emitidas.xlsx`).                                                                                           |
| **Facturas recibidas**   |        5         |         5         | `0` — Coincidencia exacta en referencia y suma total (`10.089,32 €` en `facturas_recibidas.xlsx`).                                                                                      |

### Exportación minimizada para gestoría (RGPD)

- **Fichero:** `datos/exportacion/clientes_gestoria.xlsx`
- **Criterio aplicado:** Siguiendo el principio de **minimización de datos del RGPD**, se generó una exportación específica sin modo de actualización técnica que contiene únicamente los datos fiscales estrictamente necesarios para la gestoría (**Nombre**, **NIF**, **Calle**, **C.P.**, **Ciudad** y **País**), omitiendo teléfonos y correos electrónicos personales.

---

## 7. Ejercicio 7. Módulo adicional

- **Módulo elegido:** **Proyectos (`project`)**.
- **Justificación frente a las otras opciones:** ParguelaPlus S.L. se dedica a la consultoría informática, instalación de equipamiento y mantenimiento técnico para empresas, por lo que no realiza venta minorista en mostrador físico (donde encajaría _Punto de venta_) y tiene una plantilla reducida centrada en servicios técnicos por cliente. El módulo **Proyectos** (100% funcional en Odoo Community) permite organizar los contratos de soporte técnico en tableros Kanban y vincular directamente cada proyecto y tarea con la ficha de clientes ya importada (`res.partner`).
- **Datos introducidos:** Se creó el proyecto **"Mantenimiento anual - Hotel Ría de Arousa"** vinculado al cliente _Hotel Ría de Arousa S.A._, estructurado en tres etapas (`Pendiente`, `En curso` y `Hecho`) con tres tareas operativas:
  1. `Auditoría inicial de red y puestos` (_Pendiente_)
  2. `Actualización de licencias antivirus (8 equipos)` (_En curso_)
  3. `Revisión preventiva mensual - Octubre 2026` (_Hecho_)

![Tablero Kanban del módulo Proyectos con tareas del Hotel Ría de Arousa](capturas/17-modulo-proyectos.png)

---

## 8. Copia final

- **Fichero entregado en el aula virtual:** `real_2026-12-02.zip` (copia completa en formato `.zip` con base de datos PostgreSQL y `filestore` generada desde el gestor de bases de datos de Odoo).
- **Fecha de generación:** 2 de diciembre de 2026.

---

## 9. Incidencias

| Fecha      | Síntoma                                                                                                    | Causa                                                                                                     | Solución                                                                                                                      |
| :--------- | :--------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| 02/12/2026 | Caracteres rotos (`RÃºa`) al previsualizar los CSV iniciales en el importador de Odoo.                     | Codificación ANSI / Windows-1252 al exportar desde hoja de cálculo.                                       | Guardar todos los ficheros de `datos/importacion/` explícitamente en **UTF-8** antes de importarlos.                          |
| 02/12/2026 | Error de validación en los NIF españoles al importar contactos.                                            | Faltaba el prefijo ISO del país (`ES`) delante del NIF/CIF.                                               | Añadir `ES` delante de todos los NIF españoles y verificar que el campo `country_id` fuera `España`.                          |
| 02/12/2026 | No aparecían los campos de cuentas contables en categorías ni el Plan de Cuentas.                          | El permiso técnico de contabilidad completa viene desactivado por defecto en Odoo Community.              | Activar el modo desarrollador y marcar _Mostrar características de contabilidad completas_ en el usuario Administrador.       |
| 02/12/2026 | El recargo de equivalencia del 5,2% no se aplicaba automáticamente en la factura de _Ferretería O Castro_. | La posición fiscal _Recargo de Equivalencia_ no tenía marcada la detección automática.                    | Activar _Detectar automáticamente_ en _Facturación → Configuración → Posiciones fiscales → Recargo de Equivalencia_.          |
| 02/12/2026 | El campo `Cliente` no aparecía visible en la configuración general del nuevo proyecto.                     | En Odoo Community el campo cliente en proyectos requiere habilitar la opción de facturación del proyecto. | Marcar _Facturable_ en los ajustes del proyecto o vincular directamente el contacto _Hotel Ría de Arousa S.A._ en cada tarea. |

---

## 10. Declaración de uso de IA

- **Herramienta utilizada:** Gemini (Google).
- **Para qué se ha usado:** Asistencia para estructurar los ficheros CSV de importación y sus fórmulas de ID externos (`parguela_...`), resolución de dudas sobre la localización contable española en Odoo 19 Community (cuentas PGC, recargo de equivalencia e IRPF en facturas de proveedor), verificación de los campos requeridos en las exportaciones RGPD y redacción estructurada de esta memoria técnica.
- **Qué se cambió de su salida:** Se adaptaron todos los nombres de campos y menús a la traducción exacta de la interfaz instalada de Odoo 19 en español (por ejemplo, `Socio` en lugar de `Cliente/Proveedor` en el exportador contable), se verificaron manualmente los importes finales frente a la hoja `datos_ParguelaPlus.xlsx` y se ajustó la estructura del árbol del repositorio y las capturas reales generadas durante la práctica.
