# Editing an existing Tutorial

This guide explains how to edit the content of an existing tutorial.

To create a new tutorial, including its metadata, see the [Creating a new Tutorial](https://github.com/Bank-Exit/bank_exit/wiki/Creating-a-new-Tutorial) guide.

## Tutorial structure

Tutorial content is stored in localized Markdown files:

```text
app/views/tutorials/<underscored_identifier>/show.<locale>.html.md
```

Each locale has its own file.

Example:

```text
app/views/tutorials/crash_course/show.en.html.md
app/views/tutorials/crash_course/show.fr.html.md
```

---

## 1. Locate the tutorial

Each tutorial is identified by its `identifier` (also called its slug).

The directory name is the underscored version of the identifier.

| Identifier        | Directory         |
| ----------------- | ----------------- |
| `crash-course`    | `crash_course`    |
| `getting-started` | `getting_started` |

For example:

```text
app/views/tutorials/crash_course/show.en.html.md
```

---

## 2. Update every translation

Each language has its own Markdown file.

Whenever you modify a tutorial, update every available translation to keep the documentation consistent.

> [!TIP]
> The tutorial identifier must remain identical across all locales. Only the Markdown content should differ.

---

## 3. Preview your changes

> [!WARNING]
> Some templates contain embedded Ruby code or Rails-generated content. As a result, they cannot always be rendered correctly by Markdown editors or on GitHub.

To verify the final rendering:

1. Start the Rails application.
2. Open the tutorial in your browser.

This is the only reliable way to preview the page exactly as users will see it.
