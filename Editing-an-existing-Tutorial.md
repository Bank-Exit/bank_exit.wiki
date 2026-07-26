This guide explains how to edit the content of an article on the site. See the [Creating a new Tutorial](https://github.com/Bank-Exit/bank_exit/wiki/Creating-a-new-Tutorial) guide for more information about editing tutorial content.

## 1. Locate the article file

Each article is identified by a **slug**, for example `crash-course`.

The directory name is the **underscored slug**:

| Slug              | Directory         |
| ----------------- | ----------------- |
| `crash-course`    | `crash_course`    |
| `getting-started` | `getting_started` |

The article files are located at:

```text
app/views/tutorials/<underscored_slug>/show.<locale>.html.md
```

For example:

```text
app/views/tutorials/crash_course/show.fr.html.md
app/views/tutorials/crash_course/show.en.html.md
```

## 2. Update all translations

Each locale has its own Markdown file.

When making changes, remember to update all available locales to keep the documentation consistent.

## 3. Markdown syntax

Articles are written in Markdown and rendered using the Ruby gem **CommonMarker**.

The following GitHub-style admonitions are supported:

- `NOTE`
- `TIP`
- `IMPORTANT`
- `WARNING`
- `CAUTION`

Example:

```markdown
> [!TIP]
> You can use admonitions to highlight important information.
```

## 4. Preview your changes

[!WARNING]
Some Markdown templates contain embedded Ruby code or Rails-generated images. As a result, they cannot be previewed correctly in a Markdown editor or directly on GitHub.

To verify the final rendering, run the Rails server and open the article in your browser.

This is the only way to ensure the rendered page matches what users will see.
