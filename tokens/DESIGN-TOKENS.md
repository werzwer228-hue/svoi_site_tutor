# Дизайн-токены сайта

Единые токены для всех сайтов, собранных на базе проекта **neon-demo**.
Используйте их вместо произвольных цветов/отступов. Если в примере сайта или
промпте используется значение вне токенов — это баг, а не стиль.

## Цвета

| Токен | Значение | Назначение |
|---|---|---|
| `--bg` | `#0d0510` | Основной фон (глубокая фиолетовая ночь) |
| `--bg-2` | `#160a1c` | Поверхность вторичная |
| `--surface` | `rgba(255,255,255,.06)` | Полупрозрачная поверхность |
| `--tint` | `rgba(226,84,155,.16)` | Фирменный отблеск-розовый |
| `--primary` | `#e2549b` | Главный акцент (розовый) |
| `--primary-2` | `#ff8ec4` | Светлый акцент |
| `--violet` | `#be5cff` | Виртуально-фиолетовый акцент |
| `--cyan` | `#5ce1e6` | Вторичный холодный акцент |
| `--ink` | `#f7ecf5` | Основной текст |
| `--ink-soft` | `rgba(247,236,245,.72)` | Второстепенный текст |
| `--ink-mute` | `rgba(247,236,245,.52)` | Подсказки |
| `--line` | `rgba(255,255,255,.10)` | Разделители, волоски |
| `--danger` | `#ff5d7a` | Фатальные действия |

## Градиенты

- `--grad-aurora` — `linear-gradient(135deg, #e2549b 0%, #be5cff 45%, #5ce1e6 100%)`
- `--grad-neon` — `linear-gradient(180deg, rgba(226,84,155,.5), rgba(94,255,200,.2))`
- `--grad-sheen` — `linear-gradient(150deg, rgba(255,255,255,.35), transparent 40%, rgba(255,255,255,.12))`

## Типографика

```css
--font-display: "Segoe UI Variable Display", "Segoe UI", -apple-system, BlinkMacSystemFont, "Helvetica Neue", Arial, sans-serif;
--font-mono: "Cascadia Code", "JetBrains Mono", "SFMono-Regular", Consolas, monospace;
--fs-display: clamp(2.4rem, 6vw, 4.2rem);
--fs-h1: clamp(1.9rem, 4vw, 3rem);
--fs-h2: clamp(1.25rem, 2.4vw, 1.7rem);
--fs-body: 1rem;
--fs-small: .875rem;
--fs-mono: .82rem;
--lh-tight: 1.08;
--lh-body: 1.65;
--tracking-tight: -.02em;
```

## Отступы и радиусы

```css
--space-1: .25rem;  --space-2: .5rem;  --space-3: .75rem;
--space-4: 1rem;    --space-6: 1.5rem; --space-8: 2rem;
--space-12: 3rem;   --space-16: 4rem;
--radius-sm: 8px;  --radius-md: 14px;  --radius-lg: 22px;  --radius-xl: 32px;  --radius-full: 9999px;
```

## Тени и свечение

```css
--shadow-soft: 0 24px 60px -28px rgba(0,0,0,.65);
--shadow-glow: 0 0 24px rgba(226,84,155,.45);
--shadow-glow-violet: 0 0 32px rgba(190,92,255,.4);
--blur-glass: blur(22px) saturate(160%);
```

## Движение

```css
--ease-out: cubic-bezier(.2,.9,.2,1);
--dur-fast: .18s;  --dur-base: .35s;  --dur-slow: .6s;
```

## z-index

| Уровень | Значение |
|---|---|
| фон/canvas | `0` |
| контент | `1` |
| sticky/nav | `100` |
| курсор/эффекты | `120` |

## Адаптивность

Точки слома: `640 / 760 / 1024 / 1366px`. Контейнер: `max-width: 1200px`, боковой отступ `clamp(1.25rem, 4vw, 2.5rem)`.
