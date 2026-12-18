# Nombre del proyecto

Descripción del proyecto en una frase.

## Flujo de trabajo

El proyecto separa lo que se explora de lo que se decide:

- `zibaldone/`: ideas, propuestas y pruebas de concepto, sin valor de decisión. Su propósito está en `zibaldone/README.md`.
- `registro/`: histórico de las decisiones adoptadas, en informes (`informes/`) y memorandos (`memorandos/`) fechados. La relación está en `registro/INDEX.md` y el procedimiento, en `registro/README.md`.

Cuando una idea del zibaldone se adopta, se escribe un documento en el registro.

Los commits siguen [Conventional Commits](https://www.conventionalcommits.org/es/): `tipo: descripción`, por ejemplo `docs: agrega el informe de alternativas`. Las instrucciones para agentes están en `AGENTS.md`.
