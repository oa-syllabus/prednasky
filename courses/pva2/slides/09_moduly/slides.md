---
#== Layout
theme: default
background: https://cover.sli.dev # https://unsplash.com/collections/94734566/slidev
transition: slide-left #https://sli.dev/guide/animations#slide-transitions
mdc: true # https://sli.dev/guide/syntax#mdc-syntax
selectable: false
codeCopy: false
download: true
hideInToc: true

#== Code Highlighter
highlighter: shiki
lineNumbers: true

#== Drawings https://sli.dev/guide/drawing
drawings:
  persist: false

#== Export Configuration
# use export CLI options in camelCase format https://sli.dev/guide/exporting.html
export:
  format: pdf
  timeout: 30000
  dark: false
  withClicks: false

#== Slide Info
src: '../../pages/index.md'
title: "Moduly"
exportFilename: "Moduly"
titleTemplate: "PVA2 %s by Adam Fišer"
info: |
  ## PVA2 Programování a vývoj aplikací

  Určeno pouze pro výukové účely

  [Repository](https://github.com/OA-PVA2-Syllabus/pva2_prednasky) / [Prezentace](https://oa-pva2-syllabus.github.io/pva2_prednasky/)

  Created by [Adam Fišer](https://github.com/AdamFiser)
---
layout: default
---

# Obsah

<Toc :columns="2" minDepth="1" maxDepth="1"></Toc>

---

# Moduly

- Modul je **soubor s příponou `.py`**, který obsahuje funkce, třídy, proměnné a konstanty.
- Moduly používáme k rozdělení programu do logických celků. Kód je přehlednější a dá se znovu použít.
- Obsah jiného modulu zpřístupníme příkazem `import`, obvykle na začátku souboru.
- Python má bohatou **standardní knihovnu** modulů (`math`, `random`, `datetime` …). Ty stačí jen importovat.
- Modul se při prvním importu načte a spustí **jednou**. Další importy už použijí načtenou verzi.

Celou přednáškou nás provází příklad z přednášky Funkce: **výpočet ceny objednávky v e-shopu**.

---
layout: two-cols-header
---

# Import modulu

- Po `import math` voláme obsah modulu přes tečku: `math.nazev`.

::left::

## Funkce a konstanty modulu

```python
import math

def obvodKruhu(polomer: float) -> float:
    return 2 * math.pi * polomer

print(math.sqrt(16))     # 4.0
print(obvodKruhu(1.5))   # 9.42477796076938
```

::right::

## Více modulů

```python
# Doporučeno: každý modul na vlastním řádku
import math
import random
```

```python
# Funguje, ale PEP 8 to nedoporučuje
import math, random
```

---

# Import vybraných jmen - `from`

- `from modul import jmeno` zpřístupní jen vybraná jména.
- Taková jména pak voláme **bez prefixu** `math.` - název se nezkracuje, jen odpadne název modulu.
- Importovat lze cokoli z modulu: funkce, konstanty i třídy.
- Více jmen oddělíme čárkou.

```python
from math import sqrt, pi

def obsahKruhu(polomer: float) -> float:
    return pi * polomer ** 2

print(sqrt(16))         # 4.0
print(obsahKruhu(2))    # 12.566370614359172
```

---

# Proč nepoužívat `import *`

- `from modul import *` naimportuje **všechna** jména z modulu.
- Z kódu pak není poznat, odkud které jméno pochází.
- Hrozí **kolize jmen**: importované jméno tiše přepíše stejně pojmenovanou funkci.
- Příklad: modul `os` má vlastní funkci `open`, která přepíše vestavěnou `open`.

```python
from os import *

soubor = open("objednavka.txt", "w")
# TypeError: 'str' object cannot be interpreted as an integer
```

- **Pravidlo:** importuj modul (`import os`) nebo konkrétní jména (`from os import getcwd`).

---

# Alias - `as`

- Alias je jiné jméno pro modul nebo importovanou funkci.
- Používá se pro zkrácení dlouhého názvu nebo pro vyřešení kolize jmen.

```python
import statistics as stat

def prumernaCena(ceny: list[float]) -> float:
    return stat.mean(ceny)

print(prumernaCena([250, 690, 180]))   # 373.3333333333333
```

## Alias pro funkci

```python
from math import sqrt as odmocnina

print(odmocnina(16))   # 4.0
```

---

# Užitečné moduly standardní knihovny

| Modul | K čemu slouží | Příklad |
|---|---|---|
| `math` | matematické funkce a konstanty | `math.sqrt(16)`, `math.pi` |
| `random` | náhodná čísla a výběr | `random.randint(1, 6)`, `random.choice(seznam)` |
| `statistics` | průměr, medián | `statistics.mean([1, 2, 3])` |
| `datetime` | datum a čas | `datetime.date.today()` |
| `os` | práce se soubory a složkami | `os.getcwd()` |
| `sys` | informace o interpretu | `sys.version`, `sys.path` |

<p class="text-sm opacity-70">Přehled všech modulů: <a href="https://docs.python.org/3/library/">docs.python.org/3/library</a></p>

---
layout: two-cols-header
---

# Vlastní modul

- Vlastní modul je obyčejný soubor `.py`. Název souboru (bez `.py`) je název modulu.
- Oba soubory musí ležet **ve stejné složce**.

::left::

## `eshop.py` - modul

```python
SAZBA_DPH: float = 0.21

def cenaVcetneDph(cena: float,
                  sazbaDph: float = SAZBA_DPH) -> float:
    return round(cena * (1 + sazbaDph), 2)

def jeSkladem(pocetKusu: int) -> bool:
    return pocetKusu > 0
```

::right::

## `hlavni.py` - použití

```python
import eshop

print(eshop.cenaVcetneDph(250))     # 302.5
print(eshop.jeSkladem(0))           # False
print(eshop.SAZBA_DPH)              # 0.21
```

```python
from eshop import cenaVcetneDph

print(cenaVcetneDph(250, 0.12))     # 280.0
```

---

# Kde Python moduly hledá

- Python prochází složky v seznamu `sys.path` **v tomto pořadí**:
  1. složka **spouštěného skriptu** (ne nutně aktuální složka terminálu),
  2. složky z proměnné prostředí `PYTHONPATH`,
  3. standardní knihovna,
  4. `site-packages` - knihovny nainstalované přes `pip`.
- Použije se **první** nalezený modul daného jména.

```python
import sys

for slozka in sys.path:
    print(slozka)
```

- Když modul nenajde nikde:

```text
ModuleNotFoundError: No module named 'eshop'
```

---

# Pozor na název souboru

- Soubor pojmenovaný stejně jako modul standardní knihovny ho **zastíní**.
- Typická chyba: soubor `random.py` s cvičením na náhodná čísla.

```python
# random.py
import random              # naimportuje sám sebe, ne standardní modul

print(random.randint(1, 6))
```

```text
AttributeError: module 'random' has no attribute 'randint' (consider renaming
'...\random.py' since it has the same name as the standard library module ...)
```

- Starší verze Pythonu hlásí: `partially initialized module 'random' has no attribute 'randint'`.
- **Řešení:** soubor přejmenuj (např. `hodKostkou.py`) a smaž vzniklou složku `__pycache__`.
- Nepojmenovávej soubory `math.py`, `random.py`, `datetime.py`, `statistics.py`, `test.py` …

---
layout: two-cols-header
---

# Proměnná `__name__`

- Python každému modulu nastaví proměnnou `__name__`.
- Její hodnota záleží na tom, **jak** byl soubor spuštěn.

::left::

## Přímé spuštění

```python
# eshop.py
print(__name__)
```

```text
> python eshop.py
__main__
```

::right::

## Import

```python
# hlavni.py
import eshop
```

```text
> python hlavni.py
eshop
```

- Při importu obsahuje `__name__` **název modulu**.

---
layout: two-cols-header
---

# Kód modulu se spustí při importu

- Při importu Python provede **celý soubor** modulu - nejen definice funkcí.

::left::

## Problém

```python
# eshop.py
def cenaVcetneDph(cena: float) -> float:
    return round(cena * 1.21, 2)

print(cenaVcetneDph(250))   # zkouška
```

```python
# hlavni.py
import eshop   # vypíše 302.5 - nechceme
```

::right::

## Řešení - `main guard`

```python
# eshop.py
def cenaVcetneDph(cena: float) -> float:
    return round(cena * 1.21, 2)

if __name__ == "__main__":
    print(cenaVcetneDph(250))
```

- `python eshop.py` - `__name__` je `"__main__"`, zkouška proběhne.
- `import eshop` - `__name__` je `"eshop"`, nic se nevypíše.

---

# Funkce `main()`

- `main()` řídí běh programu: načte vstupy, zavolá ostatní funkce a vypíše výsledek.
- Výpočty jsou v samostatných funkcích, které **vracejí hodnotu** a nic nevypisují.
- Pod `main guard` zůstane jediný řádek - volání `main()`.

```python
def nactiCenu() -> float:
    return float(input("Cena bez DPH: "))

def cenaVcetneDph(cena: float) -> float:
    return round(cena * 1.21, 2)

def main() -> None:
    cena = nactiCenu()
    print(f"Cena s DPH: {cenaVcetneDph(cena)} Kč")

if __name__ == "__main__":
    main()
```

- Pořadí v souboru: importy, konstanty, funkce, `main()`, `main guard` na konci.

---
layout: two-cols-header
---

# Program i modul zároveň

- Díky `main()` a `main guard` jde soubor **spustit** i **importovat**.

::left::

## `eshop.py`

```python
SAZBA_DPH: float = 0.21

def cenaVcetneDph(cena: float) -> float:
    return round(cena * (1 + SAZBA_DPH), 2)

def main() -> None:
    cena = float(input("Cena bez DPH: "))
    print(f"Cena s DPH: {cenaVcetneDph(cena)} Kč")

if __name__ == "__main__":
    main()
```

::right::

## Použití

```text
> python eshop.py
Cena bez DPH: 250
Cena s DPH: 302.5 Kč
```

```python
# hlavni.py
from eshop import cenaVcetneDph

print(cenaVcetneDph(1000))   # 1210.0
```

- Import nespustí `main()`, takže se program na nic neptá.
- Funkce bez `input()` a `print()` jde snadno **otestovat**.

---

# Časté chyby

- **Zkušební kód mimo funkce** - spustí se při každém importu. Patří do `main()`.
- **Všechno v `main()`** - `main()` má jen řídit. Výpočty patří do samostatných funkcí.
- **`input()` a `print()` ve výpočetní funkci** - funkci nejde použít jinde ani otestovat.
- **Překlep v `main guard`** - podmínka nikdy neplatí a program nic neudělá:

```python
if __name__ == "main":       # chybí podtržítka
if __name__ == "__main__":   # správně
```

- **Zapomenuté volání** - `if __name__ == "__main__": main` bez závorek funkci nezavolá.

---

# Dokumentace modulu

- Docstring na **prvním řádku** souboru popisuje celý modul.
- Docstring funkce popisuje funkci.
- `help(modul)` zobrazí dokumentaci, `dir(modul)` vypíše jména v modulu.

```python
"""Výpočty cen pro e-shop."""

SAZBA_DPH: float = 0.21

def cenaVcetneDph(cena: float, sazbaDph: float = SAZBA_DPH) -> float:
    """Vrátí cenu včetně DPH zaokrouhlenou na haléře."""
    return round(cena * (1 + sazbaDph), 2)
```

```python
import eshop

help(eshop)       # vypíše docstringy modulu i funkcí
print(dir(eshop)) # ['SAZBA_DPH', ..., 'cenaVcetneDph']
```

---
layout: two-cols-header
---

# Balíček

- Balíček je **složka s moduly**. Pomáhá uspořádat větší projekt.
- Soubor `__init__.py` označuje složku jako balíček. Může být prázdný.

::left::

## Struktura

```text
projekt/
├── hlavni.py
└── eshop/
    ├── __init__.py
    ├── ceny.py
    └── sklad.py
```

- Složku `__pycache__` vytváří Python sám. Obsahuje přeložené moduly pro rychlejší načtení. Do gitu nepatří.

::right::

## Import z balíčku

```python
# hlavni.py
from eshop import ceny
from eshop.sklad import jeSkladem

print(ceny.cenaVcetneDph(250))   # 302.5
print(jeSkladem(3))              # True
```

---

# Shrnutí

| Zápis | Použití |
|---|---|
| `import math` | celý modul, voláme `math.sqrt()` |
| `from math import sqrt, pi` | vybraná jména, voláme `sqrt()` |
| `import statistics as stat` | alias modulu |
| `from math import sqrt as odmocnina` | alias funkce |
| `from math import *` | **nepoužívat** |

- Vlastní modul = soubor `.py` ve stejné složce. Nepojmenovávej ho jako modul standardní knihovny.
- Funkce v modulech mají **typové anotace** parametrů i návratové hodnoty.
- Zkušební kód v modulu patří do funkce `main()`, kterou volá `if __name__ == "__main__":`.

---
src: '../../pages/thanku.md'
---
