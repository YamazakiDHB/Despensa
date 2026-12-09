
🏠 Mi Despensa — Gestor de Inventario y Lista de Compras para Android

Aplicación nativa para Android diseñada para organizar una o varias despensas (casa, departamento, cabaña, oficina), controlar el stock mediante escaneo de códigos de barras y coordinar compras en familia en tiempo real o 100 % sin conexión.

✨ Características Principales


📦 Gestión Multi-Despensa

• Múltiples ubicaciones: Crea y administra distintas despensas independientes desde un selector rápido.
• Control visual de stock: Cuadrícula personalizable (2 o 3 columnas) con fotos comprimidas automáticamente en formato WebP para ocupar mínimo espacio y cargar al instante.
• Alertas inteligentes: Indicadores visuales fijos para productos Agotados (rojo), Stock bajo (naranjo) y fechas de vencimiento próximas.
• Filtros rápidos: Búsqueda instantánea por nombre/marca/código, filtro de alertas activas y selector desplegable por categoría.

📷 Escáner de Códigos de Barras con Disparo Manual

• Lectura precisa sin duplicados: Visor en vivo con guía de encuadre y botón de disparo manual para sumar (+1) o restar (-1) unidades sin lecturas accidentales.
• Autocompletado inteligente por internet: Al escanear un código nuevo, consulta automáticamente bases de datos abiertas y gratuitas (Open Food Facts, Open Beauty Facts y Open Products Facts) para rellenar nombre, marca y categoría (alimentos, higiene personal y limpieza).
• Historial de precios: Permite guardar el último precio pagado y la tienda donde se compró como referencia para futuras compras.

🛒 Lista de Compras Integrada

• Aviso al agotarse o quedar última unidad: Al restar stock y llegar a 1 unidad o 0, sugiere añadir el producto directamente a la Lista de compras indicando a qué despensa corresponde (con opción de automatizarlo en Ajustes).
• Reposición con un toque: Marca los artículos comprados en la tienda y muévelos automáticamente de vuelta al inventario de su despensa.

👨‍👩‍👧‍👦 Sincronización Familiar y Respaldos (Opcional)

• Funciona 100 % Offline por defecto: Todos los datos se almacenan localmente en el teléfono mediante Room (SQLite) sin exigir cuentas ni contraseñas.
• Hogar Compartido en Tiempo Real (QR): Empareja múltiples teléfonos escaneando un Código QR (impulsado por Firebase Cloud Firestore con autenticación anónima) para compartir despensas y listas de compras al instante con tu familia.
• Exportar e Importar JSON: Comparte listas o crea respaldos completos en formato .json para enviarlos por WhatsApp o guardarlos donde quieras.

🎨 Personalización de Apariencia

• Combina Modo Oscuro, Modo Claro o Sistema con múltiples paletas de acento (Esmeralda, Azul, Rojo, Naranjo, Morado, Turquesa y Material You dinámico).

📲 Instalación (APK)

1. Ve a la sección Releases de este repositorio y descarga el último archivo Despensa v1.x.x.apk.
2. Abre el archivo descargado en tu teléfono Android.
3. Si es la primera vez que instalas una aplicación fuera de Google Play, concede el permiso "Permitir desde esta fuente" cuando Android lo solicite.
💡 Actualizar sin perder tus datos: Para instalar una nueva versión en el futuro, simplemente descarga el nuevo .apk e instálalo encima del anterior sin desinstalar la aplicación.

🛠️ Stack Tecnológico

• Lenguaje: Kotlin
• Interfaz de Usuario: Jetpack Compose + Material Design 3
• Arquitectura: MVVM + Kotlin Coroutines & StateFlow
• Base de Datos Local: Room (SQLite)
• Cámara y Escaneo: CameraX + Google ML Kit Barcode Scanning
• Imágenes: Coil + Compresión nativa WebP
• Sincronización Opcional: Firebase Auth (Anónimo) + Cloud Firestore + ZXing QR
• Serialización: Kotlinx Serialization (JSON)

📸 Capturas de Pantalla
<img width="610" height="1356" alt="image" src="https://github.com/user-attachments/assets/7c07b2c0-92c3-4826-82e1-8be43cc450fb" />
<img width="610" height="1356" alt="image" src="https://github.com/user-attachments/assets/bd51b47d-0eef-4465-a9b8-5f7d2accf9f5" />
<img width="610" height="1356" alt="image" src="https://github.com/user-attachments/assets/b6c0b542-6f41-442b-abb0-af19ad539884" />
<img width="610" height="1356" alt="image" src="https://github.com/user-attachments/assets/4009bba6-4364-4449-9193-6b92b91cf0c7" />



