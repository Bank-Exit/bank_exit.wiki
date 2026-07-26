This guide explains how to register a new tutorial in the application.

Tutorial metadata is stored in:

```text
db/yaml/<locale>/tutorials.<locale>.yml
```

The tutorial content itself must then be created in:

```text
app/views/tutorials/<underscored_identifier>/show.<locale>.html.md
```

See the **Editing a Site Article** guide for more information about editing tutorial content.

---

## 1. Add the tutorial to the YAML file

Each tutorial must be declared in `tutorials.<locale>.yml`.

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

---

## 2. Choose a unique identifier

Each tutorial must have an `identifier`.

The identifier:

- must be **unique within a locale**;
- is used to generate the tutorial URL;
- is used to locate the Markdown template;
- **must be identical across all translations** of the same tutorial.

For example:

| Locale | Identifier     | View                                             |
| ------ | -------------- | ------------------------------------------------ |
| `en`   | `crash-course` | app/views/tutorials/crash_course/show.en.html.md |
| `fr`   | `crash-course` | app/views/tutorials/crash_course/show.fr.html.md |
| `es`   | `crash-course` | app/views/tutorials/crash_course/show.es.html.md |

---

## 3. Always create the English version

> [!IMPORTANT]
> The English (`en`) tutorial **must always exist**, even if the tutorial is primarily written in another language.

English is the application's **fallback locale**. If a translation is missing in another locale, the English version will be displayed instead.

For this reason:

- Every tutorial must have an entry in `db/yaml/en/tutorials.en.yml`.
- Every tutorial must have a corresponding `show.en.html.md` file.

---

## 4. Tutorial schema

Each tutorial entry supports the following fields:

| Key                 | Type                    | Description                                                               |
| ------------------- | ----------------------- | ------------------------------------------------------------------------- |
| `title`             | `string`                | The title of the tutorial displayed to users.                             |
| `identifier`        | `string`                | Unique slug used for routing and locating the Markdown template.          |
| `level`             | `integer`               | Difficulty level (`0` = beginner, `1` = intermediate, `2` = advanced).    |
| `time`              | `integer`               | Estimated completion time in minutes (optional).                          |
| `created_at`        | `string`                | ISO 8601 creation date (optional).                                        |
| `highlight`         | `boolean`               | Whether the tutorial should be featured on the tutorials page (optional). |
| `banner`            | `string`                | Banner image identifier (optional).                                       |
| `short_description` | `string` or `multiline` | Short summary used for SEO (optional).                                    |
| `author`            | `string`                | Tutorial author (optional).                                               |

---

## Notes

- The `identifier` must remain the same across all translations.
- The English version is mandatory and acts as the fallback locale.
- The Markdown directory name is the **underscored** version of the identifier (`crash-course` → `crash_course`).
- After registering the tutorial in the YAML file, create the corresponding `show.<locale>.html.md` files.