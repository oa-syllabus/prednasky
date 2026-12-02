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
title: "PHP a databáze"
exportFilename: "25_DB_SQLvsPHP"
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

- pochopit, **jak PHP komunikuje s databázovým serverem**,
- připojit se k databázi přes **PDO** a mít přihlašovací údaje **mimo kód**,
- načíst data dotazem `SELECT` a **bezpečně je vypsat** do stránky,
- měnit data (`INSERT`, `UPDATE`, `DELETE`) a použít **transakci**,
- poznat útok **SQL injection** a bránit se mu **připravenými dotazy** (prepared statements),
- poznat **zastaralý kód** z návodů na internetu.

---

# Jak PHP komunikuje s databází

```mermaid {scale: 0.65}
%%{init: {'sequence': {'mirrorActors': false}}}%%
sequenceDiagram
    participant P as Prohlížeč
    participant W as PHP na web serveru
    participant D as Databázový server
    P->>W: GET /uzivatele.php
    W->>D: připojení (uživatel, heslo)
    W->>D: dotaz SELECT ...
    D-->>W: řádky výsledku
    W-->>P: HTML stránka
```

- Databázový server je samostatný program (v XAMPP MySQL / MariaDB na portu 3306). PHP je jeho **klient**.
- Prohlížeč s databází nikdy nekomunikuje přímo. Dostane jen HTML, které PHP vytvoří.
- Spojení vzniká při každém požadavku znovu a na konci skriptu se samo uzavře.

---

# Možnosti v PHP

| Rozšíření | Databáze | Stav |
|-----------|----------|------|
| `mysql_*` | MySQL | **odstraněno v PHP 7.0** (2015), v návodech se ale objevuje dál |
| `mysqli` | jen MySQL / MariaDB | funkční, procedurální i objektový zápis |
| **PDO** | MySQL, MariaDB, PostgreSQL, SQLite, MS SQL… | **doporučený způsob**, jedno rozhraní pro všechny |

<br>

- Budeme používat **PDO** (PHP Data Objects).
- Při přechodu na jinou databázi se změní jen připojovací řetězec, funkce zůstanou stejné.
- Frameworky (Laravel, Nette, Symfony) mají vlastní nadstavbu, princip připravených dotazů je ale stejný.

---

# PDO je objekt

- Dosud jsme volali funkce: `strlen($text)`. PDO nabízí **objekt**: proměnnou, která má vlastní funkce (**metody**).
- `new` objekt vytvoří, šipka `->` zavolá jeho metodu.

```php
$db = new PDO(...);                // vytvoření objektu = připojení k databázi
$dotaz = $db->prepare($sql);       // metoda objektu $db, vrátí další objekt
$dotaz->execute(['vek' => 18]);   // metoda objektu $dotaz
$radky = $dotaz->fetchAll();       // výsledek jako obyčejné pole
```

- Víc teď nepotřebujeme. Třídy a objekty podrobně probereme v OOP.
- Metody budeme schovávat do vlastních funkcí v knihovně `databaze.php`, stejně jako u formulářů.

---
layout: cover
---

# Připojení k databázi

---

# Příprava databáze

```sql
CREATE DATABASE skola CHARACTER SET utf8mb4 COLLATE utf8mb4_czech_ci;

CREATE TABLE skola.uzivatele (
    id INT AUTO_INCREMENT PRIMARY KEY,
    jmeno VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    vek INT NULL,
    kredit INT NOT NULL DEFAULT 0
);

-- aplikace se nepřipojuje jako root, ale jako uživatel jen s nutnými právy
CREATE USER 'skolaweb'@'localhost' IDENTIFIED BY 'silneHeslo';
GRANT SELECT, INSERT, UPDATE, DELETE ON skola.* TO 'skolaweb'@'localhost';
```

- `utf8mb4` je plné UTF-8 včetně emoji. Starší `utf8` v MySQL ukládá jen 3 bajty na znak.
- **Nejmenší oprávnění**: najde-li útočník chybu, nesmaže tabulky (`DROP`) ani neuvidí jiné databáze.

---
layout: two-cols-header
---

# Přihlašovací údaje mimo kód

- Údaje se liší podle prostředí (doma, ve škole, na produkci) a **nesmí se dostat do repozitáře**.
- Do gitu jde jen vzor `config.example.php` bez hesla, skutečný `config.php` je v `.gitignore`.

