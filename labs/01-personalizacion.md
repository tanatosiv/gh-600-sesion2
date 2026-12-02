# Lab 1 — Personalización 

**Meta:** distinguir instrucciones persistentes, rol especializado y skill reutilizable.

## 1. Instrucciones

1. Crea la carpeta `.github` y dentro, el archivo `copilot-instructions.md`.

2. Copia y pega el siguiente contenido. Guarda el archivo:

```text
# Convenciones del repositorio
Responde en español. Python 3.11+, biblioteca estándar, cambios mínimos.
Ejecuta `python -m unittest discover -v -s tests` al validar cambios, si tienes permiso.
No modifiques pruebas para ocultar defectos. No leas secretos ni publiques cambios sin autorización humana.
Distingue hechos observados de hipótesis. Cita archivos y funciones relevantes.
```

3. Dentro de `.github`, crea otra carpeta llamada `instructions` y dentro, el archivo `python.instructions.md`.

4. Copia y pega el siguiente contenido. Guarda el archivo:

```text
---
applyTo: "**/*.py"
---
Usa nombres descriptivos, anotaciones de tipos cuando aporten claridad y unittest. No agregues dependencias para resolver cambios simples.
```

5. Abre Copilot Chat e inicia una conversación nueva. 

6. Selecciona Agent. Solicita lo siguiente: 

```text
Explica la estructura del repositorio y sus convenciones de desarrollo. No modifiques archivos.
``` 

- Comprueba la respuesta en español y las convenciones. 
- Revisa referencias/contexto de la respuesta si la interfaz las muestra
- El estilo por sí solo no demuestra que se cargó un archivo.

## 2. Custom Agent

1. En la carpeta `.github`, crea la carpeta `agents` y dentro, el archivo `revisor.agent.md`.

2. Copia y pega el siguiente contenido. Guarda el archivo:

```text
---
name: Revisor de tickets
description: Revisa defectos y propone cambios mínimos sin editar archivos.
target: vscode
tools: ['read', 'search']
---
Inspecciona código y pruebas. Presenta hallazgos con evidencia, severidad, corrección propuesta y prueba de regresión. No edites archivos, no ejecutes comandos ni publiques resultados en GitHub. Si falta evidencia, indícalo.
```

3. En el selector de agentes del chat elige `Revisor de tickets` (recarga la ventana si no aparece).

4. Escribe el siguiente prompt en la ventana de Copilot Chat: 

```text
Revisa support/tickets.py y tests/test_tickets.py. Identifica el defecto, indica evidencia y sugiere una corrección sin editar.
```

Resultado esperado: `close` asigna `False`, propone `True`, no cambia archivos. El perfil limita herramientas a **lectura y búsqueda**. 

## 3. Agent Skill 

1. En la carpeta `.github`, crea la carpeta `skills`, dentro una carpeta llamada `issue-triage` y ahí crea el archivo `SKILL.md`.

2. Copia y pega el siguiente contenido. Guarda el archivo:

```text
---
name: issue-triage
description: Clasifica incidencias de soporte como bug, enhancement, question o needs-info y propone el siguiente paso con evidencia.
---
# Clasificación de incidencias
1. Identifica el comportamiento esperado y observado.
2. Si faltan datos esenciales, selecciona needs-info y formula una pregunta concreta.
3. Si existe una desviación reproducible, selecciona bug. Si se pide funcionalidad nueva, enhancement. Si se solicita orientación, question.
4. Devuelve categoría, evidencia, información faltante y siguiente paso. No inventes resultados ni modifiques GitHub.
```

3. En la ventana de Copilot Chat, cambia al agente general e inicia una nueva conversación. Escribe el siguiente prompt: 

```text
Usa la skill issue-triage para clasificar: al cerrar un ticket permanece abierto, se reproduce llamando close() y observando closed=False. No edites ni publiques nada.
```

Resultado esperado: bug, evidencia y próximo paso. 

1. Ahora escribe `La aplicación no funciona`. 

Resultado esperado: (needs-info). 

Comprueba si el chat muestra lectura de SKILL.md. Si no, pide leer explícitamente el archivo y distingue esa lectura de la activación automática.

## 4. Rama y PR

1. En la Terminal, ejecuta el siguiente comando para crear una rama y seleccionarla.

```bash
git switch -c fix/close-ticket
```

1. En una nueva conversación de Copilot Chat, con el agente general, escribe el siguiente prompt:

```text
Corrige exclusivamente el defecto de close en support/tickets.py. No cambies tests. Ejecuta python -m unittest discover -v -s tests y muestra el diff. No hagas commit ni push.
``` 

1. Autoriza solo el comando de pruebas y revisa el diff. Si no puedes editar, cambia manualmente la asignación a True.

1. Ejecuta el siguiente comando para comprobar que las pruebas son exitosas y revisar los cambios.

```bash
python -m unittest discover -v -s tests
git diff
```

1. Ahora confirma los cambios en la rama, sube los cambios a GitHub y propón un cambio (PR):

```bash
git add support/tickets.py
git commit -m 'Fix ticket closing'
git push -u origin fix/close-ticket
gh pr create --base main --title 'Fix ticket closing' --body 'Corrige el estado al cerrar, pruebas unitarias verificadas.'
```

Deja el PR abierto para el laboratorio 2. 

Resultado final esperado: tres pruebas exitosas y PR. Nosotros decide el merge, no el agente.
