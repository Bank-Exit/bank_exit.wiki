This documentation provides explanation to add or update a locale.  

Currently, the project supports:
- **English** 🇬🇧 (default) 
- **French** 🇫🇷
- **Spanish** 🇪🇸
- **German** 🇩🇪
- **Italian** 🇮🇹

Pull requests are welcome to add support for more languages! 

## 1. Add the language to the list of allowed locales

Edit the `config/application.rb` file to add the new locale code to `available_locales` and the language name in the `i18n_human_languages` config (in this case italian):

```ruby
# config/application.rb
config.i18n.available_locales = %i[fr en es de it] # <== Here

config.i18n_human_languages = {
  fr: 'Français',
  en: 'English',
  es: 'Español',
  de: 'Deutsch',
  it: 'Italiano' # <== and here
}.freeze
```

> [!NOTE]
> - Ensure that the language name is specified in the local country language.
> - Country flag is show as an emoji from the [countries](https://github.com/countries/countries#country-code-in-emoji) gem

## 2. Duplicate the base locale folders

Copy the existing locale folders and rename them with the new language code:

- From `config/locales/en` to `config/locales/it`
- From `db/yaml/en` to `db/yaml/it`

## 3. Rename all translation files in the new folders

Update the filenames to use the new locale suffix:

- `config/locales/it/application.en.yml` -> `config/locales/it/application.it.yml`
- `db/yaml/it/coins.en.yml` -> `db/yaml/it/coins.it.yml`

## 4. Update the locale key inside each YAML file

At the top of each YAML file, replace the locale code with the new one:

```yaml
# config/locales/it/application.it.yml
it:
  hello: Ciao !
  # ... other translation keys
```

## 5. Translate the values only

**Do not change the translation keys!** Only translate the values to the new language. Also do not touch of interpolated variables on strings values !

```yaml
en:
  added_on: Added %{date} ago
  updated_on: Updated %{date} ago

it:
  added_on: Aggiunto %{date} fa
  updated_on: Aggiornato %{date} fa
```

> [!NOTE]
> - Keep **Bank-Exit** as collective name (don't translate it).
> - For some content, you might adapt the information to better match the language. For example, a link that reference the Bitcoin whitepaper could be changed to point to the translated version.
> - Departments and regions are for **France only**. Do not adapt them with departments and regions from the language country, just translate existing values.
> - Use comments with parsimony and write them in english only.

> [!IMPORTANT]
> If a static translation is missing, a fallback value from default locale (english) will be displayed instead. It is also the case for blogs or tutorials articles.

## 6. Refresh route comments

Run the following command to update route comments above controller actions:

```bash
$ bundle exec chusaku
```

For example, after running this, you will see:

```ruby
# @route GET /it/merchants/:id {locale: "it"} (merchant_it)
def show
  # ...
end
```

## 7. Add related RSpec request specs (recommended)

Run the test suite with `$ bin/rspec` to test the new routes and identify potential missing translations keys.

---

## Useful references

- `config/locales/<locale>/*.yml` — Static translations files
- `db/yaml/<locale>/*.yml` — YAML static data (similar to database contents)
- Rails I18n Guide: [https://guides.rubyonrails.org/i18n.html](https://guides.rubyonrails.org/i18n.html)

---

If you have any questions or need help, feel free to ask!
