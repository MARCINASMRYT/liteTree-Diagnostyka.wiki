# Tryb Premium

Tryb Premium umożliwia:
- Włączanie lub wyłączanie zapisu wyników do pliku TXT
- Zapisywanie ustawień w `config.json`

## Jak odblokować Premium
1. Otrzymaj kod premium oraz plik `premium.sig` od autora
2. Uruchom program i wybierz "Odblokuj wersję Premium"
3. Wprowadź kod premium
4. Program zweryfikuje podpis RSA i zapisze odblokowanie

## Mechanizm bezpieczeństwa
- Publiczny klucz RSA jest wbudowany w kod
- Weryfikacja odbywa się lokalnie
- Bez prawidłowego podpisu plik `config.json` nie zostanie utworzony