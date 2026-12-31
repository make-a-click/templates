# make-a.click layouts

Community layouts for [make-a.click](https://make-a.click) pages. A layout changes how the whole page looks; the person's links, widgets and followers stay as they are. See them in the [marketplace](https://make-a.click/marketplace/layouts).

Looking for widgets? They are in [make-a-click/widgets](https://github.com/make-a-click/widgets).

## Send yours

1. Fork this repository and copy `starter/` to `layouts/your-name/`. The folder name is its address, so choose well: small letters, numbers and dashes.
2. Change the files. See it on your computer with `node tools/preview.mjs your-name` (Node.js 20 or newer, nothing to install).
3. Run `node tools/check.mjs your-name`. It says what is wrong and where.
4. Open a pull request with that one folder.

## What happens then

1. **An automatic check** reads the metadata, the pictures and the code, and opens it in a browser. It writes the result into your pull request. Fix what it says and push again.
2. **The test site.** When every check passes, your layout appears on [test-the.click](https://test-the.click/marketplace/layouts) in a few minutes, marked as Testing. It is not on make-a.click yet.
3. **A person from make-a.click tries it** and reads the code.
4. **After the merge** it appears on [make-a.click](https://make-a.click/marketplace/layouts) in a few minutes.

To update it, change your folder, raise `version` and open another pull request. Only the person in `"github"` can change it.

## The folder

```
layouts/your-name/
  metadata.json
  layout.html
  style.css
  background.html   optional
  logo.png          square, 128 to 1024 pixels, up to 256 KB
  banner.png        1000 to 2400 pixels wide, 2:1 to 3:1 (best 1500×600), up to 1 MB
  README.md         optional
```

## metadata.json

| Field | |
| --- | --- |
| `name` | 2 to 32 characters |
| `shortDescription` | 10 to 90 characters, shown on the card |
| `longDescription` | 30 to 2000 characters, shown on its page. `\n` starts a new line |
| `developer` | your name, as people see it |
| `github` | your GitHub username. Your name in the marketplace links to it |
| `version` | like `1.0.0` |
| `tags` | up to 5 words, optional |
| `settings` | see below, optional |

## Settings

People change these in the marketplace. You read them in your code. Up to 30 settings.

| `type` | Extra fields | `default` |
| --- | --- | --- |
| `text` | `maxLength` (up to 500), `placeholder` | a text |
| `color` | | `"#5b8cff"` |
| `toggle` | | `true` or `false` |
| `range` | `min`, `max`, `step`, `unit` (`px`, `%`, `rem`, `s`, `ms`, `deg`) | a number |
| `select` | `options`: a list of `{ "value": "left", "label": "Left" }` | the `value` of one option |

Every setting needs `key` (small letters, numbers, dashes), `type`, `label` and `default`. `help` is optional: a short note under the field.

```json
"settings": [
  { "key": "accent", "type": "color", "label": "Accent colour", "default": "#5b8cff" },
  { "key": "title", "type": "text", "label": "Title", "maxLength": 40, "default": "Hello" }
]
```

In `style.css`:

- a `color` or `range` is a variable: `color: var(--set-accent)`
- a `toggle` or `select` is an attribute on the layout: `:scope[data-set-align="left"] .l-card { … }`, and `on` or `off` for a toggle

In `layout.html`:

- `<span data-text="title"></span>` shows a text setting
- `<div data-if="cursor">…</div>` is there only when the toggle is on or the text is not empty
- `<div data-if="align=left">…</div>` is there only for that choice of a select

## layout.html

Plain structure, without scripts, links or styles. Allowed tags: `div section header main aside footer article nav span p h2 h3 h4 ul ol li strong em small b i figure figcaption br hr`. Every class starts with `l-`.

The site puts the real profile into slots:

| Slot | |
| --- | --- |
| `name` | needed |
| `social` | needed: followers, Follow, Message |
| `widgets` | needed: all links and widgets. Or use both `widgets-profile` (those the owner keeps next to the profile) and `widgets-main` |
| `avatar`, `banner`, `badges`, `handle`, `bio`, `info`, `connections` | optional |
| `comments` | optional. Without it they are at the end |

```html
<div class="l-page">
  <slot name="avatar"></slot>
  <slot name="name"></slot>
  <slot name="social"></slot>
  <slot name="widgets"></slot>
</div>
```

An empty part, such as a bio nobody wrote, leaves nothing behind.

## style.css

It works only inside your layout. `:scope` is the layout itself. Useful classes: `.slot-avatar`, `.slot-banner`, `.min-name`, `.min-handle`, `.min-bio`, `.min-info`, `.min-social`, `.min-connections`, `.min-connection`, `.min-items`, `.min-row` (a link), `.widget-card`, `.min-heading`.

Set the colours of the profile with `--min-name`, `--min-bio`, `--min-handle` and `--min-heading`.

Not allowed: `@import`, `@font-face`, backslashes and pictures from other sites. A small picture can be written into the code (`data:image/…`). Names of `@keyframes` start with `l-`.

## background.html

For a moving background. It is the only place for JavaScript: it runs in an isolated frame behind the page, cannot see the page and cannot be clicked. Settings are in `window.mac.settings`. Please stop the movement for people with `prefers-reduced-motion`.

## Good to know

- Try it on a phone, with a long name, and with no bio.
- Send only what you made yourself or may share. Everything here is under the [MIT license](LICENSE).
