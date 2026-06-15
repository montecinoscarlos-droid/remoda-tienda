RE-MODA SUSTENTABLE - TIENDA + PANEL ADMINISTRADOR

Archivos:
1. index.html: tienda pública con carrito.
2. admin.html: página separada solo para administradores.
3. Code.gs: código para Google Apps Script.
4. logo.png: logo de la tienda.

URL Apps Script ya configurada en index.html y admin.html:
https://script.google.com/macros/s/AKfycbx8vQ993oFXcuf4hgkoP0cWvagiMMJgLa_XFPhJrEjHIGaQkeDsyZ6uMT23zbcHvExP/exec

WhatsApp configurado:
56928117329

Funciones incluidas:
- Carrito de compras.
- Mensaje a WhatsApp con ID, nombre, marca, talla, precio, cantidad, subtotal y total.
- Google Sheets como base de datos.
- Subida de 2 fotos por prenda desde celular o computador.
- Fotos visibles en la tienda después de agregar la prenda.
- Cambio de precio.
- Agregar prendas.
- Editar prendas.
- Eliminar prendas completamente desde admin.html.
- Descontar stock.
- Descuento automático de stock al enviar pedido.
- Panel administrador separado de la tienda pública.

Pasos:
1. En Google Sheets abre Extensiones > Apps Script.
2. Pega el contenido completo de Code.gs.
3. Cambia ADMIN_PASSWORD si quieres otra clave.
4. Implementa como Aplicación web.
5. Acceso: cualquier usuario.
6. En GitHub sube index.html, admin.html y logo.png.
7. La tienda pública es index.html.
8. El administrador entra desde admin.html.

Clave inicial administrador:
1234


IMPORTANTE SI NO SE VEN PRENDAS:
1. Copia TODO el contenido de Code.gs en Apps Script.
2. Presiona Implementar > Gestionar implementaciones > Editar > Nueva versión > Implementar.
3. Verifica que admin.html y index.html tengan la misma API_URL.
4. En Google Sheets la pestaña debe llamarse Productos y debe tener encabezados: id, nombre, marca, talla, precio, stock, estado, foto1, foto2, whatsapp, actualizado.


ACTUALIZACIÓN CONTRASEÑA ADMINISTRADOR
-------------------------------------
La página admin.html ahora solicita contraseña antes de mostrar el panel.
La clave se cambia en Code.gs, línea:
const ADMIN_PASSWORD = '1234';

Importante:
1. Copia TODO el contenido de Code.gs en Apps Script.
2. Cambia la contraseña 1234 por tu clave real.
3. Implementar > Gestionar implementaciones > Editar > Nueva versión > Implementar.
4. Sube index.html, admin.html y logo.png a GitHub.

El panel administrador permite: agregar, editar, eliminar prendas, descontar stock y subir 2 fotos.
La tienda sigue enviando WhatsApp al número 56928117329 con ID, nombre, marca, talla, precio y total.


CORRECCIÓN DE ESTA VERSIÓN:
- El ID creado desde admin.html se guarda siempre en Google Sheets.
- Si el ID queda vacío, Apps Script genera uno automático tipo RM20260608030122.
- index.html y admin.html leen la misma hoja Productos usando action=listProducts.
- Code.gs reconoce encabezados escritos como ID, Código, Nombre, Producto, Foto1, Imagen1, etc.
- Agrega columnas faltantes automáticamente sin borrar tus datos.


CORRECCIÓN FOTOS VISIBLES:
- Code.gs ahora guarda las fotos como enlaces de miniatura de Google Drive: https://drive.google.com/thumbnail?id=ID&sz=w1200
- También corrige automáticamente fotos antiguas guardadas como /uc?export=view&id= o /file/d/ID/view.
- Después de reemplazar Code.gs en Apps Script debes implementar una NUEVA VERSIÓN.
