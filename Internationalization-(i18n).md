This documentation provides explanation to add or update a locale.  
Currently, the project supports **English** (default), **French** and **Spanish**. Pull requests are welcome to add support for more languages! 

#### 1. Add the language to the list of allowed locales

Edit the `config/application.rb` file and add the new locale code to `available_locales` (in this case italian):

```ruby
# config/application.rb
config.i18n.available_locales = %i[fr en es it]
```

#### 2. Duplicate the base locale folders

Copy the existing locale folders and rename them with the new language code:

- From `config/locales/en` to `config/locales/it`
- From `db/yaml/en` to `db/yaml/it`

#### 3. Rename all translation files in the new folders

Update the filenames to use the new locale suffix:

- `config/locales/it/application.en.yml` -> `config/locales/it/application.it.yml`
- `db/yaml/it/application.en.yml` -> `db/yaml/it/application.it.yml`

#### 4. Update the locale key inside each YAML file

At the top of each YAML file, replace the locale code with the new one:

```yaml
# config/locales/it/application.it.yml
it:
  hello: Ciao !
  # ... other translation keys
```

#### 5. Translate the values only

**Do not change the translation keys!** Only translate the values to the new language. Also do not touch of interpolated variables on strings values !

```yaml
en:
  added_on: Added %{date} ago
  updated_on: Updated %{date} ago

it:
  added_on: Aggiunto %{date} fa
  updated_on: Aggiornato %{date} fa
```

#### 6. Add a new SVG flag

Add a SVG flag representing the new language to:

```
app/assets/images/languages
```

#### 7. Translate route URLs (optional)

If you want localized routes, translate route URLs by adding a file:

```
config/locales/it/routes.it.yml
```

#### 8. Refresh route comments

Run the following command to update route comments above controller actions:

```bash
$ bundle exec chusaku
```

For example, after running this, you will see:

```ruby
# @route GET /it/commerciantes/:id {locale: "it"} (merchant_it)
def show
  # ...
end
```

#### 9. Add related RSpec request specs (recommended)

Create or update requests specs in:

```
spec/requests
```

to test the new language routes and translations.

---

## Useful references

- `config/locales/<locale>/*.yml` — Static translations files
- `db/yaml/<locale>/*.yml` — YAML static data (similar to database contents)
- `config/routes/legacy.rb` — Legacy routes already shared to preserve to avoid 404
- `app/assets/images/languages/*.svg` — Language flags
- `spec/requests/*_spec.rb` — Requests specs for testing endpoints status
- `spec/routing/legacy_routing_spec.rb` — Legacy routes testing
- Rails I18n Guide: [https://guides.rubyonrails.org/i18n.html](https://guides.rubyonrails.org/i18n.html)

---

If you have any questions or need help, feel free to ask!
