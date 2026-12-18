# Registro

Histórico de las decisiones adoptadas en el proyecto, en forma de informes y memorandos. La relación de documentos está en [INDEX.md](./INDEX.md).

Las ideas y pruebas que aún no son una decisión van en [`zibaldone/`](../zibaldone/README.md).

## Cómo añadir un documento

1. Elige el tipo, que determina la subcarpeta:
   - **Informe**, en `informes/`: expone un asunto con detalle, con su contexto, las alternativas y la conclusión.
   - **Memorando**, en `memorandos/`: deja constancia breve de una decisión concreta y su motivo.
2. Crea en ella `AAAA-MM-DD-tipo-tema.md`, por ejemplo `memorandos/2026-01-31-memorando-formato-de-entrega.md`, con esta cabecera:

   ```yaml
   ---
   tipo: memorando
   titulo: Título del documento
   fecha: AAAA-MM-DD
   arnes: Nombre del arnés
   modelo: Nombre del modelo (identificador)
   ---
   ```

   `fecha` es la de creación, `arnes` es la herramienta con la que se escribió y `modelo`, el LLM utilizado. Si lo escribe una persona sin asistencia, pon `ninguno` en los dos últimos. Si no conoces un dato, escribe `desconocido`.
3. Añade su fila al final de la tabla de [INDEX.md](./INDEX.md), con el enlace al documento en su subcarpeta y una descripción breve.

Cada decisión lleva un identificador: `DEC-nn` si se adopta y `REJ-nn` si se rechaza. La numeración empieza en `01` y continúa a partir del último usado. Indica los identificadores en la descripción del índice, para poder localizarlos desde ahí.

## Cómo corregir o sustituir una decisión

Los documentos registrados no se reescriben, porque reflejan lo que se decidió en su fecha. Si una decisión cambia, crea un documento nuevo que cite el identificador de la anterior y explique el cambio. Solo se corrigen erratas y enlaces rotos.
