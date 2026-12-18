---
title: Política de privacidad - Despensa
---

# Política de privacidad — Despensa

Última actualización: 15 de diciembre de 2026

## 1. Responsable y contacto
Despensa es desarrollada de forma independiente. Para consultas o solicitudes sobre datos, escribe a: despensa.support@gmail.com

## 2. Datos que maneja la app
- **En tu teléfono (local):** despensas, productos, stock, fechas de vencimiento, precios de referencia, lista de compras, fotos locales y preferencias.
- **Sincronización familiar (opcional):** si creas o te unes a un hogar (`FAM-...`), esos datos (incluidas miniaturas de productos) se guardan en Google Cloud Firestore para sincronizarse entre los teléfonos del grupo.
- **Respaldo en Google Drive (opcional):** si lo activas, la app guarda y lee respaldos solo en su carpeta privada (`appDataFolder`), sin acceder al resto de tus archivos.
- **Publicidad (Google AdMob):** el SDK de Google Mobile Ads puede recopilar y compartir dirección IP (ubicación aproximada), interacciones con la app/anuncios, diagnósticos e identificadores del dispositivo (como el ID de publicidad de Android) para mostrar anuncios, medirlos y prevenir fraude.
- **Búsqueda por código de barras (opcional):** si escaneas un producto que aún no está en tu catálogo local (o buscas su imagen en línea), la app consulta su código en el catálogo público de Despensa (alojado en GitHub Pages) para sugerir nombre, marca, categoría o imagen. Ese servicio recibe los datos técnicos habituales de una petición web (como tu dirección IP). No se envían tus despensas ni fotos privadas.

## 3. Permisos del dispositivo
- **Cámara:** escanear códigos de barras/QR y tomar fotos de productos. No se usa en segundo plano.
- **Notificaciones (opcional):** avisos locales diarios por productos próximos a vencer.

## 4. Cifrado en tránsito
Las comunicaciones con Firebase, Google Drive, AdMob y el catálogo público de productos de Despensa viajan cifradas (HTTPS/TLS).

## 5. Conservación y eliminación
- Puedes borrar datos locales desinstalando la app o limpiando su almacenamiento.
- Puedes dejar o eliminar un hogar compartido desde Ajustes.
- Para eliminar los datos de un hogar en Firestore puedes hacerlo desde la pestaña "Ajustes" de la aplicación y presionando "Eliminar hogar de la nube" o escribiendo a despensa.support@gmail.com indicando el código del hogar (`FAM-...`) y su contraseña.



