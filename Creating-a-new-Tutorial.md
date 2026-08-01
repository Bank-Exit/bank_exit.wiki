# Creating a New Tutorial

This guide explains how to create a new tutorial in the application.

A tutorial consists of two parts:

- **Metadata**, stored in a YAML file, used to register the tutorial.
- **Content**, written as a localized Markdown template.

To edit the content of an existing tutorial, see the [Editing an existing Tutorial](https://github.com/Bank-Exit/bank_exit/wiki/Editing-an-existing-Tutorial) guide.

## Tutorial structure

Each locale contains its own metadata file:

```text
db/yaml/<locale>/tutorials.<locale>.yml
```

The tutorial content is stored in:

```text
app/views/tutorials/<underscored_identifier>/show.<locale>.html.md
```

For example:

```text
db/yaml/en/tutorials.en.yml
app/views/tutorials/crash_course/show.en.html.md
```

## 1. Register the tutorial

Add a new entry to `tutorials.<locale>.yml`.

Example:

```yaml
- title: Crash Course
  identifier: crash-course
  level: 0
  time: 15
  created_at: 2026-07-21
  highlight: true
  short_description: Learn the basics in just a few minutes.
```

Supported fields:

| Key                 | Type                    | Description                                                            |
| ------------------- | ----------------------- | ---------------------------------------------------------------------- |
| `title`             | `string`                | Tutorial title displayed to users.                                     |
| `identifier`        | `string`                | Unique slug used for routing and locating the Markdown template.       |
| `level`             | `integer`               | Difficulty level (`0` = beginner, `1` = intermediate, `2` = advanced). |
| `time`              | `integer`               | Estimated completion time in minutes (optional).                       |
| `created_at`        | `string`                | ISO 8601 creation date (optional).                                     |
| `highlight`         | `boolean`               | Whether the tutorial is featured on the tutorials page (optional).     |
| `banner`            | `string`                | Banner image identifier (optional).                                    |
| `short_description` | `string` or `multiline` | Short summary used for SEO and listings (optional).                    |
| `author`            | `string`                | Tutorial author (optional).                                            |

## 2. Choose an identifier

Every tutorial requires a unique `identifier`.

The identifier:

- must be unique within a locale;
- is used in the tutorial URL;
- determines the tutorial directory;
- **must be identical across every translation** of the tutorial.

Example:

| Locale | Identifier     | View                                               |
| ------ | -------------- | -------------------------------------------------- |
| `en`   | `crash-course` | `app/views/tutorials/crash_course/show.en.html.md` |
| `fr`   | `crash-course` | `app/views/tutorials/crash_course/show.fr.html.md` |
| `es`   | `crash-course` | `app/views/tutorials/crash_course/show.es.html.md` |

> [!IMPORTANT]
> The directory name always uses the underscored version of the identifier (`crash-course` → `crash_course`).

## 3. Create the tutorial content

Create a Markdown template for each locale:

```text
app/views/tutorials/<underscored_identifier>/show.<locale>.html.md
```

Example:

```text
app/views/tutorials/crash_course/show.en.html.md
```

You can now write the tutorial using Markdown. See the [Editing an existing Tutorial](https://github.com/Bank-Exit/bank_exit/wiki/Editing-an-existing-Tutorial) guide for the supported syntax.

## 4. Writing tutorial content

Tutorials are written in Markdown and rendered using the **CommonMarker** Ruby gem.

GitHub-style admonitions are supported to highlight important information:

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

For more information about editing and previewing tutorial content, see the [Editing an existing Tutorial](https://github.com/Bank-Exit/bank_exit/wiki/Editing-an-existing-Tutorial) guide.

## 5. Always create the English version

> [!IMPORTANT]
> The English (`en`) version **must always exist**, even if the tutorial is primarily written in another language.

English is the application's fallback locale. Whenever a translation is missing, the English version is displayed instead.

Every tutorial must therefore include:

- an entry in `db/yaml/en/tutorials.en.yml`;
- a corresponding `show.en.html.md` file.
