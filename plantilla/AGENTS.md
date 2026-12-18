# AGENTS.md

Instrucciones para los agentes que trabajen en este proyecto. La presentación está en `README.md`.

## Primera sesión

Si `README.md` conserva los textos «Nombre del proyecto» o «Descripción del proyecto en una frase.», pregunta a la persona los datos que falten y complétalos. Después, elimina esta sección.

## Dónde está cada cosa

| Ruta | Contenido |
| :--- | :--- |
| `registro/` | Histórico de decisiones adoptadas |
| `zibaldone/` | Exploración y pruebas de concepto, sin valor de decisión |

Cuando aparezca una carpeta principal nueva, añádela a esta tabla.

## Decisiones y exploración

- **Antes de proponer un cambio importante**, consulta `registro/INDEX.md`: puede que la alternativa ya se haya rechazado, con su motivo.
- **Cuando se adopte una decisión**, escribe un informe en `registro/informes/` o un memorando en `registro/memorandos/`, con el formato y la cabecera que explica `registro/README.md`, y anótalo en `registro/INDEX.md`.
- **En la cabecera, pon tu arnés y tu modelo reales.** Si no los conoces, escribe `desconocido`.
- **No reescribas documentos ya registrados.** Un cambio de criterio va en un documento nuevo que cite al anterior.
- **Las ideas, comparativas y pruebas de concepto** van en `zibaldone/`. No las trates como decisiones.

## Commits

- Siguen Conventional Commits: `tipo: descripción`, con `feat`, `fix`, `docs`, `refactor`, `test` o `chore`.
- Cada commit recoge un cambio con sentido propio.
- Haz commit o push solo cuando se te pida.

## Idioma

La documentación y los commits se escriben en español.
