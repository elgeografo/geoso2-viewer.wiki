# Análisis Funcional del Software

## 1. Introducción
Este documento describe el análisis funcional del software en desarrollo, proporcionando una visión clara de los objetivos, funcionalidades y requisitos del sistema.

## 2. Objetivos
- Definir los requerimientos funcionales y no funcionales.
- Establecer los actores y sus interacciones con el sistema.
- Describir los flujos de trabajo y procesos clave.

## 3. Alcance
El software en desarrollo es un **geovisor online** para la visualización de datos geográficos. El componente principal del visualizador será un **mapa interactivo**.

En su primera versión, el geovisor se desarrollará con **ReactJS** y **DeckGL** para el frontend. Los datos se cargarán en formato **GeoJSON** desde archivos almacenados en un **servidor de contenidos estáticos**, el cual estará basado en **Flask (Python)**. Este servidor será el encargado de servir la página web (una SPA) y los archivos GeoJSON.

El sistema organizará los datos en un directorio en el servidor, donde cada subcarpeta representará un **proyecto**. Dentro de cada carpeta habrá:
- **Ficheros GeoJSON** que compondrán las capas vectoriales.
- **Un fichero de configuración/metadatos** que definirá qué capas mostrar y cómo visualizarlas (colores, estilos, atributos representados, etc.). También incluirá información como el título del proyecto, el área geográfica y el bounding box inicial.

El acceso a los proyectos se realizará mediante una estructura de URLs basada en la jerarquía de carpetas. Por ejemplo, si el dominio es `www.visor.geoso2.com` y existe una carpeta llamada `angola`, el acceso a ese proyecto será a través de `www.visor.geoso2.com/angola`. El software identificará automáticamente la carpeta, cargará los datos correspondientes y se configurará sin intervención manual.

Para el manejo de estilos (colores, grosores, etc.), se adoptará el estándar **Style Layer Definition**. Además, para definir características básicas de la página (título, color de fondo, etc.), se utilizará un archivo JSON de configuración.

## 4. Requerimientos Funcionales
1. **Visualización de datos geográficos**
   - Carga y renderizado de archivos GeoJSON.
   - Representación de capas vectoriales con estilos configurables mediante **Style Layer Definition**.
2. **Gestión de proyectos**
   - Organización de datos en subcarpetas por proyecto.
   - Lectura de archivos de configuración para definir estilos y metadatos.
3. **Interacción con el mapa**
   - Zoom, paneo y ajuste a la extensión definida en la configuración.
   - Posibilidad de activar o desactivar capas.

## 5. Requerimientos No Funcionales
- **Seguridad**: Evitar problemas de CORS sirviendo los datos desde el mismo origen de la web.
- **Escalabilidad**: Permitir la futura integración con bases de datos geoespaciales.
- **Disponibilidad**: Sistema accesible con una carga eficiente de archivos GeoJSON.
- **Usabilidad**: Interfaz intuitiva basada en estándares de visualización geográfica.
- **Validación de archivos**: La validación de los ficheros se realizará visualmente desde el frontend. Se procurará dotar a la interfaz de herramientas que permitan detectar errores de formato y sintaxis de manera automática.

## 6. Actores y Casos de Uso
- **Administrador**: Es el único usuario del sistema. Su única función es subir los archivos a las distintas subcarpetas del servidor mediante **FTP**. El software se encargará de autoconfigurarse en función de la estructura de directorios.

### Caso de Uso: Carga de un Proyecto
**Descripción:** El usuario accede a la URL de un proyecto y el sistema carga los archivos GeoJSON correspondientes.

**Flujo Principal:**
1. El usuario accede a la URL del visor (ejemplo: `www.visor.geoso2.com/angola`).
2. El sistema identifica la carpeta correspondiente y lee la configuración del proyecto.
3. Se cargan y renderizan las capas definidas.
4. El usuario interactúa con el mapa.

## 7. Futuras Mejoras y Optimización
En futuras versiones, se considerarán mejoras en:
- **Optimización del rendimiento**: Evaluación del uso de formatos alternativos a GeoJSON como **FlatGeobuf**, **Geoparquet** o **Geo-Arrow** para mejorar la eficiencia de carga.
- **Análisis espacial en el cliente**: Implementación de herramientas avanzadas como overlays, cálculos de buffers, análisis de intersecciones, etc.
- **Seguridad avanzada**: Implementación de autenticación si se requiere en el futuro.
- **Indexación de proyectos**: Aunque inicialmente no se generarán índices, se podría considerar una futura implementación de un catálogo de proyectos.
- **Visualización de gráficos**: Integración de **D3.js** para la publicación de gráficos interactivos basados en los datos geoespaciales.

## 8. Conclusión
Este análisis funcional proporciona la base para el desarrollo del software, asegurando que los requisitos estén claramente definidos y alineados con los objetivos del proyecto.
