# Kam na Benešovsku

Zdrojové soubory webu kamnabenesovsku.cz — týdenní výběr akcí v Benešově a okolí.

- `index.html` — celá stránka (obsah, styly i skript v jednom souboru)
- Obsah se aktualizuje jednou týdně společným sběrem.
- Stavba je stejná jako u kamsdomskolakem.cz: akce jsou v poli `WEEKS`.

Pole položky: `d` den, `t` čas, `n` název, `u` odkaz, `w` popis, `p` místo, `c` cena,
`k` vhodné s dětmi (true/false), `r` místo (`B` Benešov / `O` okolí), `f` zdarma (true/false).

Ručně přidané akce mají navíc `m:true` a `e:"RRRR-MM-DD"` (poslední den akce); týdenní sběr je zachovává, dokud datum neuplyne.

Znak ani logo města Benešov se na webu nepoužívají.

Autorka: Petra Sládková
