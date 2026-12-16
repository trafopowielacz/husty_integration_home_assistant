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

## Tłumaczenia

Teksty integracji (konfiguracja, opcje i nazwy encji) znajdują się w katalogu `custom_components/husty/translations/`, po jednym pliku na język. Home Assistant używa pliku zgodnego z językiem systemu, a gdy go brakuje, pliku `en.json`.

Aby dodać nowy język:

1. Skopiuj `translations/en.json` do pliku z kodem języka, np. `translations/de.json`.
2. Przetłumacz wartości. Nie zmieniaj kluczy.
3. Uruchom ponownie Home Assistant i sprawdź nazwy encji.

Nowa encja potrzebuje `translation_key` w swoim opisie oraz nazwy w sekcji `entity` pliku `strings.json` i każdego pliku w `translations/`. Plik `strings.json` musi być identyczny z `translations/en.json`.
