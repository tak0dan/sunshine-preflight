[English](README.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Français](README.fr.md)

# sunshine-preflight

Vérifications en lecture seule qui doivent être satisfaites avant une mise à jour du système : ne pas avoir démarré depuis un point de restauration, espace libre, verrou pacman, base de données des paquets, ancienneté du trousseau de clés (keyring), un noyau qui serait mis à jour sans son module NVIDIA précompilé, batterie, internet via HTTPS (jamais un simple ping), verrouillage de sudo.

```
sunshine-preflight                    # 0 tout va bien, 1 avertissements, 2 blocage
sunshine-preflight check --json       # pour la boîte à outils et le programme de mise à jour, avec la durée de chaque vérification
sunshine-preflight run -- CMD ...     # vérifie, puis exécute CMD en retenant la mise en veille et l'arrêt (systemd-inhibit)
```

Les vérifications d'espace libre et de NVIDIA reprennent l'idée du programme de mise à jour d'EndeavourOS ; l'inhibiteur de veille reprend celle de Garuda Update. Le code est nouveau.
Tests : `tests/run.sh`.