::left::

```php
<?php
// config.php – NEPATŘÍ do gitu
return [
    'dsn' => 'mysql:host=localhost;dbname=skola;charset=utf8mb4',
    'uzivatel' => 'skolaweb',
    'heslo' => 'silneHeslo',
];
```

::right::

```bash
# .gitignore
config.php
```

- Hesla ve veřejných repozitářích hledají roboti automaticky. Uniklé heslo je nutné **hned změnit**, smazání z gitu nepomůže.
- Ještě lépe: `config.php` mimo složku webu (`htdocs`), aby nešel stáhnout ani při chybě serveru.

---

# Připojení přes PDO

```php
$db = new PDO(
    'mysql:host=localhost;dbname=skola;charset=utf8mb4',    // DSN: kde je databáze
    'skolaweb',                                             // uživatel
    'silneHeslo',                                           // heslo
    [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,        // chyba = výjimka (výchozí od PHP 8)
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,   // řádek = asociativní pole
        PDO::ATTR_EMULATE_PREPARES => false,                // dotaz připraví databáze, ne PHP
    ]
);
```

- **DSN** (Data Source Name): typ databáze, server, název databáze a kódování. Pro SQLite stačí `sqlite:skola.db`.
- `charset=utf8mb4` nastaví kódování spojení. Bez něj se může rozbít čeština.
- Spojení se uzavře samo na konci skriptu, ručně ho zavírat není potřeba.

---
layout: two-cols-header
---

# Knihovna `databaze.php`

- Stejně jako `formular.php`: funkce v jednom souboru, nic nevypisují, jen vrací hodnotu.
- `common.php` načte knihovny a připojí se. Každá stránka pak vloží jen ten.

::left::

```php
<?php
// databaze.php
declare(strict_types=1);

function pripojDatabazi(array $config): PDO {
    $moznosti = [
        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
        PDO::ATTR_EMULATE_PREPARES => false,
    ];
    return new PDO($config['dsn'], $config['uzivatel'],
        $config['heslo'], $moznosti);
}
```

::right::

```php
<?php
// common.php – načte každá stránka
declare(strict_types=1);
require __DIR__ . '/formular.php';
require __DIR__ . '/databaze.php';

$config = require __DIR__ . '/config.php';
$db = pripojDatabazi($config);
```

---

# Výjimky v kostce

- Když se něco pokazí, PHP **vyhodí výjimku** (exception). Pokud ji nikdo nezachytí, skript skončí hláškou `Fatal error: Uncaught ...` (jako `TypeError` z přednášky Formuláře).
- Blok `try` / `catch` výjimku zachytí a skript může pokračovat.

```php
try {
    $db = pripojDatabazi($config);     // kód, který může selhat
    echo 'Připojeno';                  // při chybě se už nespustí
} catch (PDOException $e) {            // zachytí jen chyby databáze
    echo $e->getMessage();             // text chyby, jen pro vývoj
}
```

- `throw $e;` pošle výjimku dál, když s ní na tomto místě nic rozumného neumíme udělat.
- `Throwable` v `catch` zachytí jakoukoli chybu.

---

# Když se připojení nepovede

```text
Fatal error: Uncaught PDOException: SQLSTATE[HY000] [1045] Access denied for user
'skolaweb'@'localhost' (using password: YES) in C:\xampp\htdocs\skola\databaze.php:11
```

- Hláška prozradí uživatele, server i cestu k souborům. Při vývoji pomáhá, **návštěvník ji vidět nesmí**.
- Na produkci v `php.ini`: `display_errors = Off`, `log_errors = On`. Chyby jdou do logu, ne do stránky.
- Výjimku chytáme jen tam, kde umíme udělat něco rozumného. Třeba ukázat srozumitelnou stránku:

```php
try {
    $db = pripojDatabazi($config);
} catch (PDOException $e) {
    error_log($e->getMessage());       // podrobnosti do logu pro správce
    http_response_code(503);           // 503 = služba je dočasně nedostupná
    exit('Databáze je dočasně nedostupná. Zkuste to prosím později.');
}
```

---
layout: cover
---

# SQL injection

---
hideInToc: true
---

# Útok: SQL injection

