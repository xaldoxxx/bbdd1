# 🗄️ Laboratorio de Bases de Datos Relacionales & SQL Multi-Lenguaje

Repositorio de prácticas, pruebas de concepto y ejercicios integradores basados en los fundamentos de **Bases de Datos Relacionales**[cite: 2, 23]. El objetivo es implementar operaciones **CRUD**, consultas avanzadas y gestión transaccional conectando distintos lenguajes de programación a un mismo motor relacional (MySQL / MariaDB / SQLite).

---

## 📚 Temario y Conceptos a Evaluar

El desarrollo de las pruebas sigue una progresión desde el diseño estructural hasta la explotación avanzada de datos:

* **1. Fundamentos y Entorno (SGBD):** Diferencia entre dato e información, arquitectura cliente-servidor y gestión local (XAMPP / MySQL Workbench)[cite: 2, 3].
* **2. Modelado Conceptual (DER):** Identificación de entidades, atributos, cardinalidad y relaciones en Diagramas Entidad-Relación[cite: 6, 7].
* **3. Modelo Relacional e Integridad:** Estructura tabular, definición de Claves Primarias (`PK`), Foráneas (`FK`), Candidatas y reglas de integridad referencial y de dominio[cite: 9].
* **4. Diseño y Normalización:** Aplicación de Formas Normales (**1FN, 2FN, 3FN**) para eliminar redundancias y criterios de desnormalización controlada[cite: 13, 14, 15].
* **5. Lenguaje SQL (DDL, DML y Consultas Avanzadas):**
  * **CRUD Completo:** `CREATE / INSERT`, `READ / SELECT`, `UPDATE`, `DELETE` con operadores lógicos y filtros compuestos[cite: 24, 25].
  * **Agregación y Agrupamiento:** `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`, `GROUP BY` y `HAVING`[cite: 24, 25].
  * **Consultas Multitabla y Reutilización:** `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, Subconsultas (`WHERE` / `FROM` / correlacionadas) y Vistas (`CREATE VIEW`)[cite: 26, 27].
* **6. Administración, Transacciones y Seguridad:** Gestión de usuarios/permisos, control de concurrencia, propiedades **ACID** (`COMMIT`, `ROLLBACK`) y prevención de inyección SQL (Consultas Parametrizadas)[cite: 5].

---

## 🛠️ Stack Multi-Lenguaje (Pruebas de Conexión y CRUD)

Cada carpeta implementa el mismo esquema normalizado (3FN) y ejecuta la misma batería de pruebas (CRUD + reportes avanzados) utilizando drivers nativos u ORMs:

| Lenguaje | Librería / Driver / ORM | Enfoque de la Prueba |
| :--- | :--- | :--- |
| **SQL Puro** | MySQL / MariaDB | Scripts base (`schema.sql`, `seed.sql`, `queries.sql`, `views.sql`)[cite: 23, 26]. |
| **Python** | `mysql-connector` / `SQLAlchemy` | Automatización de cargas masivas, manejo de transacciones y consultas parametrizadas. |
| **Java** | `JDBC` / `JPA (Hibernate)` | Mapeo objeto-relacional, repositorios y ejecución de `JOINs` complejos. |
| **TypeScript / JS** | `mysql2` / `Prisma` | API REST básica con endpoints CRUD y validación de integridad referencial. |

---

## 📂 Estructura del Repositorio

```text
├── sql/
│   ├── 01_schema.sql          # DDL: Tablas normalizadas (3FN), PK, FK y restricciones
│   ├── 02_seed.sql            # DML: Datos de prueba (INSERT múltiples)
│   ├── 03_crud_basico.sql     # Operaciones SELECT, UPDATE, DELETE con filtros
│   └── 04_avanzado.sql        # JOINs, Subconsultas, Agregaciones y Vistas (VIEW)
├── python/                    # Implementación con Python (SQLAlchemy / Connector)
├── java/                      # Implementación con Java (JDBC / JPA)
├── csharp/                    # Implementación con C# (ADO.NET / Entity Framework)
├── php/                       # Implementación con PHP (PDO / MySQLi)
├── js/                        # Implementación con JavaScript (Node.js + mysql2)
├── typescript/                # Implementación con TypeScript (mysql2 / Prisma)

├── docs/                      # Diagramas DER (Workbench) y esquemas de normalización
└── README.md