# Publisters Production

Одностраничный сайт студии Publisters Production — визуальный контент для брендов и бренд-медиа.

## Структура

```
index.html          — вся разметка и стили страницы
assets/js/motion.js — скролл-анимации и интерактив
assets/img/         — изображения (jpg / webp / png)
assets/fonts/       — TT Bluescreens, TT Firs Text (woff2)
```

## Локальный запуск

Статика без сборки — достаточно любого http-сервера:

```bash
python3 -m http.server 8000
```

Затем открыть http://localhost:8000

## Деплой

Сайт публикуется через GitHub Pages из ветки `main` (корень репозитория).
