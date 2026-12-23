[English](README.md) | [Українська](README.uk.md) | [Español](README.es.md) | [Français](README.fr.md)

# sunshine-preflight

Перевірки лише для читання, які мають виконуватися перед оновленням системи: чи не завантажено систему з точки відновлення, вільне місце, блокування pacman, база даних пакетів, вік keyring, ядро, яке оновилося б без готового модуля NVIDIA, батарея, інтернет через HTTPS (ніколи не лише ping), блокування sudo.

```
sunshine-preflight                    # 0 — усе гаразд, 1 — попередження, 2 — блокувальна проблема
sunshine-preflight check --json       # для toolbox і засобу оновлення, з часом виконання кожної перевірки
sunshine-preflight run -- CMD ...     # перевірити, потім виконати CMD із заблокованим режимом сну та вимкненням (systemd-inhibit)
```

Перевірки вільного місця та NVIDIA ґрунтуються на ідеї засобу оновлення EndeavourOS; блокування сну — на Garuda Update. Код новий.
Тести: `tests/run.sh`.
