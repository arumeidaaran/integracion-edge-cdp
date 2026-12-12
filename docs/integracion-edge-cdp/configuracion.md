# Configuración

[Volver a la portada](../../README.md)

Edita [edge-cdp.json](../../edge-cdp.json) para adaptar la integración a tu proyecto. La plantilla deja `urlInicial` y `archivoPrincipal` vacíos para que configures los de tu aplicación. Usa JSON sin comentarios ni comas finales en este archivo y en [launch.json](../../.vscode/launch.json).

| Campo de `edge-cdp.json` | Función |
| --- | --- |
| `urlInicial` | Dirección `http://`, `https://` o `file://`, o ruta de un archivo HTML existente relativa a la raíz. El arranque abre ese destino cuando no encuentra una pestaña compatible. |
| `archivoPrincipal` | Ruta relativa del archivo que ejecutan `-Principal` y **Ctrl+Mayús+B**. |
| `entradasModulo` | Rutas relativas de los `.js` que el cargador debe tratar como módulos. Usa `[]` si no necesitas declarar ninguno. Los `.mjs` se reconocen automáticamente y el empaquetado sigue sus importaciones. |
| `nivelesConsola` | Lista de niveles que llegan a la Consola de depuración de VS Code. Consulta [cómo filtrar los registros](depuracion.md#filtrar-los-registros-en-vs-code). |
| `claveEjecucion` | Identificador que comparten los comandos de inicio y parada para localizar una ejecución controlada. Admite letras, números, puntos, guiones y guiones bajos. |

## Filtro de pestañas

Ajusta `urlFilter` en [.vscode/launch.json](../../.vscode/launch.json), dentro de la configuración **Depurar JavaScript en Edge (CDP)**. PowerShell y el depurador usan ese valor para encontrar las pestañas elegibles. Por ejemplo, si usas `https://example.com/` como URL inicial, el filtro `https://example.com/*` incluye la página principal y sus rutas.

La plantilla deja `urlFilter` vacío. Complétalo antes de iniciar Edge o la depuración.

Para configurar un destino nuevo, guarda juntos el cambio de `urlInicial` y el de `urlFilter` de modo que coincidan. Con varias pestañas elegibles, elige el destino al conectar el depurador y pasa su ID a PowerShell. Consulta [cómo elegir una pestaña](ejecucion.md#elegir-una-pestaña).
