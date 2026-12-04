# czech-writing

Skill pro Claude, díky kterému má psát česky přirozeně, srozumitelně a se správnou typografií. Hodí se pro e-maily, dopisy, motivační dopisy, eseje, články, texty na web i odborné práce.

*English: a Claude skill with rules for natural, clear and correctly formatted Czech. The skill itself is written in Czech. It also triggers when you ask for Czech text in another language.*

Verze 0.2.0 (24. 11. 2026), licence MIT.

## Proč vznikl

Strojově psanou nebo z angličtiny přeloženou češtinu čtenář často pozná: úvodní fráze, vynucené trojice, kalky jako „adresovat problém“ nebo anglické uvozovky. Cílem skillu je text, kterému čtenář porozumí na první přečtení a který nepůsobí jako překlad.

## Jak skill pracuje

1. Určí čtenáře a rejstřík (odborný, srozumitelný, zjednodušený nebo akademický jazyk).
2. Ujasní sdělení dřív, než začne psát.
3. Text napíše nebo upraví podle pravidel.
4. Před odevzdáním ho projde podle kontrolního seznamu a seznamu znaků AI textu.

Při úpravě cizího textu má zachovat význam, fakta, čísla, citace i autorův hlas a nic si nevymýšlet.

## Co v něm najdete

| Oblast | Co řeší |
|---|---|
| Stavba textu | hlavní sdělení na začátku, jeden odstavec pro jednu myšlenku, výstižné nadpisy |
| Slova a věty | slovesa místo podstatných jmen, vata, pleonasmy, termíny, délka vět |
| Tón a oslovení | tykání a vykání, formálnost, genderově neutrální formulace |
| Typy textů | e-mail, žádost, motivační dopis, web, sociální sítě, esej |
| Akademický text | stavba oddílů, slovesné časy, opatrné formulace, citace |
| Anglicismy a kalky | které výrazy ponechat a které nahradit |
| Znaky AI textu | šablonovité tahy ve stavbě, rytmu, slovech i formátu |
| Pravopis a typografie | čísla, pomlčky, uvozovky, čárky, nezlomitelné mezery podle IJP a ČSN 01 6910 |

## Příklady pravidel

| Místo | Raději |
|---|---|
| provést analýzu dat | analyzovat data |
| došlo ke zvýšení tržeb | tržby vzrostly |
| za účelem zajištění kvality | abychom zajistili kvalitu |
| s ohledem na skutečnost, že | protože |
| není nepravděpodobné | je možné |
| adresovat problém | řešit problém |
| na konci dne | nakonec |

## Instalace

Nejdřív repozitář stáhněte (**Code → Download ZIP**) a rozbalte.

### Claude Code

Zkopírujte složku `skills/czech-writing` do `~/.claude/skills/`. Výsledná cesta má být `~/.claude/skills/czech-writing/SKILL.md`.

### Aplikace Claude

Zabalte složku `czech-writing` do ZIP a nahrajte ji jako vlastní skill, pokud to váš účet umožňuje.

## Použití

Skill se má spustit sám, kdykoli má být výstupem český text. Zkuste například:

- „Napiš e-mail vedoucímu práce s žádostí o konzultaci.“
- „Uprav tento odstavec, ať nezní jako od umělé inteligence.“
- „Zkontroluj v mé eseji čárky, uvozovky a anglicismy.“

## Omezení

- Pravidla nenahrazují jazykovou korekturu. V nejistotě ověřte pravidlo v [Internetové jazykové příručce](https://prirucka.ujc.cas.cz).
- Skill neslouží k posuzování, kdo text napsal.
- Pro českou technickou dokumentaci, specifikace a ADR odkazuje na samostatný skill `controlled-czech`, který v tomto repozitáři není.

## Zpětná vazba

Narazili jste na chybné pravidlo nebo na obrat, který skill přehlíží? Založte issue a přiložte krátký příklad.

## Zdroje a licence

Pravidla vycházejí mimo jiné z Internetové jazykové příručky ÚJČ AV ČR, z doporučení veřejného ochránce práv pro srozumitelné psaní a z Frázové banky akademické češtiny. Úplný seznam je na konci souboru [SKILL.md](skills/czech-writing/SKILL.md).

Licence MIT, viz [LICENSE](LICENSE). Oddíl o znacích AI textu je upravenou adaptací skillu [humanizer](https://github.com/blader/humanizer) (Siqi Chen, MIT).
