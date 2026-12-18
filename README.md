# Zibaldone

Plantilla para crear proyectos en los que se trabaja con agentes de IA, como Claude Code, Codex u OpenCode.

Al trabajar con agentes se generan muchas propuestas, comparativas y pruebas, y es fácil perder de vista qué se decidió y por qué. La plantilla concentra ese proceso de exploración y estudio en dos carpetas:

- **`zibaldone/`**, para explorar: ideas, propuestas y pruebas de concepto, sin valor de decisión.
- **`registro/`**, para decidir: informes y memorandos fechados con cada decisión adoptada o rechazada y su motivo.

El `AGENTS.md` de cada proyecto indica a los agentes cómo usarlas: consultar el registro antes de proponer un cambio importante, anotar en él lo que se decida y dejar en el zibaldone lo que aún se estudia.

La plantilla contiene `README.md`, `AGENTS.md`, `.gitignore` y las dos carpetas. El resto de la estructura queda abierto.

## Instalación y uso

Necesitas [Node.js](https://nodejs.org/) y [git](https://git-scm.com/).

1. Descarga la plantilla en una carpeta nueva:

   ```bash
   npx giget@latest gh:vjdiaz/zibaldone/plantilla mi-proyecto
   ```

2. Crea el historial de git del proyecto:

   ```bash
   cd mi-proyecto
   git init -b main
   git add .
   git commit -m "chore: agrega la estructura base del proyecto"
   ```

3. Escribe el nombre y la descripción en el `README.md` del proyecto. Si no lo haces, `AGENTS.md` pide al agente que te los pregunte en la primera sesión.

La carpeta debe ser nueva o estar vacía: si ya tiene contenido, giget se detiene sin modificar nada. Para usar la carpeta actual, escribe `.` en lugar de `mi-proyecto` y omite `cd`. En un proyecto ya empezado, copia a mano lo que te interese de [`plantilla/`](./plantilla/).

### Qué es giget

[giget](https://github.com/unjs/giget) es una herramienta de código abierto, mantenida por UnJS, que descarga los archivos de un repositorio sin su historial de git. No hay que instalarla: `npx` la ejecuta directamente. Por eso el proyecto empieza sin relación con el repositorio de la plantilla, y el historial propio se crea con `git init`.

Los cambios posteriores de la plantilla no llegan a los proyectos ya creados.

### Conectar un repositorio remoto

Si quieres subir el proyecto, crea un repositorio vacío y conéctalo:

```bash
git remote add origin <URL de tu repositorio>
git push -u origin main
```


## Desarrollo

Lo que recibe cada proyecto está en `plantilla/`, tal como se descarga. Su `AGENTS.md` está escrito para esos proyectos, no para este repositorio: tenlo en cuenta si editas la plantilla con un agente.

Los commits siguen [Conventional Commits](https://www.conventionalcommits.org/es/).

## Flujo de trabajo de los proyectos

1. Las ideas y pruebas se guardan en `zibaldone/`, con formato libre. Su propósito está en `zibaldone/README.md`.
2. Cuando una se adopta o se rechaza, se escribe un informe (`registro/informes/`) o un memorando (`registro/memorandos/`), según el procedimiento de `registro/README.md`.
3. El documento se anota en `registro/INDEX.md`, donde personas y agentes pueden consultar qué se ha decidido.

Los commits siguen Conventional Commits: `tipo: descripción`, por ejemplo `docs: agrega el informe de alternativas`.

## Licencia

[MIT](./LICENSE).
