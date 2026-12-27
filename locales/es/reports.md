# Redacción de informes en español

Locale pack for agent-ecc, Spanish. The core stays English, this file fixes the exact report phrasing in Spanish.

## Forma de la línea

Un elemento por línea, orden fijo: marcador primero, nombre del repositorio, número como enlace, estado en palabras, y solo el delta que importa. El nombre del repositorio se repite en cada línea, sin encabezados de agrupación por repositorio, y varios elementos nunca comparten una línea.

`- <marcador> <repositorio> [#<número>](<enlace>) <estado>[, <delta>]`

Marcadores, conjunto fijo: ✅ fusionado, ❌ no fusionado o cerrado sin fusionar, 🔴 CI red, 🟢 CI green solo cuando cambió, 💬 comentario, 👀 revisión, 🆕 abierto.

## Estados

- Fusionado: "fusionado". No fusionado: "no fusionado", nunca acortado a un simple "cerrado" cuando lo importante es que el cambio no entró. Nunca uses la palabra inglesa merged en un informe en español.
- Abierto, cerrado, comentario, revisión: con esas palabras.
- CI va en su propia línea: `- 🔴 <repositorio> CI red, run [<run id>](<enlace>), job <job fallido>`. CI green solo cuando cambió, misma forma con 🟢.

Ejemplo, repositorios y números ficticios:

- ✅ widgets [#412](https://example.com/widgets/pull/412) fusionado
- ❌ widgets [#415](https://example.com/widgets/pull/415) no fusionado, actualizado tras la revisión
- 🔴 api-server CI red, run [12345678901](https://example.com/api-server/actions/runs/12345678901), job build-windows
- 💬 parser [#87](https://example.com/parser/pull/87) comentario

## Reglas de forma

- Solo el delta. Los bloqueos sin cambios se omiten después del primer informe del día.
- Sin explicar qué hace el arreglo ni por qué se eligió, hasta que el usuario pida más detalle.
- Los comentarios propios y las rondas del bot de revisión que ya se están corrigiendo no se informan en el chat.
- Un bloqueo que necesita al usuario va en la primera línea del mensaje, encima de las líneas de elementos.