Hodnotu od uživatele **vlepíme do SQL** (takto ne):

```php
$hledat = $_GET['hledat'];
$sql = "SELECT jmeno, email FROM uzivatele WHERE jmeno = '$hledat'";
```

<v-click>

Útočník do vyhledávání napíše `' OR '1'='1` a databáze dostane:

```sql
SELECT jmeno, email FROM uzivatele WHERE jmeno = '' OR '1'='1'
```

Podmínka platí pro každý řádek, dotaz vrátí **všechny uživatele** i s e-maily.

</v-click>

<v-click>

- Uvozovka v datech ukončila řetězec a zbytek vstupu se stal **příkazem SQL**.
- Stejně lze obejít přihlášení, číst jiné tabulky (`UNION SELECT`) nebo měnit data.
- Injection patří dlouhodobě mezi nejčastější zranitelnosti webu (OWASP Top 10).

</v-click>

<!--
Ukázat živě: vyhledávání s vlepenou hodnotou, pak stejný vstup s parametrem.
-->

---

# Řešení: připravený dotaz (prepared statement)

1. `prepare()` pošle databázi **šablonu** dotazu. Místo hodnot jsou **pojmenované parametry** `:nazev`.
2. `execute()` pošle **hodnoty zvlášť** v poli `'nazev' => hodnota`, databáze je čte jen jako data.

```php
$dotaz = $db->prepare('SELECT jmeno, email FROM uzivatele WHERE jmeno = :jmeno AND vek >= :vek');
$dotaz->execute(['jmeno' => $hledat, 'vek' => 18]);
$uzivatele = $dotaz->fetchAll();
```

- Klíč pole je název parametru bez dvojtečky, na pořadí klíčů nezáleží.
- Pole musí mít **přesně** parametry z dotazu, chybějící i přebývající klíč = chyba `HY093`.
- V cizím kódu uvidíte i otazníky `?` (hodnoty podle pořadí). My píšeme jen pojmenované.
- Vstup `' OR '1'='1` se teď hledá jako obyčejné jméno, výsledek je prázdný.
- Hodnoty **nikdy nelepit** do SQL řetězce, ani „ošetřené“ přes `addslashes()` nebo `mysqli_real_escape_string()`.

---
layout: cover
---

# Čtení dat

---

# Výsledek dotazu

| Metoda | Vrací | Použití |
|--------|-------|---------|
| `fetchAll()` | pole všech řádků, `[]` když nic | seznam, tabulka |
| `fetch()` | jeden řádek, `false` když nic | detail podle `id` |
| `fetchColumn()` | hodnotu prvního sloupce, `false` když nic | `COUNT(*)`, jedna hodnota |
| `rowCount()` | počet změněných řádků | `UPDATE`, `DELETE` |

```php
$dotaz = $db->prepare('SELECT id, jmeno, vek FROM uzivatele WHERE id = :id');
$dotaz->execute(['id' => 5]);
$uzivatel = $dotaz->fetch();     // ['id' => 5, 'jmeno' => 'Eva', 'vek' => 17]
```

- Klíče pole jsou názvy sloupců (nebo aliasy z `AS`).
- Sloupce `INT` přijdou jako `int`, `NULL` jako `null`, texty a data jako `string`.

---

# Knihovna: čtení dat

- `prepare` + `execute` se opakuje u každého dotazu, proto patří do funkce `proved()`.

```php
// databaze.php (pokračování)
// prepare + execute: vrátí objekt s výsledkem
function proved(PDO $db, string $sql, array $parametry = []): PDOStatement {
    $dotaz = $db->prepare($sql);
    $dotaz->execute($parametry);
    return $dotaz;
}

function vyberRadky(PDO $db, string $sql, array $parametry = []): array {
    return proved($db, $sql, $parametry)->fetchAll();
}

function vyberRadek(PDO $db, string $sql, array $parametry = []): ?array {
    $radek = proved($db, $sql, $parametry)->fetch();
    return $radek === false ? null : $radek;          // null = nenalezeno
}

function vyberHodnotu(PDO $db, string $sql, array $parametry = []): mixed {
    return proved($db, $sql, $parametry)->fetchColumn();
}
```

---
hideInToc: true
---

# Použití knihovny

