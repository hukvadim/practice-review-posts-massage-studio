# AGENTS.md — Зробити пости з відгуків для масажного кабінету

Завдання DevGuide: https://devguide.com.ua/practice/review-posts-massage-studio · starter v1.0.0 · категорія: social

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- eligible-eight: Вибрані вісім відгуків із дозволеним навчальним статусом.
- faithful-quotes: Цитати не змінюють слів і сенсу; пропуски позначені «…».
- privacy: Імена, контакти й персональні дані не розкриті.
- readable-cards: Картки легко читати, мають єдиний стиль і навчальне маркування.
- safe-captions: Підписи не містять медичних обіцянок або вигаданих тверджень.
- sources-gallery: Є таблиця джерел і локальний перегляд.

Паспорт: `task.slug` = `review-posts-massage-studio`, `task.version` = `1.0.0`.
