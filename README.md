
🏠 Despensa — Gestor de Inventario y Lista de Compras para Android

Aplicación nativa para Android diseñada para organizar una o varias despensas (casa, departamento, cabaña, oficina), controlar el stock mediante escaneo de códigos de barras y coordinar compras en familia en tiempo real o 100 % sin conexión.

✨ Características Principales


📦 Gestión Multi-Despensa

• Múltiples ubicaciones: Crea y administra distintas despensas independientes desde un selector rápido.

• Control visual de stock: Cuadrícula personalizable (2 o 3 columnas) o modo lista con fotos comprimidas automáticamente en formato WebP para ocupar mínimo espacio y cargar al instante.

• Alertas inteligentes: Indicadores visuales fijos para productos Agotados (rojo), Stock bajo (naranjo) y fechas de vencimiento próximas.

• Filtros rápidos: Búsqueda instantánea por nombre/marca/código, filtro de alertas activas y selector desplegable por categoría.

📷 Escáner de Códigos de Barras con Disparo Manual

• Lectura precisa sin duplicados: Visor en vivo con guía de encuadre y botón de disparo manual para sumar (+1) o restar (-1) unidades sin lecturas accidentales.

• Autocompletado inteligente por internet: Al escanear un código nuevo, consulta automáticamente nuestro catálogo curado a mano para rellenar imagen, nombre, marca y categoría (alimentos, higiene personal y limpieza).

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

1. Ve a la sección Releases de este repositorio y descarga el último archivo Despensa-v1.x.x.apk.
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

<img width="200" height="445" alt="1" src="https://github.com/user-attachments/assets/b9563a37-30b1-42c5-983f-bb945e8c7937" />
<img width="200" height="445" alt="1 2" src="https://github.com/user-attachments/assets/273efd65-9231-4f4a-8ac4-06cd37f26168" />
<img width="200" height="445" alt="1 5" src="https://github.com/user-attachments/assets/48301a21-4474-4598-8d23-405fed3514f4" />
<img width="200" height="445" alt="2" src="https://github.com/user-attachments/assets/39072249-f22b-4da6-9a03-5f5172e82573" />
<img width="200" height="445" alt="2 5" src="https://github.com/user-attachments/assets/261c598d-e452-4fc3-901c-d0617f498746" />
<img width="200" height="445" alt="3" src="https://github.com/user-attachments/assets/b132ccaa-b7fc-4c4b-a4c1-30a41b8b9e18" />
<img width="200" height="445" alt="4" src="https://github.com/user-attachments/assets/7dac4087-9a13-4db0-b073-c9b2149ab3a4" />









