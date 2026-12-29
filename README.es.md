# Currículum Digital Interactivo — Marco Antônio da Silva Cruz

> **Idioma / Language:** [Português](./README.md) · [English](./README.en.md) · **Español**

Este repositorio aloja el código fuente del currículum digital interactivo y portafolio profesional de **Marco Antônio da Silva Cruz**. El proyecto está diseñado para funcionar de forma **autocontenida y sin conexión** (directamente en el navegador, sin necesidad de servidores ni pasos de compilación), ofreciendo soporte **trilingüe (Portugués / Inglés / Español)** tanto en la **versión completa interactiva** como en la **versión resumida optimizada para impresión en 3 páginas A4**.

---

## 🎯 Objetivo del Proyecto

El objetivo principal de este currículum es traducir un **perfil técnico híbrido** — que conecta infraestructura corporativa, desarrollo de software, ciencia de datos, automatización (RPA) y gestión ágil de proyectos — en una presentación moderna, verificable y fácil de consultar por distintos públicos:

1. **Fuente Única de Verdad por Idioma (`data.js`, `data-en.js` y `data-es.js`):** Centralizar toda la información de trayectoria profesional, competencias, proyectos, formación y certificaciones en archivos estructurados, evitando discrepancias entre versiones y facilitando futuras actualizaciones.
2. **Experiencia Trilingüe Contextual (PT / EN / ES):** Cambio instantáneo entre **Portugués**, **Inglés** y **Español** directamente desde la barra superior (o en el menú móvil), actualizando todos los textos, filtros, etiquetas, metadatos, vista previa A4 y **exportación/impresión en PDF** en el idioma seleccionado — con persistencia en `localStorage` y soporte por parámetros de URL (`?lang=pt` / `?lang=en` / `?lang=es`).
3. **Doble Experiencia de Lectura:**
   - **Versión Completa (Predeterminada):** Ideal para la navegación detallada en pantalla, con filtros por categoría (Competencias, Proyectos y Certificaciones), secciones desplegables (acordeón), enlaces oficiales de verificación de credenciales y alternancia de tema claro/oscuro.
   - **Versión Resumida (3 páginas A4):** Diseñada específicamente para el envío rápido a reclutadores y la impresión/exportación en PDF, priorizando impacto, legibilidad y síntesis estratégica sin duplicar los datos.
4. **Transparencia y Credibilidad:** Reúne códigos de registro y enlaces oficiales de validación de certificados (FM2S, Google/Coursera, Escola DNC, Fortinet, Udemy/Geek University y UNOPAR), además de diferenciar claramente el nivel de dominio en cada competencia.

---

## 🛠️ Tecnologías Utilizadas

El proyecto está construido deliberadamente con **tecnologías web nativas (Vanilla Web Technologies)** (cero dependencias externas de frameworks o paquetes npm), garantizando máxima ligereza, longevidad y funcionamiento offline:

* **HTML5 Semántico:** Estructura accesible (`aria-label`, `aria-expanded`, `skip-link`, `<noscript>`) preparada para lectores de pantalla y navegación por teclado.
* **CSS3 Moderno:**
  * Variables CSS (Custom Properties) para soporte nativo de **tema claro y oscuro**.
  * Diseños responsivos con **CSS Grid** y **Flexbox**.
  * Reglas dedicadas de **`@media print`** y página nombrada (`@page cv-summary`) para garantizar una exportación limpia en formato **A4** tanto en la versión completa como en la resumida de 3 páginas.
* **JavaScript (ES6+):**
  * Carga mediante scripts clásicos ordenados (evitando errores de CORS al abrir `index.html` directamente mediante el protocolo `file://`).
  * Módulo ligero de internacionalización (`statics/i18n.js`) con eventos personalizados (`cv:langchange`) para re-renderizar dinámicamente sin recargar la página.
  * Persistencia de tema e idioma mediante `localStorage`, respetando la preferencia del sistema operativo (`prefers-color-scheme`) y los parámetros de URL.
  * Control del estado de navegación y resaltado de la sección activa mediante `IntersectionObserver`.
  * Utilidad para copiar contactos usando la `Clipboard API` con un respaldo compatible.