```php
<?php
declare(strict_types=1);
require __DIR__ . '/common.php';

$dospeli = vyberRadky($db, 'SELECT jmeno, email FROM uzivatele WHERE vek >= :vek',
    ['vek' => 18]);
$pocet = vyberHodnotu($db, 'SELECT COUNT(*) FROM uzivatele');

$id = nactiCislo($_GET, 'id', 1, PHP_INT_MAX);          // z formular.php
$uzivatel = $id === null
    ? null
    : vyberRadek($db, 'SELECT jmeno, kredit FROM uzivatele WHERE id = :id', ['id' => $id]);

if ($uzivatel === null) {
    http_response_code(404);
    exit('Uživatel neexistuje.');
}
```

- Vstup se dál ověřuje knihovnou `formular.php`. Parametr chrání SQL, ne logiku aplikace (záporné `id`, text místo čísla).

---

# Výpis do stránky

- Data v databázi často zadal uživatel (jméno, e-mail…). Při výpisu proto **vždy `escapuj()`** (XSS).
- Neescapovat při ukládání. V databázi mají být data v původní podobě.

```php
$uzivatele = vyberRadky($db, 'SELECT jmeno, email, vek FROM uzivatele ORDER BY jmeno');

if ($uzivatele === []) {
    echo '<p>Zatím žádní uživatelé.</p>';
} else {
    echo '<table>';
    foreach ($uzivatele as $uzivatel) {
        echo '<tr>
            <td>' . escapuj($uzivatel['jmeno']) . '</td>
            <td>' . escapuj($uzivatel['email']) . '</td>
            <td>' . ($uzivatel['vek'] ?? '–') . '</td>
        </tr>';
    }
    echo '</table>';
}
```

- `vek` je `int` nebo `null`. Číslo HTML nerozbije, `escapuj()` navíc bere jen `string`.

---

# Co parametrem nejde: řazení

- Parametr nahradí jen **hodnotu**. Název tabulky, sloupce ani `ASC` / `DESC` parametrem předat nelze.
- Takovou část dotazu vybereme z **povolených možností** v kódu, uživatel posílá jen klíč.

```php
$razeni = [
    'jmeno' => 'jmeno ASC',
    'nejstarsi' => 'vek DESC',
    'kredit' => 'kredit DESC',
];
$klic = nactiVolbu($_GET, 'razeni', array_keys($razeni)) ?? 'jmeno';     // z formular.php

$sql = 'SELECT jmeno, vek, kredit FROM uzivatele ORDER BY ' . $razeni[$klic];
$uzivatele = vyberRadky($db, $sql);
```

- Do SQL se dostane jen text napsaný v kódu, nikdy text od uživatele.
- `?razeni=vek; DROP TABLE uzivatele` neprojde, `nactiVolbu()` vrátí `null` a použije se `'jmeno'`.

---

# Celý příklad: hledání uživatelů (1/2)

```php
<?php
// uzivatele.php
declare(strict_types=1);
require __DIR__ . '/common.php';

$hledat = nactiText($_GET, 'hledat');
$strana = nactiCislo($_GET, 'strana', 1, 1000) ?? 1;
$naStranu = 20;
$vzor = '%' . $hledat . '%';                    // % patří do hodnoty, ne do SQL

$pocet = vyberHodnotu($db, 'SELECT COUNT(*) FROM uzivatele WHERE jmeno LIKE :vzor',
    ['vzor' => $vzor]);

$uzivatele = vyberRadky($db,
    'SELECT jmeno, email, vek FROM uzivatele WHERE jmeno LIKE :vzor
     ORDER BY jmeno LIMIT :limit OFFSET :offset',
    ['vzor' => $vzor, 'limit' => $naStranu, 'offset' => ($strana - 1) * $naStranu]
);
```

- `LIKE '%:vzor%'` nefunguje: parametr v uvozovkách je obyčejný text.
- `LIMIT :limit` funguje jen bez emulace (`ATTR_EMULATE_PREPARES => false`).

---
hideInToc: true
---

# Celý příklad: hledání uživatelů (2/2)

