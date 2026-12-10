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
title: "Výjimky"
exportFilename: "11_vyjimky"
titleTemplate: "PVA2 %s by Adam Fišer"
info: |
  ## PVA2 Programování a vývoj aplikací

  Určeno pouze pro výukové účely

  [Repository](https://github.com/OA-PVA2-Syllabus/pva2_prednasky) / [Prezentace](https://oa-pva2-syllabus.github.io/pva2_prednasky/)

  Created by [Adam Fišer](https://github.com/AdamFiser)
---
layout: default
---

#  Obsah

<Toc :columns="2" minDepth="1" maxDepth="1"></Toc>
---

# Výjimky

- **Výjimka** (*exception*) je způsob, jakým Python oznámí, že během běhu programu nastala chyba.
- Vyvolá ji interpret (např. při dělení nulou), nebo náš kód příkazem `raise`.
- Výjimku můžeme **zachytit** blokem `try` / `except` a zareagovat na ni.
- Nezachycená výjimka **ukončí program** a vypíše chybové hlášení – *traceback*.

---

# Jak vypadá výjimka?

- Spustíme program `obchod.py`, který počítá cenu za kus:

```python
cena = 1200
pocet = 0
print(cena / pocet)
```

- Python vyvolá výjimku `ZeroDivisionError` a program skončí:

```text {5}{lines:false}
Traceback (most recent call last):
  File "obchod.py", line 3, in <module>
    print(cena / pocet)
          ~~~~~^~~~~~~
ZeroDivisionError: division by zero
```

- Značky `~~~~~^~~~~~~` ukazují přesné místo chyby na řádku (Python 3.11 a novější)

---
layout: two-cols-header
---

# Jak číst traceback?

Chyba nastala ve funkci, kterou zavolala jiná funkce (`uctenka.py`):

::left::

```python
def cenaZaKus(cena: float, pocet: int) -> float:
    return cena / pocet

def vypisUctenku(cena: float, pocet: int) -> None:
    print("Cena za kus:", cenaZaKus(cena, pocet))

vypisUctenku(1200, 0)
```

::right::

```text {all|11|8-10|2-7|all}{lines:false}
Traceback (most recent call last):
  File "uctenka.py", line 7, in <module>
    vypisUctenku(1200, 0)
    ~~~~~~~~~~~~^^^^^^^^^
  File "uctenka.py", line 5, in vypisUctenku
    print("Cena za kus:", cenaZaKus(cena, pocet))
                          ~~~~~~~~~^^^^^^^^^^^^^
  File "uctenka.py", line 2, in cenaZaKus
    return cena / pocet
           ~~~~~^~~~~~~
ZeroDivisionError: division by zero
```

---

# Postup čtení tracebacku

- Traceback se čte **odspodu** – nejnovější volání je dole (*most recent call last*)

1. **Poslední řádek** – typ výjimky a zpráva
    - `ZeroDivisionError: division by zero` → dělíme nulou
2. **Poslední `File`** – kde přesně chyba nastala
    - soubor `uctenka.py`, řádek 2, funkce `cenaZaKus`
3. **Řádky výše** – kdo funkci zavolal
    - řádek 5 ve funkci `vypisUctenku` ← řádek 7 v hlavním programu (`<module>`)

> Chyba se projevila na řádku 2, ale její příčina (nulový počet kusů) je na řádku 7. Traceback ukazuje celou cestu mezi nimi.

- Vede-li traceback do cizího kódu (knihovny), hledej poslední `File` z **vlastního** souboru

---

# SyntaxError ≠ výjimka za běhu

> Ne každou chybu lze zachytit pomocí `try` / `except`

- **SyntaxError** – kód porušuje pravidla jazyka, Python ho vůbec nespustí
    - chybu ve vlastním souboru proto zachytit nelze
- **Výjimka za běhu** – kód je zapsaný správně, chyba nastane až při provádění
    - tu zachytit lze

```python
# SyntaxError – chybí dvojtečka, program se ani nespustí
if True
    print("Ahoj")
```

```python
# Výjimka za běhu – program běží, dokud nenarazí na chybu
print("Ahoj")
print(10 / 0)
```

---

# Nejčastější výjimky

| Výjimka | Kdy nastane | Příklad |
|---|---|---|
| `ZeroDivisionError` | dělení nulou | `10 / 0` |
| `ValueError` | typ je správný, ale hodnota nevhodná | `int("dva")` |
| `TypeError` | operace dostala hodnotu špatného typu | `"5" + 1` |
| `NameError` | jméno (proměnná, funkce) neexistuje | `print(cna)` |
| `IndexError` | index je mimo rozsah seznamu | `[1, 2][5]` |
| `KeyError` | klíč ve slovníku neexistuje | `{"rohlik": 3}["mleko"]` |
| `AttributeError` | objekt nemá daný atribut ani metodu | `"text".push("x")` |
| `FileNotFoundError` | soubor neexistuje | `open("neni.txt")` |
| `ModuleNotFoundError` | modul neexistuje (překlep v `import`) | `import numpi` |

[Seznam všech výjimek v dokumentaci](https://docs.python.org/3/library/exceptions.html)

<style>
td, th { padding-top: 0.2rem; padding-bottom: 0.2rem; }
</style>

---
layout: two-cols-header
---

# Hierarchie výjimek

::left::

```text {*}{lines:false}
BaseException
├── KeyboardInterrupt
├── SystemExit
└── Exception
    ├── ArithmeticError
    │   ├── ZeroDivisionError
    │   └── OverflowError
    ├── LookupError
    │   ├── IndexError
    │   └── KeyError
    ├── ImportError
    │   └── ModuleNotFoundError
    ├── OSError
    │   └── FileNotFoundError
    ├── AttributeError
    ├── NameError
    ├── TypeError
    └── ValueError
```

::right::

- Výjimky tvoří **strom** – každá má svého rodiče
- `except Rodič` zachytí i všechny potomky
    - `except LookupError` zachytí `IndexError` i `KeyError`
    - `except Exception` zachytí téměř vše
- `KeyboardInterrupt` (Ctrl+C) a `SystemExit` (`exit()`) **nejsou** potomky `Exception`
    - záměrně – ukončení programu nemá běžný `except` zachytit

[Celá hierarchie v dokumentaci](https://docs.python.org/3/library/exceptions.html#exception-hierarchy)

---

# Jak zachytit výjimku?

- Kód, který může selhat, dáme do bloku `try`
- Do bloku `except` napíšeme, co se má stát, když nastane **daná** výjimka
- Při výjimce se zbytek bloku `try` přeskočí a pokračuje se blokem `except`
- Program pak **běží dál** – nespadne

```python
try:
    pocet = int(input("Počet kusů: "))
    print("Cena za kus:", 1200 / pocet)
except ZeroDivisionError:
    print("Počet kusů nesmí být nula")

print("Program pokračuje")
```

<v-click>

> Co když uživatel zadá `dva`? `ValueError` nikdo nezachytí a program spadne.

</v-click>

---

# Více výjimek

- Každý blok `except` zachytí jiný typ výjimky

```python {4-7|all}
try:
    pocet = int(input("Počet kusů: "))
    print("Cena za kus:", 1200 / pocet)
except ValueError:
    print("Zadej celé číslo")
except ZeroDivisionError:
    print("Počet kusů nesmí být nula")
```

- Stejná reakce na více výjimek → výjimky zapíšeme jako n-tici do jednoho bloku

```python {4|all}
try:
    pocet = int(input("Počet kusů: "))
    print("Cena za kus:", 1200 / pocet)
except (ValueError, ZeroDivisionError):
    print("Neplatný počet kusů")
```

---
layout: two-cols-header
---

# Na pořadí bloků `except` záleží

- Python prochází bloky `except` **shora dolů** a provede **první**, který sedí
- Rodič zachytí i potomky → konkrétní výjimky patří **nahoru**, obecné **dolů**

::left::

```python
# ❌ Špatně – blok KeyError se nikdy neprovede
cenik = {"rohlik": 3, "chleba": 45}
try:
    print(cenik["mleko"])
except Exception:
    print("Něco se pokazilo")
except KeyError:
    print("Zboží není v ceníku")
```

::right::

```python
# ✅ Správně – od konkrétní po obecnou
cenik = {"rohlik": 3, "chleba": 45}
try:
    print(cenik["mleko"])
except KeyError:
    print("Zboží není v ceníku")
except Exception:
    print("Něco se pokazilo")
```

---
hideInToc: true
---

# Co vypíše? – rodič a potomek

```python
cenik = {"rohlik": 3, "chleba": 45}
try:
    print(cenik["mleko"])
except LookupError:
    print("A")
except KeyError:
    print("B")
```

<v-click>

```text {*}{lines:false}
A
```

`KeyError` je potomkem `LookupError`, první blok ji proto zachytí. Blok `KeyError` se neprovede nikdy.

</v-click>

---

# Objekt výjimky – `as e`

- `as e` uloží zachycenou výjimku do proměnné `e`
- `print(e)` vypíše zprávu výjimky

```python
try:
    pocet = int("dva")
except ValueError as e:
    print("Chyba:", e)
```

- Výstup:

```text {*}{lines:false}
Chyba: invalid literal for int() with base 10: 'dva'
```

> Zpráva výjimky je pro programátora, ne pro uživatele. Uživateli ukaž srozumitelný text, zprávu si zapiš do logu (příští hodina).

---

# Špatná praxe – chytání všeho

- `except Exception` zachytí téměř jakoukoli chybu – **i tu, kterou jsme nečekali**
- Chyba v logice (např. překlep) se schová a program tiše dělá něco jiného

```python
cenik = {"rohlik": 3, "chleba": 45}
try:
    cena = cnik["rohlik"]          # překlep → NameError
except Exception:
    print("Zboží není v ceníku")   # lže – rohlík v ceníku je!
```

<v-click>

> Chytej co nejkonkrétnější výjimku, kterou očekáváš.

```python
try:
    cena = cnik["rohlik"]
except KeyError:
    print("Zboží není v ceníku")
# NameError: name 'cnik' is not defined. Did you mean: 'cenik'?
```

</v-click>

---

# Holé `except:` je ještě horší

- `except:` bez typu výjimky = `except BaseException:`
- Zachytí i `KeyboardInterrupt` (Ctrl+C) a `SystemExit` (`exit()`) → program nejde ukončit

```python {5|all}
while True:
    try:
        pocet = int(input("Počet kusů: "))
        break
    except:
        print("Zadej celé číslo")
```

- Uživatel stiskne Ctrl+C → program vypíše „Zadej celé číslo“ a ptá se dál

<v-click>

- ✅ Správně: `except ValueError:` – Ctrl+C pak program normálně ukončí

</v-click>

---
layout: two-cols-header
---

# `try`, nebo `if`?

- Chybu, kterou snadno ověříme **předem**, řešíme podmínkou `if`
- `try` použijeme tam, kde ověření předem nejde nebo by bylo složité – převod textu na číslo, práce se souborem, síť

::left::

```python
# ✅ if – stačí se zeptat, zda zboží v ceníku je
cenik = {"rohlik": 3, "chleba": 45}
zbozi = input("Zboží: ")

if zbozi in cenik:
    print("Cena:", cenik[zbozi])
else:
    print("Zboží není v ceníku")
```

::right::

```python
# ✅ try – zda jde text převést na číslo,
#    nejjednodušeji zjistíme pokusem
vstup = input("Počet kusů: ")

try:
    pocet = int(vstup)
except ValueError:
    print("Zadej celé číslo")
```

<v-click>

> `"-5".isdigit()` vrátí `False`, `"²".isdigit()` vrátí `True` – ruční kontrola textu je plná pastí.

</v-click>

---
layout: two-cols-header
---

# Blok `else` a `finally`

::left::

```python
try:
    pocet = int(input("Počet kusů: "))
except ValueError:
    print("Neplatný počet kusů")
else:
    print("Cena celkem:", pocet * 25)
finally:
    print("Děkujeme za nákup")
```

| Situace | Provede se |
|---|---|
| bez výjimky | `try` → `else` → `finally` |
| zachycená výjimka | `try` → `except` → `finally` |
| nezachycená výjimka | `try` → `finally` → pád |

::right::

- `else` – provede se, jen když v `try` **nenastala** výjimka
    - kód v `else` není chráněný blokem `try`, jeho chyby proto omylem nezachytíme
- `finally` – provede se **vždy**
    - i když výjimku nikdo nezachytí nebo funkce skončí příkazem `return`
    - typicky úklid – kód, který musí proběhnout vždy (rozloučení, uvolnění prostředků)
    - soubory se v praxi zavírají příkazem `with`, který úklid zařídí sám

---
hideInToc: true
---

# Co vypíše? – průchod bloky

```python
try:
    print("A")
    pocet = int("2.5")
    print("B")
except ValueError:
    print("C")
else:
    print("D")
finally:
    print("E")
print("F")
```

<v-click>

```text {*}{lines:false}
A
C
E
F
```

`int("2.5")` selže, zbytek `try` (`B`) se přeskočí. `else` (`D`) se neprovede, protože výjimka nastala.

</v-click>

---
hideInToc: true
---

# Co vypíše? – `finally` a `return`

```python
def vydej(sklad: dict[str, int], zbozi: str) -> str:
    try:
        kusy = sklad[zbozi]
    except KeyError:
        return "neznámé"
    else:
        return f"{kusy} ks"
    finally:
        print("kontrola", zbozi)

print(vydej({"rohlik": 5}, "rohlik"))
print(vydej({"rohlik": 5}, "mleko"))
```

<v-click>

```text {*}{lines:false}
kontrola rohlik
5 ks
kontrola mleko
neznámé
```

`finally` proběhne ještě **před** opuštěním funkce – i když blok skončil příkazem `return`.

</v-click>

---

# Vyvolání výjimky – `raise`

- `raise` vyvolá výjimku – funkce okamžitě skončí (jako `return`, ale chybou)
- Proč ne `print`? Funkce neví, jak má program na chybu reagovat – rozhodne volající
- Volíme **konkrétní** typ: `ValueError` pro nevhodnou hodnotu, `TypeError` pro špatný typ
    - nikdy obecné `raise Exception(...)` – nešlo by ji zachytit konkrétně

```python
def zlevni(cena: float, sleva: int) -> float:
    if sleva < 0 or sleva > 100:
        raise ValueError(f"Sleva musí být 0–100 %, zadáno: {sleva}")
    return cena * (100 - sleva) / 100
```

<v-click>

```python
try:
    print(zlevni(1000, 150))
except ValueError as e:
    print("Chyba:", e)   # Chyba: Sleva musí být 0–100 %, zadáno: 150
```

</v-click>

---

# Přeposlání výjimky – holé `raise`

- V `except` můžeme výjimku zpracovat **jen částečně** a poslat ji dál
- Holé `raise` vyvolá znovu **tutéž** výjimku i s původním tracebackem

```python {5-6|8-11|all}
def cenaZbozi(cenik: dict[str, float], zbozi: str) -> float:
    try:
        return cenik[zbozi]
    except KeyError:
        print(f"Zboží '{zbozi}' v ceníku chybí")   # záznam chyby
        raise                                      # rozhodne volající

try:
    cenaZbozi({"rohlik": 3}, "mleko")
except KeyError:
    print("Objednávku nelze dokončit")
```

- Výstup:

```text {*}{lines:false}
Zboží 'mleko' v ceníku chybí
Objednávku nelze dokončit
```

> `print` tu zastupuje záznam do logu – příští hodinu ho nahradí `logging.exception(...)`.

---

# Opakované zadání vstupu

- Spojení `while True` a `try` – ptáme se, dokud uživatel nezadá platnou hodnotu
- `return` ukončí funkci, a tím i nekonečnou smyčku

```python
def nactiCeleCislo(vyzva: str) -> int:
    while True:
        try:
            return int(input(vyzva))
        except ValueError:
            print("Nebylo zadáno celé číslo!")

pocet = nactiCeleCislo("Počet kusů: ")
print("Objednáno kusů:", pocet)
```

```text {*}{lines:false}
Počet kusů: dva
Nebylo zadáno celé číslo!
Počet kusů: 3
Objednáno kusů: 3
```

<v-click>

> Funkce přijme i `0` nebo `-5`. Jak zajistit, aby vrátila jen **kladný** počet?

</v-click>

---
hideInToc: true
---

# Opakované zadání – jen kladný počet

- `try` hlídá převod na číslo, `else` kontroluje hodnotu
- Kontrola v `else` není chráněná blokem `try` – chyby v ní omylem nezachytíme

```python {7-10|all}
def nactiPocetKusu(vyzva: str) -> int:
    while True:
        try:
            pocet = int(input(vyzva))
        except ValueError:
            print("Nebylo zadáno celé číslo!")
        else:
            if pocet > 0:
                return pocet
            print("Počet kusů musí být kladný!")
```

```text {*}{lines:false}
Počet kusů: dva
Nebylo zadáno celé číslo!
Počet kusů: -5
Počet kusů musí být kladný!
Počet kusů: 3
```

---

# Shrnutí

- Traceback čti **odspodu**: typ chyby → místo chyby → cesta volání
- Chytej **konkrétní** výjimky – ne `Exception` a nikdy holé `except:`
- Konkrétní bloky `except` patří **nad** obecné
- Co jde snadno ověřit předem, řeš `if`, `try` tam, kde ověřit předem nejde
- Do `try` dávej jen kód, který může selhat, navazující kód do `else`
- `finally` slouží k úklidu – provede se vždy
- Funkce při nevhodném vstupu vyvolá konkrétní výjimku přes `raise`, nevypisuje `print`

---
src: '../../pages/thanku.md'
---