* **SVG Inline:** Iconos vectoriales ligeros y nítidos en cualquier resolución, integrados directamente sin depender de bibliotecas de iconos externas.

---

## 📂 Estructura de Archivos

```text
.
├── index.html                 # Estructura principal y carga ordenada de los módulos
├── README.md                  # Documentación en Portugués
├── README.en.md               # Documentación en Inglés
├── README.es.md               # Documentación en Español
├── fotos/
│   └── Marco-Profile.jpg      # Fotografía profesional mostrada en el encabezado
├── certificados/              # Archivo local de diplomas y certificados en PDF/XML
└── statics/
    ├── theme-init.js          # Inicialización inmediata del tema e idioma (evita destello visual)
    ├── data.js                # Datos en Portugués (RESUME_DATA / SUMMARY_CONFIG)
    ├── data-en.js             # Datos en Inglés (RESUME_DATA_EN / SUMMARY_CONFIG_EN)
    ├── data-es.js             # Datos en Español (RESUME_DATA_ES / SUMMARY_CONFIG_ES)
    ├── i18n.js                # Diccionario de interfaz PT/EN/ES y helpers de idioma (CV_I18N)
    ├── style.css              # Estilos principales, tema claro/oscuro e impresión completa
    ├── app.js                 # Lógica de renderizado, filtros, acordeones, idioma y copia
    ├── summary.css            # Estilos de la vista previa A4 y reglas @media print del resumen
    └── summary.js             # Renderizado y alternancia de la versión resumida (3 páginas)
```

---

## 🚀 Cómo Usar e Imprimir

### Visualizar en el navegador
1. Descarga o clona este repositorio.
2. Abre el archivo `index.html` directamente en cualquier navegador moderno (Google Chrome, Microsoft Edge o Firefox).
3. Usa el interruptor de 3 posiciones (**PT | EN | ES**) en la parte superior para cambiar de idioma al instante.
4. Parámetros de URL opcionales:
   - `?lang=pt`, `?lang=en` o `?lang=es` para abrir directamente en el idioma deseado.
   - `?versao=resumida` o `?view=summary` para abrir directamente en la versión resumida.
   - Se pueden combinar: `index.html?lang=es&view=summary`.

### Exportar a PDF (contextual por idioma y versión)
1. En la parte superior de la página, elige el idioma (**PT**, **EN** o **ES**) y la versión (**Completa/Full** o **Resumida/Summary (3 págs.)**).
2. Haz clic en **PDF / Imprimir** (**PDF / Print**) o presiona `Ctrl + P` / `Cmd + P`.
3. El nombre sugerido del archivo PDF se ajusta automáticamente a tu selección:
   - PT: `Marco_Antonio_da_Silva_Cruz_Curriculo_Completo.pdf` / `..._Resumido.pdf`
   - EN: `Marco_Antonio_da_Silva_Cruz_Resume_Full.pdf` / `..._Summary.pdf`
   - ES: `Marco_Antonio_da_Silva_Cruz_Curriculum_Completo.pdf` / `..._Resumido.pdf`
4. En la configuración de impresión:
   - **Destino:** Guardar como PDF
   - **Tamaño de papel:** A4
   - **Opciones:** marca **Gráficos de fondo** (*Background graphics*) y desmarca **Encabezados y pies de página**.

---

## ✏️ Cómo Actualizar la Información

* **`statics/data.js`**: datos en Portugués (`RESUME_DATA` y `SUMMARY_CONFIG`).
* **`statics/data-en.js`**: datos en Inglés (`RESUME_DATA_EN` y `SUMMARY_CONFIG_EN`).
* **`statics/data-es.js`**: datos en Español (`RESUME_DATA_ES` y `SUMMARY_CONFIG_ES`).
* **`statics/i18n.js`**: etiquetas fijas de la interfaz, títulos de secciones y textos de la versión resumida.

---

## 📄 Licencia y Contacto

* **Autor:** Marco Antônio da Silva Cruz
* **Correo electrónico:** [marco_cruz@hotmail.com.br](mailto:marco_cruz@hotmail.com.br)
* **LinkedIn:** [linkedin.com/in/cruz-marco-rj](https://www.linkedin.com/in/cruz-marco-rj)
* **GitHub:** [github.com/cruz-marco](https://github.com/cruz-marco)
