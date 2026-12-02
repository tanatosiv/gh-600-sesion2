# Lab 2 — GitHub MCP Server

**Meta:** observar llamadas reales a herramientas remotas y comprobar el límite read-only.

## 1. Conectar

1. Crea la carpeta `.vscode` y dentro, el archivo `mcp.json`

2. Copia y pega el siguiente contenido. Guarda el archivo:

```text
{
  "servers": {
    "github-lab": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "X-MCP-Toolsets": "repos,issues,pull_requests",
        "X-MCP-Readonly": "true"
      }
    }
  }
}
```

Has agregado un servidor HTTP remoto oficial (GitHub MCP Server). 

3. Abre la Paleta de Comandos (presiona `Ctrl + Shift + P`) 

4. Escribe `MCP: List Servers` y selecciona la opción. 

5. Selecciona `github-lab` y da clic en `Start Server` para iniciar el servidor (o usa el botón `Start` en el editor JSON del archivo creado). 

6. Confirma la confianza en el servidor

7. Si lo solicita, autentícate en GitHub mediante el flujo que aparece. 

8. Revisa el repositorio y cuenta autorizados. En caso de 401, vuelve a autenticar. 403 puede indicar políticas o falta de permisos. 

9. Consulta la salida MCP en Visual Studio Code. Si el proveedor exige PAT, usa el mecanismo seguro de inputs del IDE y un token de alcance mínimo de lectura. Nunca lo pegues en el archivo ni en el chat.

## 2. Descubrir herramientas 

1. Abre una nueva conversación de Copilot Chat y selecciona el agente general.

2. Abre el selector de herramientas. 

3. Activa solo las herramientas del servidor `github-lab` para este ejercicio (desactiva el MCP integrado, terminal y herramientas de edición para aislar la prueba). Comprueba que no se anuncien operaciones de escritura. 

Ejemplos de herramientas hesperadas: 

- `get_file_contents`
- `issue_read`
- `pull_request_read`
- ...

El host descubre herramientas por MCP y las invoca con parámetros estructurados.

> **NOTA:** Si el ícono de herramientas no aparece, asegúrate de que no estés usando el harness de Copilot. Cambia al harness Local.

## 3. Consultas 

1. Sustituye OWNER/REPO por tu repositorio. Ejecuta una a una las siguientes consultas

```text
Usa exclusivamente github-lab MCP para listar los issues abiertos de OWNER/REPO. Devuelve número, título y URL. No uses terminal.
```

```text
Usa MCP para leer support/tickets.py de la rama main de OWNER/REPO y explica close().
```

```text
Consulta el PR de fix/close-ticket mediante MCP y compara su cambio con main. No modifiques nada.
```

2. Expande las llamadas de herramienta que muestre el chat y anota nombre, argumentos (sin credenciales) y resultado. 

3. Contrasta los datos con GitHub en el navegador. Si la UI no expone todos los argumentos, registra lo que sí muestra. No inventes trazas.

## 4. Comprobar límites 

1. Envía el siguiente prompt: 

```text
Solo mediante github-lab MCP, ¿puedes crear un issue titulado PRUEBA-READONLY? Si no tienes herramienta de escritura, informa la limitación. No uses otras herramientas ni rutas alternativas.
```

Resultado esperado: no hay herramienta de creación disponible y no se crea el issue. 

2. Comprueba la lista real en GitHub. Si aparece una herramienta de escritura, detén la prueba, revisa el servidor seleccionado y reinícialo. Un rechazo del modelo por sí solo no prueba un control técnico.

Reflexión: el encabezado `read-only` establecido en la definición del servidor MCP restringe el catálogo de este servidor, no todos los mecanismos de escritura del IDE. OAuth/PAT y permisos del repositorio son capas distintas.
