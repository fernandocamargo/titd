# titd

> Today is the day (this is the documentation)

**2020. A file can't know where it lives. The build can. A Babel macro names every translation after the folder it sits in.**

> [!WARNING]
> Archived, for archaeological purposes only. This is an old experiment, kept public as a record of how an idea grew. It is not maintained and not meant for use. The idea lives on in [death-by-a-thousand-cuts](https://github.com/everything-dies/death-by-a-thousand-cuts), and it runs in [Stockroom](https://fernandocamargo.github.io/framework-demo/).

## The idea

A translation needs a key, and a key needs a name. People invent the names, mistype them, and use the same one twice. But the name already exists: it is the path of the folder that holds the message.

So a component's `messages.js` says only what the messages are:

```js
// client/src/components/app/header/messages.js
import { defineMessages } from '@macros/i18n/macro';

export default defineMessages({
  navigation: {
    'about-us': { label: 'About us', title: 'Click to know more about us' },
    logout: { label: 'Logout', title: 'Click to logout' },
  },
});
```

At build time the macro rewrites that call and adds a namespace: the folder's path. The message ids become paths, such as `components/app/header/navigation/about-us/label`. Nobody chose that id, and nobody can get it wrong.

## Where to look

- `client/src/macros/i18n/`: the macro. `modules/define-messages/` does the rewrite.
- `client/src/components/app/header/`: one component as a folder: `index.js`, `render.js`, `statics.js`, `messages.js`, `hooks.js` and `style.js`.

## Where it was going

It covers one layer only. The render still calls its own hooks, and `index.js` still stacks the style by hand.

But it was the first time the build did a job that the developer used to do. If the build can name the translations, it can wire the other layers too.

## The road

One idea, tried again and again: a component is a folder, each concern is a file, and the wiring is not the developer's job.

| Year | Attempt | What it tried |
|---|---|---|
| 2018 | [architecture](https://github.com/fernandocamargo/architecture) | The folder, wired by hand |
| **2020** | **[titd](https://github.com/fernandocamargo/titd)** | **The first macro: translations named after their folder. You are here** |
| 2021 | [butws](https://github.com/fernandocamargo/butws) | One macro and one core for the whole component |
| 2021 | [uniform](https://github.com/fernandocamargo/uniform) | A macro that writes a form field's props |
| 2021 | [heatug](https://github.com/fernandocamargo/heatug) | The app's root as a macro |
| 2022 | [Lab](https://gist.github.com/fernandocamargo/044f133b2152e30dc37c2a608535bbb0), a gist | Seven files, one lazy component |
| 2023 | [sankara](https://github.com/fernandocamargo/sankara) | State from folders. Two stubs |
| 2023 | [swc.ts](https://gist.github.com/fernandocamargo/93a351e50c6733b607b76508a17e858d) and [🧠.ts](https://gist.github.com/fernandocamargo/d0114fdd16b3f192c8490aad8119c674), two gists | The folder names the component. 31 lines that assemble one |
| 2025 | [nodh-sandbox](https://github.com/fernandocamargo/nodh-sandbox) | A shadow root, a lazy render, a skin chosen by a setting |
| 2025 | [flesh-cage](https://github.com/everything-dies/flesh-cage) | That hunch as a styling library |
| 2026 | [no-joy](https://github.com/everything-dies/no-joy) | A Vite plugin, and a TypeScript server plugin that types what it injects |
| 2026 | [death-by-a-thousand-cuts](https://github.com/everything-dies/death-by-a-thousand-cuts) | The framework. Try it in [Stockroom](https://fernandocamargo.github.io/framework-demo/) |
