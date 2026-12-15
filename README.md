# cope

Say a true thing. Hear one back. Nothing is kept.

A small web room for people in recovery. You listen to one anonymous message, then you may leave one. It needs Node.js 18 or newer and no packages.

[chuumind.com](https://chuumind.com)

```
node server.mjs
```

Open http://localhost:8737. Set `PORT` to use another port, for example `PORT=3000 node server.mjs`. The server prints:

```
cope is listening on http://localhost:8737
nothing is written to disk. stop the process and it is all gone.
```

The page is `index.html`. The wire is `server.mjs`. Personal lists stay in
the browser. The process writes nothing to disk. Stop it and the room is empty.

The wire has two calls. `POST /say` with `{"text":"...","marks":[]}` answers `{"ok":true,"held":1}`. `POST /hear` with `{"accepts":[]}` answers one message and removes it, or `{"empty":true,"held":0}`.

Limits: a message is cut to 1,200 characters and 6 marks. A body over 8,192 bytes gets HTTP 400. At most 500 messages wait, each for 20 minutes, then it is forgotten unread. The server does not make anyone listen before speaking; only the page does. The page accepts every mark and filters with your word list. Your word list and day count live in the browser's local storage.

Tests: `npm test`.

Not treatment. If you are in danger call 988 (US) or your local emergency number.

MIT. Justichuu.
