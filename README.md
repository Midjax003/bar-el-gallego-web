# Bar El Gallego · portada y carta estática

Micrositio en español para comunicar qué tipo de comida sirve el Bar El Gallego de La Laguna y cómo visitarlo. Mantiene una portada ligera y una carta independiente que se puede abrir desde un QR o desde navegación normal. No hay backend, compilador, cuenta, estadísticas ni formulario de pedidos.

## Estado del proyecto · 8 de diciembre de 2026

**Dos páginas implementadas y versionadas en GitHub.** El repositorio declara configuración de hosting estático para Vercel. No se confirmó un dominio definitivo en el equipo revisado ni un acuerdo comercial con el local; tampoco se certifican desde el código horarios, valoraciones o precios actuales. La existencia de URLs de Maps no prueba que apunten a una ficha empresarial exacta.

| Página | Qué contiene | Limitaciones |
|---|---|---|
| `/` o `/index.html` | Presentación, acceso a cocina y carta, reseñas, datos de visita, ubicación y acciones de Maps. Scripts para navegación e indicador de horario local. | Contenido fijo; los horarios especiales y reseñas no se sincronizan desde Google. |
| `/carta.html` | Carta de texto organizada en desayunos, platos caseros y bocadillos. Enlaces de vuelta y de ubicación. | No calcula precio exacto del plato del día, no acepta pedidos y no tiene buscador ni editor. |
| Enlaces externos | Cómo llegar y búsquedas en Maps, más tipografías de Google Fonts. | Son servicios externos; la web no controla el resultado que abren ni los datos que recogen. |

## Anatomía y mantenimiento

- `index.html`: HTML semántico, CSS en el propio documento y JavaScript nativo. Contiene la navegación principal y secciones con identificadores `carta`, `resenas`, `visitanos`. Hay un enlace relativo a `carta.html`.
- `carta.html`: documento independiente, accesible mediante URL normal. Conserva el nombre del negocio, la descripción, los bloques de carta y los enlaces a `index.html`. Comparte tipografías Fraunces y DM Sans con la portada, pero el CSS está duplicado entre documentos.
- El favicon SVG se incrusta como URI de datos; no hay una carpeta de imágenes ni build de JavaScript. No se debe documentar como si hubiera React, una base, un editor CMS o imágenes profesionales propias.
- `vercel.json`: configuración de sitio estático, sin cambio de infraestructura necesario para leer ambos HTML. Antes de imprimir un QR, usar el dominio público estable y comprobar la ruta directa `/carta.html`. Si se renombra, mantener redirección para los QR ya repartidos.
- Horario: el script usa `Intl.DateTimeFormat` con `Atlantic/Canary` para leer día y hora local. Si se actualizan las horas, contrastar el texto visible y las reglas del script. No confundir la predicción del código con confirmación de un festivo o un cierre excepcional.

## Previsualizar desde un clon

No hay `package.json`, dependencias ni variables de entorno. Para reproducir las rutas como en hosting, usar HTTP local en vez de abrir solo el archivo:

```bash
git clone https://github.com/Midjax003/bar-el-gallego-web.git
cd bar-el-gallego-web
python3 -m http.server 8000
```

Abrir `http://localhost:8000/` y `http://localhost:8000/carta.html`. Un hosting de archivos estáticos puede servir los mismos documentos directamente; en Vercel, preset Other, sin comando de build. Para editar, revisar cada HTML y dejar ambos navegables sin JavaScript y con fuentes de sistema si Google Fonts no está disponible.

## Comprobaciones recomendadas

1. Abrir la carta directamente, recargar y volver al inicio; navegador con JavaScript desactivado; 320 px y zoom 200 %. Evitar que haya una ruta válida solo por el menú dinámico.
2. Verificar menú móvil, enlaces a cocina/reseñas/visita y controles con teclado. Marcar estilos de foco visibles y conservar preferencia de movimiento reducido.
3. Probar hora canaria antes/depués del cierre sin manipular un sitio de producción; horarios de domingos, festivos y textos de fallback. Confirmar el pin y dirección con el negocio, sin inventar número de edificio ni teléfono.
4. Contrastar platos, precios y menciones de reseñas. Si algo no se conoce, indicar «consulta en barra» en vez de rellenar con ejemplos que parezcan datos reales.
5. Revisar tamaño y permisos de cualquier material que se añada. Si se comparten fotos, dejar claro cuáles fueron autorizadas y no atribuir imágenes de stock al local.

## Notas de mejora

- **P0:** validar datos del negocio y dominio estable; probar ambos documentos por HTTPS en Android/iOS. Confirmar si el enlace de reseñas lleva a la ficha correcta o solo a resultados de búsqueda.
- **P1:** centralizar horario y metadatos de contacto para eliminar duplicación entre portada/script; extraer tokens/estilos compartidos si crecen las páginas. Añadir comprobaciones de enlaces y un caso de actualización de horario.
- **P1:** mejorar SEO local con datos comprobados y tarjeta de compartir con URL final, y mantener el contenido principal legible sin fuentes externas.
- **P2:** preparar QR de prueba y recoger opinión de visitantes. Si el local necesita cambios frecuentes de carta, definir primero quién publica y cómo se verifican; este sitio no tiene editor.
