# Quick audit · Delayed title refresh

[Русский](quick.ru.md)

Synthetic extension fragment, demo.js, lines 1–4. The host is a test double. No SillyTavern API or real chat is involved.

```js
export async function refresh(host) {
  const title = await host.readTitle(host.activeId)
  host.titles.set(host.activeId, title)
}
```

## [DEMO-01] Switching chats sends the title to the wrong cache entry

**🟡 MEDIUM · Async state · Reproduced in Node.js 22.16.0 · Low complexity**

In demo.js lines 2–3, refresh reads the current ID twice across an await. A late read can mislabel another chat in memory. There is no evidence of a persistent write.

Append this harness to the fragment and run the combined file as an ES module with Node.js.

```js
for (const switchChat of [false, true]) {
  const host = { activeId: 'A', titles: new Map(), readTitle: async id => 'title ' + id }
  const pending = refresh(host)
  if (switchChat) host.activeId = 'B'
  await pending
  console.log(switchChat, Array.from(host.titles))
}
```

| Case | Expected cache | Observed |
|---|---|---|
| Stay on A | A → title A | A → title A |
| Switch to B | A → title A | B → title A |

Capture the ID before awaiting and use it for both operations. If entries can be deleted while waiting, check that the original entry is still valid before writing. Repeat both cases and verify B remains untouched. Reused IDs and deletion were not tested.

This focused review covers one function. It cannot establish release readiness.
