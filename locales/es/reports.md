# Redacción de informes en español

Locale pack for agent-ecc, Spanish. The core stays English, this file fixes the exact report phrasing in Spanish.

## Estados

- Fusionado: "✅ fusionado", por ejemplo "#1688 ✅ fusionado".
- No fusionado: "❌ no fusionado", por ejemplo "#1746 ❌ no fusionado, actualizado tras la revisión". Nunca uses la palabra inglesa merged en un informe en español.
- Abierto, cerrado, comentario, revisión: con esas palabras.
- CI: "CI green, run <id>" o "CI red, run <id>", solo cuando CI cambió o está en rojo, con el enlace a la ejecución en el texto y el job fallido nombrado si está en rojo.

## Forma

- Una línea por elemento: número con enlace, estado, CI solo cuando cambió o está en rojo.
- Solo el delta. Los bloqueos sin cambios se omiten después del primer informe del día.
- Sin explicar qué hace el arreglo ni por qué se eligió, hasta que el usuario pida más detalle.
- Los comentarios propios y las rondas del bot de revisión que ya se están corrigiendo no se informan en el chat.
- Un bloqueo que necesita al usuario va en la primera línea del mensaje.
