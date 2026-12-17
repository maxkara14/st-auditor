# Быстрый аудит · Отложенное обновление заголовка

[English](quick.md)

Фрагмент вымышленного расширения, demo.js, строки 1–4. Вместо API SillyTavern используется локальная имитация.

```js
export async function refresh(host) {
  const title = await host.readTitle(host.activeId)
  host.titles.set(host.activeId, title)
}
```

## [DEMO-01] После смены чата заголовок попадает в чужую запись кэша

**🟡 MEDIUM · Асинхронность · Подтверждено в Node.js 22.16.0 · Низкая сложность**

В строках 2–3 функция refresh дважды читает активный ID с паузой на await. В памяти может появиться неверный заголовок для другого чата. Запись на диск не установлена.

Добавьте этот код к фрагменту и запустите полученный файл как ES-модуль в Node.js.

```js
for (const switchChat of [false, true]) {
  const host = { activeId: 'A', titles: new Map(), readTitle: async id => 'title ' + id }
  const pending = refresh(host)
  if (switchChat) host.activeId = 'B'
  await pending
  console.log(switchChat, Array.from(host.titles))
}
```

| Сценарий | Ожидалось | Получено |
|---|---|---|
| Остаться в A | A → title A | A → title A |
| Перейти в B | A → title A | B → title A |

Сохраните исходный ID перед ожиданием и используйте его в обеих операциях. Если чат могут удалить во время чтения, проверьте актуальность записи перед обновлением. Повторите оба сценария и убедитесь, что кэш B остался без изменений. Удаление и повторное использование ID не проверялись.

Проверена одна функция. Данных для оценки готовности расширения к релизу недостаточно.
