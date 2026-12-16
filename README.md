# Sestavy: kdo s kým, aby to bylo fér

Statická webová aplikace pro plánování společných akcí v polykule (nebo jiné malé skupině 2–8 lidí). Každý ohodnotí **sestavy**, ve kterých by chtěl být (A+B je jiná věc než A+B+C), a aplikace ukáže několik férových variant s komentářem. Pamatuje si historii, takže dlouhodobě dá přednost tomu, kdo ustupuje.

- bez přihlašování, bez vlastního serveru a databáze
- živá synchronizace mezi členy skupiny, šifrovaná end-to-end
- česky i anglicky: jazyk se nastaví podle prohlížeče a dá se přepnout v pravém horním rohu
- celé je to jeden soubor `index.html`

## Nasazení na GitHub Pages

1. Na GitHubu založ nový repozitář (třeba `sestavy`). Může být soukromý, pokud máš placený účet. Na bezplatném účtu musí být pro Pages veřejný. Data skupin v repozitáři ale nejsou, jsou jen v odkazech.
2. Nahraj do něj soubory `index.html` a `.nojekyll` (tlačítko **Add file → Upload files**).
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, větev `main`, složka `/ (root)`, **Save**.
4. Za minutu dvě poběží na `https://<tvuj-ucet>.github.io/sestavy/`.

## Jak se používá

1. **Založit skupinu:** název a jména členů.
2. **Nová anketa:** zvol typ plánu.
   - *Rozdělení do skupinek:* všichni někam patří, souběžně může běžet víc setkání. Třeba kdo s kým jde na rande, nebo kdo s kým bude spát na chatě či festivalu.
   - *Jedna společná akce:* řeší se jen, kdo půjde.
3. **Vyplnit:** vyber svoje jméno, ohodnoť jednotlivce a pak dolaď konkrétní sestavy.
4. **Poslat odkaz** do společného chatu, stačí jednou. Odkaz obsahuje data skupiny i šifrovací klíč, takže funguje hned a kdykoli. Každý ho otevře, vybere své jméno a vyplní anketu. Odpovědi, nové ankety i volby se pak všem objevují živě.
5. **Výsledky:** varianty podle různých pohledů na férovost. U té, kterou jste opravdu podnikli, klikni na **Tohle uděláme**. Tím vzniká historie a výpočet férovosti v čase.

## Metodika (zkráceně, celé v aplikaci pod „Jak to počítá“)

- Škála: 💖 +3, 😊 +2, 🙂 +1, 😐 0, 🙁 −2 (averze ke ztrátě), ⛔ = hranice. Hranice je tvrdé omezení a týká se jen vlastní účasti, takže nikdo nemůže zablokovat setkání ostatních.
- Spokojenost = 60 % relativně k vlastní nejlepší dosažitelné možnosti a 40 % absolutně. Výsledek tak nezávisí na tom, jak štědře kdo hodnotí.
- **Doporučená metrika: Nashův sociální blahobyt** (součin spokojeností) s vahou důležitosti a jemnou historickou korekcí (0,75–1,5, starší plány blednou o 25 % na každou anketu).
- Další pohledy: leximin (nejmenší zklamání), součet, maximax (největší nadšení), konsent (bez námitek) a leximin v čase.

## Živá synchronizace a soukromí

- Plná data jsou v `localStorage` každého prohlížeče a v odkazu za `#`. Tuto část adresy prohlížeč neposílá na server, ani na GitHub.
- Změny se přenášejí přes veřejný relay [ntfy.sh](https://ntfy.sh), bez registrace. Každá zpráva je zašifrovaná AES-256-GCM klíčem, který je jen v odkazu. Relay vidí náhodný název kanálu, nečitelná data a IP adresy a zprávy maže nejpozději po 12 hodinách.
- Relay slouží jen k doručování změn. Plná data drží prohlížeče členů a sdílený odkaz, takže 12hodinová lhůta relay nic neomezuje.
- Když relay nejde, všechno funguje dál a změny se dají poslat odkazem (při otevření se sloučí).
- Kdo má odkaz, má i klíč. Posílejte ho jen soukromě.

## Možná rozšíření

- Víc souběžných kol (třeba víkend se třemi bloky času).
- Vlastní ntfy server místo ntfy.sh (stačí změnit konstantu `RELAY` v kódu).
