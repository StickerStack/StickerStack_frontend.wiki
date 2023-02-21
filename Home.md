# Документация frontend части проекта Sticker Stack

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

## Как залить свои изменения

https://www.conventionalcommits.org/ru/v1.0.0/

### Как отправить на ревью
Любые изменения должны приходить из новой ветки, которая создана от наиболее поздней версии ветки main. Далее создается пулреквест на слияние этой новой ветки с main. Код должны одобрить _**хотя бы два человека**_, прежде чем будет доступен merge. В параметрe Reviewers можно запросить ревью и одобрение у конкретных пользователей.

![Form desctop — копия (4)](https://user-images.githubusercontent.com/107041912/220110778-6318df50-9111-4d23-b2c7-42f612bb8252.png)

_Шаблон именования веток_: feature/<здесь краткое описание содержимого>. Например, feature/authorization, feature/new-design.

_Шаблон именования коммитов_: <разновидность изменений>: <краткое описание требуемых изменений>. Например, 'fix: rewrite error messages', 'feat: add validation to main form'.

После создания пулреквеста vercel автоматически реализует деплой данной ветки. Посмотреть его можно по ссылке Visit Preview.
![Form desctop — копия (4)](https://user-images.githubusercontent.com/107041912/220109439-c77d1386-d8a2-475d-8c76-1eefdc609326.png)

После каждого коммита в ветку деплой автоматически обновляется.

### Как сделать ревью
На странице пулреквеста нужно найти кнопку "Добавить ревью":

![Form desctop — копия (4)](https://user-images.githubusercontent.com/107041912/220410984-afa9ecb8-0ff5-489d-afa0-501883986aa7.png)

Далее следует проверить все измененные автором файлы. К любой строчке кода можно оставить комментарий. Далее можно прокомментировать, утвердить изменения (approve), либо запросить новые (request chages).

![Form desctop — копия (4)](https://user-images.githubusercontent.com/107041912/220411605-23278120-ff01-4d69-a9dc-2ba3c23ec5ae.png)


## Кодстайл


