# Actualización 5.5.0: aseguradoras por correo

Se agrega una tarjeta independiente «Sancor y otras aseguradoras por correo».
Los archivos de Rivadavia, San Cristóbal y pagos permanecen idénticos a 5.4.22.

## Primera puesta en marcha

1. Actualizar desde la pantalla principal y abrir «Enviar facturas por correo».
2. Sancor toma los PDF de `T:\SHAR-REN\JUAN AMARANTE\factura\sancor`.
3. En Configurar aseguradora, revisar carpeta, reglas, copia, mensaje y firma.
   Se puede agregar un logo PNG/JPG de hasta 100 KB. Las reglas se escriben
   como `RUBILAR = correo@dominio.com`, una por línea.
4. En Configuración Microsoft, completar identificadores de aplicación y
   directorio y el remitente. El botón incluye instrucciones de registro.
5. Conectar cuenta. Buscar facturas. Abrir «Revisar» en cada fila y guardar
   cualquier corrección. Seleccionar las facturas y «Revisar seleccionadas».
6. La confirmación muestra remitente, destinatarios, CC, asunto, mensaje,
   firma y enlace al PDF. Marcar la revisión y presionar Enviar.

## Registro Microsoft requerido

La autorización hecha en Graph Explorer no pertenece a esta aplicación.
Crear en Microsoft Entra un registro de aplicación para cuentas de la organización.
Agregar plataforma móvil/escritorio con redirección `http://localhost`.
Agregar permisos **delegados** `User.Read` y `Mail.Send`. El inicio solicita
también `offline_access`. No crear secreto de cliente ni permisos de aplicación.
Si las políticas de la empresa exigen aprobación, Sistemas debe autorizarla.

La aplicación utiliza código de autorización con PKCE y verificación de estado.
La sesión se cifra con DPAPI del usuario de Windows; no se guarda en la unidad T:.
El remitente conectado debe coincidir con el configurado.

Referencia: https://learn.microsoft.com/en-us/entra/identity-platform/scenario-desktop-app-registration

## Lectura y perfiles

- Factura común A: encabezado FACTURA DE VENTA o código 001.
- FCE MiPyME A: encabezado MiPyME o código 201. Ambos pueden usar boca 80.
- La casilla se busca junto a «a la siguiente casilla» en todas las páginas,
  no tomando el primer correo del PDF (puede ser del taller).
- Sancor incluye reemplazo RUBILAR y casilla predeterminada para ausente/ilegible.
- Las copias configuradas son obligatorias en cada envío. Sancor requiere CC.
- Se pueden agregar y duplicar perfiles, configurar correo fijo o extraído,
  frase de búsqueda, reglas, carpeta, asuntos, mensaje, firma y logo.
- Los PDF escaneados sin texto usan Tesseract si está instalado. Si no se logra
  leer, se avisa y los datos se completan manualmente. Siempre es posible abrir el PDF.
- Los PDF de más de 2,8 MB se bloquean con aviso para reducir su tamaño. No se
  comprimen ni modifican originales automáticamente. Este límite mantiene el
  envío directo con permiso Mail.Send sin solicitar acceso de escritura al buzón.

## Archivos de trabajo

En la carpeta de la aseguradora:

- `configuracion_correos.json`: reglas y plantillas al guardar configuración.
- `correcciones_correos.json`: correcciones manuales por huella del archivo.
- `registro_correos.sqlite3`: registro transaccional de intentos y resultados.

El historial se consulta en pantalla y se puede exportar a CSV compatible con Excel.
Se bloquean repeticiones por tipo + boca + número y por contenido del archivo.
Una factura común y una MiPyME con el mismo número son comprobantes diferentes.
El índice de bloqueo también protege dos instancias que utilicen la misma carpeta.
Los archivos deben estar en una carpeta de red que soporte bloqueo de archivos.

Microsoft 202 significa solicitud aceptada, no entrega confirmada. Si hay un corte
con resultado incierto, el módulo detiene el lote y no reintenta. Verificar en
Elementos enviados y resolver manualmente el registro en Historial. Solo después
de confirmar NO enviado se habilita un nuevo intento. No hay envíos al abrir la app.

## Validación

Pruebas automatizadas sin correos reales: extracción del PDF de ejemplo privado,
FCE en boca 80, casillas, reglas, CC, duplicados, concurrencia, revisión invalidada,
archivo cambiado, estados inciertos, OAuth y protección de las rutas locales.
El PDF privado no está incluido en el repositorio ni en el paquete de distribución.

La conexión propia de producción y la persistencia DPAPI se deben comprobar en
Windows después de registrar la aplicación; no se declaran verificadas por la
prueba previa con Graph Explorer. Los portales existentes no se ejecutaron contra
cuentas reales: su código se conserva byte por byte.
