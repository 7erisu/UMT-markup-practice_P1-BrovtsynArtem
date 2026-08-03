# Flora — перший скоуп

Навчальний проєкт `UMT-markup-practice_P1-BrovtsynArtem` за темами 1–12.

- Живий сайт: https://7erisu.github.io/UMT-markup-practice_P1-BrovtsynArtem/
- Figma: https://www.figma.com/design/2Tj16H7IO7dq1ViTvIh57V/Flora?node-id=8203-59903

Адаптивна mobile-first верстка лендингу квіткової студії Flora за навчальним макетом.

## Реалізовано

- семантична HTML5-структура;
- нормалізація та власна система стилів;
- адаптивні стани для mobile, tablet і desktop;
- мобільне меню з керуванням клавіатурою;
- flex/grid-компонування, декоративні ефекти й анімації;
- оптимізовані WebP-зображення та відкладене завантаження;
- доступні focus-стани та підтримка `prefers-reduced-motion`;
- статична семантична розмітка без API-логіки наступних етапів.

## Запуск

Встановіть залежності:

```bash
npm install
```

Запустіть сторінку:

```bash
npm run dev
```

Production-збірка та локальний перегляд:

```bash
npm run build
npm run preview
```

## Перевірки

- W3C Nu HTML Checker: 0 помилок;
- W3C CSS Validator: valid, 0 помилок (службові попередження лише про CSS variables та `@import`);
- Lighthouse mobile: Performance 87, Accessibility 100, Best Practices 100, SEO 100;
- FCP 2.6 s, LCP 3.5 s, CLS 0, TBT 0 ms;
- production preview: статична сторінка збирається без помилок.
