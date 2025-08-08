# Bezpieczeństwo

## Weryfikacja RSA
Program wykorzystuje podpisy RSA:
- Klucz publiczny jest wbudowany w kod programu
- Podpis (`premium.sig`) jest tworzony przez autora przy użyciu klucza prywatnego

## Prywatność
- Program nie wysyła żadnych danych na zewnętrzne serwery
- Wszystkie operacje wykonywane są lokalnie

## Integralność
- Kod premium i podpis muszą być zgodne
- Brak możliwości obejścia mechanizmu bez znajomości klucza prywatnego