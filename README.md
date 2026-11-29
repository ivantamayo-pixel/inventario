# CONTROL INVENTARIO — Despliegue en Render

Sitio estático listo para desplegar en **Render** (`https://render.com`).

## Estructura del paquete

- `index.html`: Aplicación web de programación de inventarios diarios, conteo cíclico, conteo de sobrantes, cruce sistema vs conteo, consulta de stock e historial de conteos anteriores.
- `render.yaml`: Configuración declarativa para Render Static Site.

## Pasos para publicar en Render

1. Sube estos archivos a un repositorio de GitHub o GitLab (con `index.html` en la raíz).
2. Entra a **https://dashboard.render.com**, haz clic en **New +** y elige **Static Site**.
3. Conecta tu repositorio y confirma:
   - **Build Command:** `echo "Static site ready"`
   - **Publish Directory:** `.`
4. Haz clic en **Create Static Site** y espera a que finalice el despliegue.

## Notas operativas

- Los datos cargados (CSV/Excel de stock, tareas, conteos, bitácora e historial) se guardan en `IndexedDB` dentro del navegador de cada equipo.
- Revisa las credenciales de acceso del login en `index.html` antes de exponer el sitio públicamente.
