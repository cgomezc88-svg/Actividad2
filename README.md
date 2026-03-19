# Actividad2
Práctica integral en equipo diseñada para dominar el uso avanzado de bases de datos NoSQL, enfocándose específicamente en las plataformas MongoDB y Neo4j. Los estudiantes deben configurar entornos de trabajo, realizar monitoreo de rendimiento en tiempo real y ejecutar procesos complejos de importación, exportación y restauración de datos.

Tener este archivo (que en el mundo del software llamamos `README.md`) dentro de su repositorio de GitHub es como dejarles un mapa a tus compañeros para que nadie se pierda.

Aquí tienes una propuesta de **Manual de Convivencia y Guía de Inicio** que puedes copiar y pegar. Está diseñado específicamente para tu equipo de cuatro personas y las herramientas que ya definimos:

---

## 📘 Guía de Inicio: Proyecto Actividad 2

Este repositorio contiene el entorno de trabajo para nuestra actividad de bases de datos. **Regla de oro:** No trabajamos directamente en `main`.

### 🛠️ 1. Requisitos Previos
Antes de empezar, asegúrate de tener instalado:
* **Docker Desktop** (Debe estar corriendo).
* **VS Code** con las extensiones: Python, Jupyter, Docker y MongoDB.

### 🚀 2. Levantar el Entorno
Para que todos tengamos las mismas bases de datos, corre este comando en la terminal de VS Code:
```powershell
docker-compose up -d
```
*Esto activará los contenedores de MongoDB y Neo4j automáticamente.*

### 🌳 3. Flujo de Trabajo (Para evitar choques)
Para que no borremos el trabajo de otros al editar el mismo archivo:

1.  **Sincronizar:** `git pull origin main` (Haz esto cada mañana).
2.  **Tu propia rama:** Crea una rama con tu nombre y la tarea, por ejemplo:
    * `git checkout -b dev-cesar-importacion`
    * `git checkout -b dev-juan-consultas-neo4j`
3.  **Trabajar y Guardar:** Haz tus cambios en VS Code y guárdalos localmente.
4.  **Subir a la nube:** ```powershell
    git add .
    git commit -m "Explica brevemente qué hiciste (ej: Agregué script de Madrid)"
    git push origin tu-nombre-de-rama
    ```

### 📂 4. Estructura de Archivos
* `/data`: Aquí guardamos los JSON y CSV (Madrid, Inspections, etc.).
* `/scripts`: Aquí van los archivos `.py` o `.ipynb`.
* `/queries`: Aquí guardamos los comandos de Mongo y Cypher (Neo4j) en archivos `.txt`.

---

### 💡 Tip para el informe final:
Cada que terminen una tarea en su rama, avisen por el grupo de Teams/Chat para que alguien más revise el resultado antes de unirlo a la rama principal (`Merge`).