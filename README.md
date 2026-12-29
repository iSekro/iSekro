# iSekro

Desarrollo herramientas para Windows y para equipos que trabajan con Git. Me interesa que cada diagnóstico se pueda reproducir, desde un conflicto entre nombres de archivo hasta un cambio en el consumo de memoria.

## Proyectos destacados

| Proyecto | Qué puedes hacer | Tecnología |
| --- | --- | --- |
| [TreePort](https://github.com/iSekro/TreePort) | Revisar una rama sin extraerla y detectar rutas incompatibles con Windows antes de integrar cambios. | Rust · Git · JSON |
| [PulseDiff](https://github.com/iSekro/PulseDiff) | Comparar el uso de RAM y CPU por aplicación antes y después de un cambio, y exportarlo a CSV. | C# · .NET · Windows |

## Prueba TreePort

Con Rust y Git instalados, puedes probar dos conflictos habituales sin tocar tu repositorio.

```sh
cargo install --locked --git https://github.com/iSekro/TreePort.git treeport
treeport --demo
```

[Guía en español](https://github.com/iSekro/TreePort/blob/main/README.es.md) · [English documentation](https://github.com/iSekro/TreePort#readme) · [Descargar PulseDiff](https://github.com/iSekro/PulseDiff/releases/latest)