```php {*}{startLine:20}
echo '
    <form action="uzivatele.php" method="get">
        <input type="search" name="hledat" value="' . escapuj($hledat) . '">
        <button>Hledat</button>
    </form>
    <p>Nalezeno: ' . $pocet . '</p>
';

foreach ($uzivatele as $uzivatel) {
    echo '<p>' . escapuj($uzivatel['jmeno']) . ' – ' . escapuj($uzivatel['email']) . '</p>';
}

if ($strana * $naStranu < $pocet) {
    $dalsi = http_build_query(['hledat' => $hledat, 'strana' => $strana + 1]);
    echo '<a href="?' . escapuj($dalsi) . '">Další strana</a>';
}
```

- Hledaný text se vrací do formuláře přes `escapuj()`, stejně jako u formulářů.
- `http_build_query()` sestaví odkaz a zakóduje hodnoty do URL (mezery, `&`, diakritika).

---
layout: cover
---

# Změna dat

---

# `INSERT`, `UPDATE`, `DELETE`

```php
// vložení: id nového řádku vrátí lastInsertId() jako text
proved($db, 'INSERT INTO uzivatele (jmeno, email, vek) VALUES (:jmeno, :email, :vek)',
    ['jmeno' => $jmeno, 'email' => $email, 'vek' => $vek]);
$noveId = (int) $db->lastInsertId();

// úprava: rowCount() = počet změněných řádků
$zmeneno = proved($db, 'UPDATE uzivatele SET vek = :vek WHERE id = :id',
    ['vek' => $vek, 'id' => $id])->rowCount();

// smazání
$smazano = proved($db, 'DELETE FROM uzivatele WHERE id = :id', ['id' => $id])->rowCount();
```

- `UPDATE` a `DELETE` **bez `WHERE`** změní celou tabulku. Před spuštěním vždy zkontrolovat.
- `rowCount()` u `UPDATE` počítá jen skutečně změněné řádky. Zápis stejné hodnoty vrátí `0`.
- Data měnit jen po odeslání formuláře metodou **POST** s **CSRF tokenem** a po úspěchu přesměrovat (PRG). Vše z přednášky Formuláře.

---
hideInToc: true
---

# Duplicitní hodnota

- Unikátnost hlídá databáze (`UNIQUE`). Kontrola `SELECT` předem nestačí: mezi `SELECT` a `INSERT` se může stejný e-mail zaregistrovat z jiného požadavku.
- Porušení `UNIQUE` vyhodí `PDOException`. MySQL kód chyby `1062` znamená *Duplicate entry*.

```php
try {
    proved($db, 'INSERT INTO uzivatele (jmeno, email) VALUES (:jmeno, :email)',
        ['jmeno' => $jmeno, 'email' => $email]);
    presmeruj('dekujeme.php');                       // z formular.php
} catch (PDOException $e) {
    if ($e->errorInfo[1] !== 1062) {
        throw $e;                                    // jiná chyba: pošleme ji dál
    }
    $chyby['email'] = 'Tento e-mail už je zaregistrovaný.';
}
```

- `$e->errorInfo` = `['23000', 1062, "Duplicate entry 'eva@skola.cz' for key 'email'"]`.

---

# Transakce

- Několik dotazů, které musí proběhnout **všechny, nebo žádný**. Převod peněz, objednávka s položkami.
- Bez transakce by chyba mezi dvěma `UPDATE` peníze odebrala, ale nepřipsala.

```php
$db->beginTransaction();       // změny se zatím neuloží natrvalo
try {
    // ... několik dotazů ...
    $db->commit();             // potvrdí všechny změny najednou
} catch (Throwable $e) {
    $db->rollBack();           // vrátí všechny změny zpět
    throw $e;
}
```

- Transakce funguje u tabulek **InnoDB** (výchozí typ v MySQL i MariaDB).

---
hideInToc: true
zoom: 0.9
---

# Transakce: převod kreditu

```php
function prevedKredit(PDO $db, int $odKoho, int $komu, int $castka): bool {
    $db->beginTransaction();
    try {
        $odebrano = proved($db,
            'UPDATE uzivatele SET kredit = kredit - :castka
             WHERE id = :id AND kredit >= :minimum',
            ['castka' => $castka, 'id' => $odKoho, 'minimum' => $castka])->rowCount();
        $pridano = proved($db,
            'UPDATE uzivatele SET kredit = kredit + :castka WHERE id = :id',
            ['castka' => $castka, 'id' => $komu])->rowCount();
        if ($odebrano !== 1 || $pridano !== 1) {    // málo kreditu, nebo účet neexistuje
            $db->rollBack();
            return false;
        }
        $db->commit();
        return true;
    } catch (Throwable $e) {
        $db->rollBack();                            // při chybě se nezmění nic
        throw $e;
    }
}
```

