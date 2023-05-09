# WebAssembly

_“WebAssembly (abbreviated Wasm) is a binary instruction format for a stack-based virtual machine. Wasm is designed as a portable compilation target for programming languages, enabling deployment on the web for client and server applications.”_


Teda inými slovami WebAssembly je binárny kód, ktorý je vykonávaný pomocou Wasm virtuálneho stroja. Tento virtuálny stroj používa zásobník na ukladanie a spracovanie dát. 
Wasm poskytuje abstraktnú vrstvu medzi programovacími jazykmi a konkrétnymi cieľovými platformami. To umožňuje programátorom písať kód v rôznych jazykoch, ako napríklad C, C++, Rust, a preložiť ho do Wasm formátu. Potom môže byť tento Wasm kód spustený vo webovom prehliadači alebo na serveri pomocou Wasm virtuálneho stroja.

## Dôvody prečo použiť Wasm 

### Lepší výkon
Wasm kód je zvyčajne rýchlejší pri vykonávaní v porovnaní s ekvivalentným kódom napísaným v JavaScripte. To je spôsobené nižšou úrovňou abstrakcie a priamočiarou interpretáciou binárneho kódu virtuálnym strojom. Binárny formát Wasm je obvykle kompaktný a menší v porovnaní s ekvivalentným kódom v iných jazykoch. To znamená, že súbory Wasm sa rýchlejšie prenášajú cez sieť a môžu sa rýchlejšie načítať v prehliadači.

### Prenosnosť
Wasm je navrhnutý tak, aby bol nezávislý od konkrétnej hardvérovej architektúry. To znamená, že Wasm kód môže byť spustený na rôznych platformách, vrátane počítačov, mobilných zariadení a embedded systémov, bez potreby meniť samotný kód.Wasm je nezávislý aj od operačného systému. To znamená, že rovnaký Wasm kód môže byť spustený na rôznych operačných systémoch, ako sú Windows, macOS, Linux a iné. To uľahčuje distribúciu a nasadenie aplikácií na rôzne platformy.

### Bezpečnosť
WebAssembly sa stará o správu pamäte a zaisťuje, že programy vo Wasm formáte nemajú priamy prístup k neautorizovanej pamäti. To znamená, že Wasm moduly nemôžu prekračovať svoje pridelené pamäťové oblasti a zneužívať alebo poškodiť pamäťové prostredie hostiteľského systému.WebAssembly poskytuje prostredie so sandboxom, čo znamená, že kód vo Wasm formáte je spúšťaný v obmedzenom a izolovanom prostredí. Toto prostredie obmedzuje prístup k systémovým prostriedkom a funkciám hostiteľského prostredia. To zabraňuje Wasm modulom v neoprávnenom prístupe k súborom, sieťovým pripojeniam alebo iným citlivým zdrojom hostiteľského systému. Prostredie so sandboxom chráni hostiteľské prostredie pred potenciálne škodlivým alebo nebezpečným kódom.

### JavaScript skeptici
V súčasnosti JavaScript a WebAssembly musia koexistovať (pretože možnosti wasm sú v súčasnoti obmedzené), avšak mnohé Wasm toolchain generujú potrebný Javascriptový kód za nás.