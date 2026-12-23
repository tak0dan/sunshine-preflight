[English](README.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Français](README.fr.md)

# sunshine-preflight

Comprobaciones de solo lectura que deben cumplirse antes de actualizar el sistema: que no se haya arrancado desde un punto de restauración, espacio libre, bloqueo de pacman, base de datos de paquetes, antigüedad del llavero de claves (keyring), un kernel que se actualizaría sin su módulo NVIDIA precompilado, batería, internet por HTTPS (nunca solo ping) y bloqueo de sudo.

```
sunshine-preflight                    # 0 todo bien, 1 advertencias, 2 bloqueo
sunshine-preflight check --json       # para la caja de herramientas y el actualizador, con el tiempo de cada comprobación
sunshine-preflight run -- CMD ...     # comprueba y luego ejecuta CMD con la suspensión y el apagado retenidos (systemd-inhibit)
```

Las comprobaciones de espacio libre y de NVIDIA siguen la idea del actualizador de EndeavourOS; el inhibidor de suspensión sigue a Garuda Update. El código es nuevo.
Pruebas: `tests/run.sh`.
