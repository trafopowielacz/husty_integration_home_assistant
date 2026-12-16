# Współtworzenie projektu

Dziękujemy za zainteresowanie integracją Husty dla Home Assistant.

## Zgłaszanie błędów

Przed utworzeniem zgłoszenia:

1. Sprawdź, czy używasz najnowszej wersji integracji.
2. Sprawdź dzienniki Home Assistanta.
3. Upewnij się, że klucz API jest aktywny.
4. Sprawdź, czy problem nie został już zgłoszony.

Nie publikuj:

- kluczy API,
- haseł,
- tokenów sesji,
- prywatnych adresów,
- pełnych danych diagnostycznych bez ich sprawdzenia.

## Proponowanie zmian

1. Utwórz fork repozytorium.
2. Utwórz osobną gałąź:

```bash
git checkout -b feature/nazwa-zmiany
```

## Translations

The integration's texts (configuration, options and entity names) live in `custom_components/husty/translations/`, one file per language. Home Assistant uses the file that matches its system language and falls back to `en.json`.

To add a language:

1. Copy `translations/en.json` to a file named after the language code, for example `translations/de.json`.
2. Translate the values. Do not change the keys.
3. Restart Home Assistant and check the entity names.

A new entity needs a `translation_key` in its description and a name in the `entity` section of `strings.json` and of every file in `translations/`. `strings.json` must stay identical to `translations/en.json`.
