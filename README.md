# Clase 2 — Laboratorios GH-600

Tres laboratorios sobre un repositorio privado de práctica. El código contiene un defecto deliberado. 

## Requisitos
- VS Code actualizado, GitHub Copilot y Copilot Chat habilitados, cuenta con acceso a agent mode, MCP y solicitudes Copilot. Las políticas de organización pueden impedir algunas funciones.
- Git, Python 3.11+ y GitHub CLI (`gh`). Para `gh-aw`, macOS/Linux o Windows con WSL (abrir el repositorio desde WSL si corresponde).
- Permiso para crear repositorios, ramas, issues, PR y ejecutar Actions. Usar datos ficticios y repositorio privado descartable.

## Configuración inicial

1. Crea una nueva carpeta donde desees y ábrela desde Visual Studio Code.

1. Abre una nueva Terminal en Visual Studio Code.

1. Ejecuta los siguientes comandos para iniciar sesión en GitHub mediante GitHub CLI y solicita permiso de acceso completo a repositorios (código, issues, PRs y contenido) además de permiso de creación y edición de archivos de GitHub Actions:

```bash
gh auth login --scopes repo,workflow
gh auth status
```

4. Crea una carpeta llamada `support` con un archivo llamado `tickets.py`.

```python
"""Modelo mínimo de tickets, sin dependencias externas."""
from dataclasses import dataclass

@dataclass
class Ticket:
    title: str
    priority: str = 'normal'
    closed: bool = False

    def __post_init__(self):
        if not self.title.strip():
            raise ValueError('El título es obligatorio')
        if self.priority not in {'normal', 'high'}:
            raise ValueError('Prioridad inválida')

    def close(self):
        self.closed = False  # Defecto intencional para el laboratorio 1
```

5. Crea una carpeta llamada `tests` con un archivo llamado `test_tickets.py`.

6. Copia y pega el contenido del archivo `test_tickets.py`:

```python
import unittest
from support.tickets import Ticket

class TicketTests(unittest.TestCase):
    def test_title(self):
        with self.assertRaises(ValueError):
            Ticket(' ')
    def test_priority(self):
        with self.assertRaises(ValueError):
            Ticket('Error', 'unknown')
    def test_close(self):
        ticket = Ticket('Error de acceso')
        ticket.close()
        self.assertTrue(ticket.closed)
```

7. Ejecuta el siguiente comando en la terminal.

```bash
python -m unittest discover -v -s tests
```

Se ejecutarán las pruebas unitarias que acabas de agregar. La última prueba falla intencionalmente: `test_close`, mientras que las otras dos pasan. En Windows puede usarse `py -3` en lugar de `python`.

8. Inicializa el repositorio en la carpeta actual, agregando los archivos y creando un commit mediante los siguientes comandos:

```bash
git init -b main
git add .
git commit -m 'Inicio GH-600'
```

9. Por medio de los siguientes comandos, crea en tu cuenta de GitHub un repositorio privado con el contenido de la carpeta actual, también el remoto actual y sube los commits de la rama actual. También, habilita la pestaña de Issues.

```bash
gh repo create gh600-clase2 --private --source=. --remote=origin --push
gh repo edit --enable-issues=true
```

Si el nombre existe, elige otro. Configura `git config user.name` y `git config user.email` si Git lo solicita. 

10. Prepara etiquetas y dos issues para el laboratorio 2:

```bash
gh label create needs-info --color FBCA04 --force
gh label create bug --color D73A4A --force
gh label create enhancement --color A2EEEF --force
gh label create question --color D876E3 --force
gh issue create --title 'Ticket no se cierra' --body 'Crear Ticket, invocar close(). Se espera closed=True pero sigue False.'
gh issue create --title 'Exportar tickets' --body 'Solicito exportación CSV de los tickets.'
```

11. Obtén el propietario y nombre del repositorio.

```bash
gh repo view --json nameWithOwner --jq .nameWithOwner
```

12. Guarda el valor de OWNER/REPO así como los números de issue. 

## Secuencia de laboratorios

1. [Personalizar agentes](labs/01-personalizacion.md)
2. [GitHub MCP Server](labs/02-mcp.md)
3. [Agentic Workflows](labs/03-workflows.md)

## Actividades

- Distinguir entre instrucciones, agente y skill
- Comprobar que las pruebas pasan y se abre un PR
- Invocar servidor MCP 
- Verificar catálogo read-only y ausencia de escritura
- Ejecutar GitHub Actions y revisar safe outputs 

## Otros laboratorios de apoyo

- [Agentic Workflows that Read the Room](https://github.com/skills/agentic-workflows-that-read-the-room)
- [Build Your AI Dream Team](https://github.com/skills/agent-orchestration-build-your-ai-dream-team)

## Limpieza
- Deshabilitar el workflow desde GitHub Actions
- Eliminar el secreto con `gh secret delete COPILOT_GITHUB_TOKEN`
- Revocar el PAT desde Settings
- Detener el servidor MCP 
- Cerrar PR/issues de prueba si procede. 
- Eliminar el repositorio privado 

## Referencias
- https://learn.microsoft.com/en-us/training/modules/agent-tooling-mcp-execution-environments/
- https://learn.microsoft.com/en-us/training/modules/multi-agent-systems-orchestration/
- https://docs.github.com/en/copilot/reference/customization-cheat-sheet
- https://docs.github.com/en/copilot/reference/custom-agents-configuration
- https://github.com/github/github-mcp-server/blob/main/docs/remote-server.md
- https://github.github.com/gh-aw/setup/quick-start/
- https://github.github.com/gh-aw/reference/safe-outputs/
- https://github.github.com/gh-aw/gallery/ai-issue-triage/
