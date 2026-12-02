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
title: "Vkládání dat z formuláře"
exportFilename: "26_DB_insert"
titleTemplate: "PVA4 %s by Adam Fišer"
info: |
  ## PVA4 Programování a vývoj aplikací

  Určeno pouze pro výukové účely

  [Repository](https://github.com/OA-PVA4-Syllabus/pva4_prednasky) / [Prezentace](https://oa-pva4-syllabus.github.io/pva4_prednasky/)

  Created by [Adam Fišer](https://github.com/AdamFiser)
---
layout: default
---

#  Obsah

<Toc :columns="2" minDepth="1" maxDepth="1"></Toc>

---

# Cíle hodiny

Postavíme **registraci uživatele**: formulář, kontrola dat a uložení do databáze.

- spojit knihovny `formular.php` (přednáška Formuláře) a `databaze.php` (přednáška PHP a databáze),
- ověřit vstup na serveru a chyby vrátit do formuláře,
- vložit záznam dotazem `INSERT` s parametry,
- ohlídat **duplicitní e-mail** bez zbytečného `SELECT`,
- vložit **související data** (roli uživatele) v jedné **transakci**,
- pochopit, proč se vstup **ověřuje, ale neupravuje**.

---

# Struktura projektu

```text
/registrace
    config.php        přihlašovací údaje k databázi (v .gitignore)
    formular.php      knihovna z přednášky Formuláře
    databaze.php      knihovna z přednášky PHP a databáze
    funkce.php        funkce této aplikace: vlozUzivatele()
    common.php        načte knihovny a připojí se k databázi
    registrace.php    formulář i jeho zpracování
    dekujeme.php      stránka po úspěšné registraci
```

```php
<?php
// common.php – načte každá stránka
declare(strict_types=1);
require __DIR__ . '/formular.php';
require __DIR__ . '/databaze.php';
require __DIR__ . '/funkce.php';

$config = require __DIR__ . '/config.php';
$db = pripojDatabazi($config);
```

---

# Tabulky

```sql
-- tabulka uzivatele z přednášky PHP a databáze
CREATE TABLE uzivatele (
    id INT AUTO_INCREMENT PRIMARY KEY,
    jmeno VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    vek INT NULL,
    kredit INT NOT NULL DEFAULT 0
);

-- každý uživatel dostane při registraci roli
CREATE TABLE role_uzivatele (
    id INT AUTO_INCREMENT PRIMARY KEY,
    uzivatel_id INT NOT NULL,
    role VARCHAR(20) NOT NULL,
    FOREIGN KEY (uzivatel_id) REFERENCES uzivatele (id) ON DELETE CASCADE
);
```

- Délky sloupců (`50`, `100`) určují, kolik znaků smí mít vstup. Kontrola v PHP musí sedět s tabulkou.
- `UNIQUE` u e-mailu hlídá duplicity přímo v databázi.

---

# Postup zpracování

```mermaid {scale: 0.6}
flowchart LR
    A[Požadavek] --> B{POST?}
    B -->|ne| F[Formulář]
    B -->|ano| C{Token OK?}
    C -->|ne| X[403]
    C -->|ano| D{Data OK?}
    D -->|ne| F2[Formulář s chybami]
    D -->|ano| E{INSERT OK?}
    E -->|duplicita| F2
    E -->|ano| R[303 dekujeme.php]
```

- Zpracování je na začátku souboru, před výstupem (kvůli `session_start()` a přesměrování).
- Po úspěchu vždy přesměrovat (Post/Redirect/Get). F5 pak registraci neodešle podruhé.

---
zoom: 0.85
---

# Ověřit, neupravovat

Ve starých návodech najdete funkci, která vstup „ošetří“ úpravou:

```php
function osetriVstup(string $data, int $maxDelka = 255): string {   // takto ne
    $data = trim($data);
    $data = stripslashes($data);              // C:\temp → C:temp
    $data = htmlspecialchars($data);          // Tom & Jerry → Tom &amp; Jerry v databázi
    $data = strip_tags($data);                // Mám tě <3 rád → Mám tě
    return substr($data, 0, $maxDelka);       // může rozříznout znak Š v půlce
}
```

- Data se potichu změní nebo zkrátí. Rozříznutý znak je neplatné UTF-8 a databáze ho odmítne.
- Každé riziko má vlastní obranu na správném místě:

| Kde | Riziko | Obrana |
|-----|--------|--------|
| vstup | chybějící, dlouhá nebo nesmyslná data | **ověření** a chyba uživateli (`formular.php`) |
| SQL | SQL injection | **parametry** `:nazev` (`databaze.php`) |
| HTML | XSS | **`escapuj()`** až při výpisu |

---

# Načtení a kontrola dat

```php
$jmeno = nactiText($_POST, 'jmeno');
$email = nactiText($_POST, 'email');
$vekText = nactiText($_POST, 'vek');            // pro vrácení do formuláře
$vek = nactiCislo($_POST, 'vek', 15, 120);      // int, nebo null

$chyby = array_filter([
    'jmeno' => overText($jmeno, 'jméno', 50),
    'email' => overText($email, 'e-mail', 100) ?? overEmail($email),
    'vek' => $vekText !== '' && $vek === null ? 'Zadejte věk od 15 do 120.' : null,
]);
```

- Funkce z knihovny `formular.php`: vrací text chyby, nebo `null`. `array_filter()` nechá jen chyby.
- `??` spustí `overEmail()`, jen když délka prošla.
- Věk je nepovinný. Prázdné pole projde a do databáze se uloží `NULL`, nesmyslné číslo je chyba.

---

# Vložení a duplicitní e-mail

```php
if ($chyby === []) {
    try {
        proved($db, 'INSERT INTO uzivatele (jmeno, email, vek) VALUES (:jmeno, :email, :vek)',
            ['jmeno' => $jmeno, 'email' => $email, 'vek' => $vek]);
        presmeruj('dekujeme.php');                 // 303, F5 neodešle znovu
    } catch (PDOException $e) {
        if ($e->errorInfo[1] !== 1062) {
            throw $e;                              // jiná chyba: neumíme vyřešit
        }
        $chyby['email'] = 'Tento e-mail už je zaregistrovaný.';
    }
}
```

- Hodnoty jdou do SQL **jen přes parametry**, nic se neescapuje ručně.
- Duplicitu pozná databáze (`UNIQUE`, kód `1062`). Kontrola `SELECT` předem by nestačila: mezi ní a `INSERT` se může registrovat někdo jiný.
- `$vek` může být `null`, PDO z něj udělá `NULL`.

---

# Vložení souvisejících dat

- Nový uživatel potřebuje i záznam v `role_uzivatele`. K tomu je třeba **id nového řádku**: `lastInsertId()`.
- Oba `INSERT` patří do **transakce**. Když selže druhý, nesmí zůstat uživatel bez role.

```php
// funkce.php – vloží uživatele i s rolí, vrátí jeho id
function vlozUzivatele(PDO $db, string $jmeno, string $email, ?int $vek): int {
    $db->beginTransaction();
    try {
        proved($db, 'INSERT INTO uzivatele (jmeno, email, vek) VALUES (:jmeno, :email, :vek)',
            ['jmeno' => $jmeno, 'email' => $email, 'vek' => $vek]);
        $id = (int) $db->lastInsertId();

        proved($db, 'INSERT INTO role_uzivatele (uzivatel_id, role) VALUES (:uzivatelId, :role)',
            ['uzivatelId' => $id, 'role' => 'student']);

        $db->commit();
        return $id;
    } catch (Throwable $e) {
        $db->rollBack();                // uživatel bez role nevznikne
        throw $e;
    }
}
```

---

# Celý příklad: registrace (1/3)

```php
<?php
// registrace.php
declare(strict_types=1);
require __DIR__ . '/common.php';
session_start();

$chyby = [];
$jmeno = nactiText($_POST, 'jmeno');
$email = nactiText($_POST, 'email');
$vekText = nactiText($_POST, 'vek');            // pro vrácení do formuláře
$vek = nactiCislo($_POST, 'vek', 15, 120);

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!overCsrfToken($_POST)) {
        http_response_code(403);
        exit('Neplatný token. Načtěte stránku a odešlete formulář znovu.');
    }
```

- Hodnoty se načtou vždy, při prvním načtení (GET) jsou prázdné. Formulář je tak umí vrátit.

---
hideInToc: true
---

# Celý příklad: registrace (2/3)

```php {*}{startLine:19}
    $chyby = array_filter([
        'jmeno' => overText($jmeno, 'jméno', 50),
        'email' => overText($email, 'e-mail', 100) ?? overEmail($email),
        'vek' => $vekText !== '' && $vek === null ? 'Zadejte věk od 15 do 120.' : null,
    ]);

    if ($chyby === []) {
        try {
            vlozUzivatele($db, $jmeno, $email, $vek);
            presmeruj('dekujeme.php');
        } catch (PDOException $e) {
            if ($e->errorInfo[1] !== 1062) {
                throw $e;                       // jiná chyba: neumíme vyřešit
            }
            $chyby['email'] = 'Tento e-mail už je zaregistrovaný.';
        }
    }
}
```

- Duplicita vyhodí výjimku už u prvního `INSERT` ve `vlozUzivatele()`. Transakce se vrátí a chyba se ukáže u pole e-mail.

---
hideInToc: true
---

# Celý příklad: registrace (3/3)

```php {*}{startLine:38}
echo '
    <form action="registrace.php" method="post">
        <input type="hidden" name="csrfToken" value="' . csrfToken() . '">

        <label>Jméno: <input type="text" name="jmeno" maxlength="50" required
            value="' . escapuj($jmeno) . '"></label> ' . escapuj($chyby['jmeno'] ?? '') . '

        <label>E-mail: <input type="email" name="email" maxlength="100" required
            value="' . escapuj($email) . '"></label> ' . escapuj($chyby['email'] ?? '') . '

        <label>Věk: <input type="number" name="vek" min="15" max="120"
            value="' . escapuj($vekText) . '"></label> ' . escapuj($chyby['vek'] ?? '') . '

        <button type="submit">Registrovat</button>
    </form>
';
```

- `maxlength`, `min` a `max` sedí s kontrolou na serveru. V prohlížeči jen pomáhají, ochranu dělá server.

---

# Bezpečnost vkládání dat

- Vstup **ověřit** na serveru (typ, délka podle sloupce, formát). Data neupravovat.
- Do SQL hodnoty **jen přes parametry**, žádné `mysqli_real_escape_string()` ani skládání řetězců.
- Unikátnost hlídá databáze (`UNIQUE`), PHP jen přeloží chybu `1062` na srozumitelnou hlášku.
- Související záznamy vkládat v **transakci**.
- Formulář měnící data jen metodou **POST** s **CSRF tokenem**, po úspěchu přesměrovat (PRG).
- Při výpisu vždy `escapuj()`, i u hodnot vrácených do formuláře.
- Neznámé chyby databáze nechytat a neukazovat. Na produkci jdou do logu (`display_errors = Off`).
- Hesla ukládat jen jako `password_hash()` (přednáška Řízení bezpečnosti).

---

# Shrnutí

- Registrace = `formular.php` (načtení a kontrola) + `databaze.php` (parametry) + `escapuj()` (výpis).
- `INSERT` s parametry: `proved($db, 'INSERT ... VALUES (:jmeno, :email)', ['jmeno' => $jmeno, 'email' => $email])`.
- Id nového řádku: `(int) $db->lastInsertId()`.
- Duplicitní hodnota: `PDOException` s `$e->errorInfo[1] === 1062`.
- Více souvisejících `INSERT`: `beginTransaction()`, `commit()`, při chybě `rollBack()`.
- Po úspěchu `presmeruj()` s kódem 303, při chybě znovu formulář s hodnotami a hláškami.

---
src: '../../pages/thanku.md'
---
