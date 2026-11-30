<p align="center"><img src="assets/logo.png" width="80" alt="Logo de MiClave"></p>

<h1 align="center">MiClave Desktop</h1>

Guardá tus contraseñas, enlaces, notas y archivos adjuntos en una bóveda cifrada en tu equipo. Podés abrirla con tu clave maestra y consultar tus registros aunque estés sin conexión.

**[Descargar para Windows x64](https://github.com/jpinero-dev/MiClave-descargas/releases/latest/download/MiClave-Flutter-Windows-x64.exe) · [Descargar para Ubuntu amd64](https://github.com/jpinero-dev/MiClave-descargas/releases/latest/download/MiClave-Flutter-Ubuntu-amd64.run)**

![MiClave en Windows con una credencial de ejemplo marcada como favorita](docs/boveda-ejemplo.png)

## Qué podés hacer con MiClave

| Si querés… | En MiClave podés… |
| --- | --- |
| Encontrar una cuenta | Buscar por nombre, usuario, URL, categoría, comentarios o nombre del adjunto. Marcá tus cuentas frecuentes con una estrella y activá **Solo favoritos**. |
| Guardar sitios y notas | Escribir una descripción, marcar favoritos y abrir cada URL en tu navegador predeterminado. Podés alternar entre lista y tarjetas. |
| Cambiar una contraseña | Generar una contraseña o frase aleatoria, guardar el cambio y recuperar la anterior desde el historial. En Ajustes podés revisar qué cuentas comparten una clave. |
| Guardar documentos | Adjuntar archivos a un registro y ver imágenes y PDF dentro de MiClave. Al elegir un archivo se muestra el espacio disponible. El límite es de **6 MiB por archivo y 10 MiB por bóveda**. |
| Copiar o recuperar datos | Elegir qué campos copiar al portapapeles y restaurar registros con sus adjuntos desde la papelera cifrada. Al copiar una contraseña, MiClave intenta limpiarla a los 30 segundos si el portapapeles conserva ese valor. |

## Primer inicio

1. **En Windows**, abrí el archivo `.exe`. El asistente te deja elegir la carpeta y crear accesos en el escritorio y el menú Inicio. **En Ubuntu**, dale permiso de ejecución al archivo `.run` y abrilo en una sesión gráfica. El asistente requiere Python 3, GTK 3 y PyGObject.
2. Abrí **MiClave Desktop** en Windows o **MiClave Flutter** en el menú Aplicaciones de Ubuntu. Para crear una bóveda, ingresá y repetí tu clave maestra. Se admiten claves de al menos seis caracteres. Si ya tenés una bóveda, usá su clave habitual.
3. Entrá en **Contraseñas** o **Enlaces y notas** y pulsá **+** para crear el primer registro. En **Ajustes** podés elegir tras cuántos minutos de inactividad se bloquea la bóveda.

## Copias, recuperación y cambio de equipo

En **Ajustes → Programar copias**, elegí la carpeta, el intervalo y la cantidad de copias que querés conservar. MiClave hace las copias mientras la aplicación está abierta. En **Ver y verificar copias**, ingresá la clave del respaldo para comprobar cuántos registros y adjuntos se pueden recuperar.

Para llevar datos a otro equipo, elegí **Exportar respaldo**. En el equipo de destino, abrí **Importar respaldo**, ingresá la clave con la que se creó y seleccioná los registros y adjuntos que querés incorporar. Podés cambiar la clave maestra desde **Ajustes → Cambiar clave maestra**. Los respaldos anteriores siguen requiriendo la clave que tenían al crearse.

## Actualizaciones

MiClave consulta el canal de actualizaciones al abrirse y cada seis horas mientras está en ejecución. También podés usar **Ajustes → Buscar actualizaciones**. Si hay una versión obligatoria, al detectarla verás **Actualizar y reiniciar**. La aplicación verifica la firma del manifiesto y la integridad del instalador antes de ejecutarlo. La bóveda permanece en tu perfil de usuario.

[Notas de la última versión](https://github.com/jpinero-dev/MiClave-descargas/releases/latest) · [Sumas SHA-256 de los instaladores](https://github.com/jpinero-dev/MiClave-descargas/releases/latest/download/SHA256SUMS.txt)
