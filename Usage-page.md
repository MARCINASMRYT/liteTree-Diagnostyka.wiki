
---

## **3. Usage.md/page**
```markdown
# Użycie

Po uruchomieniu programu zobaczysz menu:

1. Uruchom diagnostykę  
   - Rozpoczyna skanowanie systemu
   - Wyniki są wyświetlane w konsoli
   - W trybie Premium mogą być zapisane do pliku TXT (stokowo są)

2. Tryb Premium / Odblokuj Premium  
   - Pozwala wprowadzić kod premium
   - Weryfikuje podpis RSA

3. Wyjście  
   - Kończy działanie programu

## Przebieg skanowania
Program wykonuje:
- `ver` – wersja systemu
- `wmic os get caption` – pełna nazwa systemu
- `pnputil /enum-drivers` – lista sterowników
- `sfc /scannow` – weryfikacja integralności plików

Wyniki mogą być zapisane do `diagnostyka_wynik.txt` (jeżeli opcja jest włączona lub nie).