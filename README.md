# Integración de JavaScript con Edge y VS Code mediante CDP

Ejecuta JavaScript local en una pestaña de Microsoft Edge desde PowerShell. Puedes cargar scripts clásicos y módulos, depurar los archivos originales con VS Code y detener una ejecución desde otra terminal. El puente usa Chrome DevTools Protocol (CDP) y se conecta al depurador integrado de JavaScript de VS Code.

## Índice

- [Requisitos](#requisitos)
- [Configurar la plantilla](#configurar-la-plantilla)
- [Ejecutar y depurar](#ejecutar-y-depurar)
- [Estructura](#estructura)
- [Guías detalladas](#guías-detalladas)

## Requisitos

- Windows con Windows PowerShell y Microsoft Edge.
- Visual Studio Code para usar **F5** y **Ctrl+Mayús+B**.
- esbuild para empaquetar módulos. Los scripts clásicos se ejecutan directamente. La instalación de esbuild requiere conexión a Internet y funciona sin Node.js ni npm.
- Puerto local `9222` para Edge y puerto local `9223` para el puente de depuración.

## Configurar la plantilla

1. Abre PowerShell en la raíz del repositorio y añade el JavaScript de tu proyecto en la ruta que prefieras.
2. En [edge-cdp.json](edge-cdp.json), define `urlInicial` con la dirección web o la ruta relativa del HTML que quieres abrir. Define `archivoPrincipal` con la ruta del JavaScript que usarán `-Principal` y **Ctrl+Mayús+B**.
3. En el mismo archivo, define `filtroPestana` con un patrón que coincida con la URL inicial y las pestañas donde quieras ejecutar código. PowerShell y el puente de depuración aplican ese filtro.
4. Si vas a ejecutar módulos, instala esbuild con el comando siguiente o sigue la [instalación manual](docs/integracion-edge-cdp/esbuild.md#instalación-manual).

   ```powershell
   & .\scripts\Instalar-Esbuild.ps1
   ```

Los campos `urlInicial`, `archivoPrincipal` y `filtroPestana` están vacíos en la plantilla. Consulta la [referencia de configuración](docs/integracion-edge-cdp/configuracion.md) para ajustar las entradas de módulos, la clave de ejecución y los niveles de registro.

## Ejecutar y depurar

Para ejecutar el archivo configurado, abre PowerShell en la raíz y usa `-Principal`. Si quieres ejecutar otro archivo, usa `-Archivo` con su ruta. Edge abre el destino inicial en el perfil de depuración cuando no encuentra una pestaña compatible.

```powershell
& .\scripts\ejecutar-javascript.ps1 -Principal
```

Para depurar, abre la raíz con `code .` o abre [proyecto.code-workspace](proyecto.code-workspace). Pon un breakpoint en una línea ejecutable del JavaScript original, pulsa **F5** y luego **Ctrl+Mayús+B**. Si hay varias pestañas compatibles, elige una en F5 y ejecuta desde PowerShell con el mismo ID mediante `-IdPestana`. Consulta [cómo elegir una pestaña](docs/integracion-edge-cdp/ejecucion.md#elegir-una-pestaña).

Para detener un módulo activo, ejecuta el comando de parada desde otra terminal de PowerShell en la raíz. Añade el mismo `-IdPestana` si lo usaste al iniciar.

```powershell
& .\scripts\detener-javascript.ps1
```

Antes de conectar el depurador a otra pestaña, detén la ejecución si sigue activa, espera a que termine el proceso que la inició y desconecta la sesión anterior con **Mayús+F5**. La [guía de verificación](docs/integracion-edge-cdp/verificacion.md) detalla los seis casos y el cierre del puente.

## Estructura

| Ruta | Contenido |
| --- | --- |
| [`scripts/`](scripts/) | Inicio de Edge, ejecución, parada, comunicación CDP e instalación de esbuild. |
| [`edge-cdp.json`](edge-cdp.json) | URL inicial, filtro de pestañas, punto de entrada y opciones de la integración. |
| [`.vscode/`](.vscode/) | Configuración de conexión del depurador y tareas de VS Code. |
| [`proyecto.code-workspace`](proyecto.code-workspace) | Archivo opcional para abrir el repositorio como espacio de trabajo. |
| [`esbuild-version.txt`](esbuild-version.txt) | Versión de esbuild que se instala en `.tools/`. |
| [`docs/integracion-edge-cdp/`](docs/integracion-edge-cdp/) | Guías detalladas de la integración. |

## Guías detalladas

- [Requisitos](docs/integracion-edge-cdp/requisitos.md) e [instalación de esbuild](docs/integracion-edge-cdp/esbuild.md).
- [Abrir en VS Code](docs/integracion-edge-cdp/abrir-en-vs-code.md) y [configurar el proyecto](docs/integracion-edge-cdp/configuracion.md).
- [Ejecutar desde PowerShell](docs/integracion-edge-cdp/ejecucion.md) y [elegir la pestaña](docs/integracion-edge-cdp/ejecucion.md#elegir-una-pestaña).
- [Depurar desde VS Code](docs/integracion-edge-cdp/depuracion.md) y [filtrar los registros](docs/integracion-edge-cdp/depuracion.md#filtrar-los-registros-en-vs-code).
- [Detener una ejecución](docs/integracion-edge-cdp/parada.md).
- [Componentes de la integración](docs/integracion-edge-cdp/componentes.md) y [verificación](docs/integracion-edge-cdp/verificacion.md).
