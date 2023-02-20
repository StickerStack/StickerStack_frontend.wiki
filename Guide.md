# Документация frontend части проекта Sticker Stack

## Как залить свои изменения

Любые изменения должны приходить из новой ветки, которая создана от наиболее поздней версии ветки main. Далее создается пулреквест на слияние этой новой ветки с main. Код должны одобрить хотя бы два человека, прежде чем будет доступен merge.

_Шаблон именования веток_: feature/<здесь краткое описание содержимого>. Например, feature/authorization, feature/new-design.

_Шаблон именования коммитов_: <разновидность изменений>: <краткое описание требуемых изменений>. Например, 'fix: rewrite error messages', 'feat: add validation to main form'.

## Файловая структура

В корне проекта имеются папки...

Весь интерфейс разбит на отдельные React-компоненты, которые хранятся в папке Components. У каждого компонента имеется своя папка, в ней дочерние файлы - сам компонент, стили к нему.

```
├── src/
|    ├── components/                                   # React components
|    |   ├── UserProfile/
|    |   |   ├── UserProfile.tsx
|    |   |   └── UserProfile.module.scss
|    |   └── Card/
|    |       ├── Card.tsx
|    |       └── Card.module.scss
|    |
|    └── services/                                     # Redux
|        ├── actions/
|        |   ├── UserProfile.ts
|        |   └── Card.ts
|        |
|        └── reducers/
|            ├── UserProfile.ts
|            ├── Card.ts
|            └── index.ts
|
├── README.md
└── LICENSE.md
```

Требования к именованию файлов:

...

## Кодстайл