- Podmínka `kredit >= :minimum` hlídá zůstatek přímo v databázi, `rowCount()` řekne, zda řádek prošel.
- Název parametru smí být v dotazu jen jednou, proto `:minimum` místo druhého `:castka`.

---
zoom: 0.8
---

# Zastaralý kód z internetu

| V návodu uvidíte | Problém | Dnes |
|------------------|---------|------|
| `mysql_query()` | odstraněno v PHP 7 | PDO |
| `"... WHERE jmeno = '$jmeno'"` | SQL injection | parametry `:jmeno` |
| `mysqli_real_escape_string()`, `addslashes()` | snadno se zapomene | parametry `:nazev` |
| `or die(mysqli_error($conn))` | ukáže detaily útočníkovi | výjimky, log |
| `if (!$conn) { die(...); }` | od PHP 8.1 se nespustí, chyba je výjimka | `try` / `catch` |
| `htmlspecialchars()` před uložením | poškozená data v databázi | `escapuj()` až při výpisu |
| `charset=utf8` | MySQL `utf8` neumí všechny znaky | `utf8mb4` |
| připojení jako `root` | útočník ovládne celý server | vlastní uživatel s minimem práv |

---

# A co `mysqli`?

- Ve starších projektech se `mysqli` používá dál. Pravidla jsou stejná: parametry, výjimky, `utf8mb4`.

```php
$conn = mysqli_connect('localhost', 'skolaweb', 'silneHeslo', 'skola');
mysqli_set_charset($conn, 'utf8mb4');

// od PHP 8.2: prepare + bind + execute jedním voláním
$vysledek = mysqli_execute_query($conn, 'SELECT jmeno FROM uzivatele WHERE vek >= ?', [18]);

foreach ($vysledek as $radek) {
    echo escapuj($radek['jmeno']) . '<br>';
}
```

- Starší zápis `mysqli_prepare()` + `mysqli_stmt_bind_param($stmt, 'i', $vek)` + `mysqli_stmt_execute()` dělá totéž, jen delší.
- Od PHP 8.1 vyhazuje `mysqli` při chybě výjimku `mysqli_sql_exception`, stejně jako PDO.
- `mysqli` zná jen otazníky `?`, hodnoty přiřazuje podle pořadí. Pojmenované parametry má jen PDO.

---

# Bezpečnost práce s databází

- Hodnoty do SQL **jen přes pojmenované parametry** (`:nazev`). Nikdy neskládat SQL z textu od uživatele.
- Názvy sloupců a směr řazení jen z **povolených možností** v kódu.
- Vstup přesto **ověřit** (typ, délka, formát) knihovnou `formular.php`.
- Výstup do HTML vždy přes `escapuj()`. Do databáze ukládat data v původní podobě.
- Aplikace se připojuje **vlastním uživatelem** s nejmenšími právy, nikdy jako `root`.
- Přihlašovací údaje v `config.php` mimo git, ideálně mimo `htdocs`.
- Na produkci chyby do logu, ne do stránky (`display_errors = Off`).
- Data měnit jen přes POST s CSRF tokenem. Hesla ukládat jen jako `password_hash()` (přednáška Řízení bezpečnosti).

---

# Shrnutí: knihovna `databaze.php`

```php
// připojení: výjimky, asociativní pole, skutečné připravené dotazy
pripojDatabazi(array $config): PDO

// prepare + execute, vrátí výsledek (fetch…, rowCount())
proved(PDO $db, string $sql, array $parametry = []): PDOStatement

// čtení
vyberRadky(PDO $db, string $sql, array $parametry = []): array    // [] když nic
vyberRadek(PDO $db, string $sql, array $parametry = []): ?array   // null když nic
vyberHodnotu(PDO $db, string $sql, array $parametry = []): mixed  // false když nic

// přímo na objektu PDO
$db->lastInsertId()    $db->beginTransaction()    $db->commit()    $db->rollBack()
```

---
src: '../../pages/thanku.md'
---
