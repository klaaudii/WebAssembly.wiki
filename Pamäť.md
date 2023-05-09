
# Pamäť vo WebAssembly

Pamäť vo WebAssembly je reprezentovaná ako súvislé, meniteľné pole neinterpretovaných bajtov. Môže dynamicky rásť (v jednotkách veľkosti stránky, ktorá sa rovná 64KB). Obsah, teda jednotlivé bajty môže modifikovať modul prostredníctvom pamäťových inštrukcií alebo hostiteľský runtime, ak bola konkrétna inštancia pamäte exportovaná modulom, prípadne vytvorená hostiteľom a v rámci importObjectu poslaná Wasm.


Pri inštanciovaní Wasm modulu, modul nemá prístup k ničomu z hostiteľského prostredia. Až kým hostiteľ explicitne nepovolí prístup, a to cez importObject. Avšak cez importy a exporty vieme vymienať len základné wasm dátové typy (i32 | i64 | f32 | f64), takže ak chceme vymienať nefundamentálne typy využíva sa na to práve wasm pamäť.

### Inicializovanie Wasm pamäti vo Wat súbore:

;; creates a single page of linear memory 1 

`(module
 (memory 1)  
)`

### Inicializovanie Wasm pamäti v js súbore: 
`new WebAssembly.Memory({initial: 1 });`


