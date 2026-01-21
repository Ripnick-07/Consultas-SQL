# 📊 Análisis de Ventas – SQL

## 🧠 Descripción del proyecto
Este proyecto tiene como objetivo demostrar el uso de SQL para el análisis de datos de ventas, simulando un escenario real de negocio.  
Se construyó una base de datos relacional que permite analizar ventas, presupuestos y desempeño comercial a través de consultas SQL orientadas a KPIs.

El proyecto replica tareas habituales de un analista de datos: diseño de tablas, carga de información, uso de claves foráneas y generación de consultas analíticas.

---

## 🛠️ Tecnologías utilizadas
- MySQL
- MySQL Workbench
- SQL (DDL y DML)

---

## 🗂️ Estructura del proyecto

SQL_Analisis/
│
├── 01_creacion_tablas.sql
├── 02_insercion_datos.sql
├── 03_consultas.sql
└── screenshots/

---

## 🧱 Modelo de datos
La base de datos está compuesta por tres tablas principales:

- **clientes**: información del cliente, segmento y región  
- **productos**: catálogo de productos y categorías  
- **ventas**: registro de ventas, presupuestos y vendedores  

Se utilizaron **claves foráneas** para asegurar la integridad referencial entre las tablas.  
El motor utilizado es **InnoDB**.

---

## 📥 Creación de base de datos y carga de datos
El proyecto incluye scripts separados para:

- Creación de la base de datos y tablas (`01_creacion_tablas.sql`)
- Inserción de datos ficticios (`02_insercion_datos.sql`)

Esto permite recrear la base desde cero de forma ordenada y reproducible.

---

## 📈 Consultas realizadas
Las consultas SQL están orientadas al análisis de negocio y cubren:

- Ventas totales vs presupuesto total
- Cumplimiento porcentual de ventas
- Ventas y presupuesto por cliente
- Ranking de vendedores
- Análisis de ventas mensuales
- Variación entre ventas reales y presupuestadas

Las consultas se encuentran documentadas en el archivo `03_consultas.sql`.

---

## 📸 Evidencia
En la carpeta `screenshots/` se incluyen capturas de:
- Creación de la base de datos
- Inserción de datos
- Resultados de consultas SQL

Estas evidencias demuestran la ejecución real del proyecto en MySQL Workbench.

---

## 🎯 Objetivo del proyecto
Este proyecto forma parte de un portafolio personal orientado a roles de **Analista de Datos**, con foco en:
- Análisis de datos
- SQL aplicado a negocio
- Buenas prácticas de modelado y consultas

---
