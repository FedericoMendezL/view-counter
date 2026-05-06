GitHub Profile Views Tracker & Visualizer

![GitHub Actions](https://img.shields.io/badge/Powered%20by-GitHub%20Actions-2088FF?logo=github-actions&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg)

Una solución automatizada para el seguimiento de tráfico de repositorios, diseñada para superar la limitación de 14 días de las estadísticas nativas de GitHub.

## Descripción del Proyecto
Este es un sistema sencillo para saber cuánta gente pasa por tus repositorios. Lo bueno que tiene es que usa GitHub Actions, así que el proceso de captar los datos y guardarlos es automático. Los datos se guardan directamente en la carpeta ./cache de tu propio repo..

## Objetivo del Proyecto
La idea es que puedas tener un historial real de tus visitas. GitHub normalmente te muestra estadísticas de los últimos 14 días y después se borran, pero con esta herramienta podés guardar ese progreso para siempre. Además, te genera unos badges (escuditos) para poner en tu perfil y mostrar tus números.
*   **Historial Eterno:** Evita la pérdida de datos que ocurre tras las dos semanas de registro estándar de GitHub.
*   **Automatización Total:** Sin servidores externos; el flujo de trabajo se encarga de todo.
*   **Visualización Dinámica:** Genera *badges* (escudos) personalizados para mostrar tus estadísticas directamente en tu perfil o archivos README.

## Instrucciones de Uso

### 1. Preparación del Entorno
Antes de poner en marcha el contador, sigue estos pasos iniciales:
1.  **Fork:** Realiza un [Fork](https://github.com/tu-usuario/view-counter/fork) de este repositorio a tu cuenta.
2.  **Permisos:** Ve a `Settings > Actions > General` en tu repositorio y asegúrate de habilitar **"Read and write permissions"** en la sección *Workflow permissions*. Esto permitirá que el bot guarde los datos en la carpeta cache.



### 2. Configuración
Personaliza los repositorios que deseas rastrear editando el archivo `config.json` en la raíz:

```json
{
  "repos": ["tu-usuario/nombre-del-repo", "tu-usuario/otro-repo"],
  "branch": "main"
}
```

### 3. Despliegue y Ejecución

El sistema está configurado para ejecutarse cada hora automáticamente. Si deseas ver los resultados de inmediato:

1. Ve a la pestaña Actions de tu repo.
2. Selecciona el workflow de actualización.
3. Haz clic en Run workflow.

