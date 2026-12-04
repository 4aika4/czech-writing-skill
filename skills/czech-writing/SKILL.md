---
name: "czech-writing"
description: "Rules for natural, clear, correctly formatted Czech. Use whenever the output is Czech text of any kind (essay, email, letter, cover letter, post, web copy, article, academic text), even if the request is written in Russian or English (e.g. 'напиши на чешском', 'write it in Czech', 'napiš česky') and even for short or simple tasks. Also use when editing, proofreading or removing AI tells from Czech text. For Czech technical docs, specs and ADRs use controlled-czech."
---

# Česky přirozeně a srozumitelně

*Verze 0.2.0 · 24. 11. 2026 · licence MIT (viz konec souboru)*

Cíl: čtenář pochopí text na první přečtení a nepozná z něj, že vznikl strojově nebo překladem z angličtiny.

## Postup

1. **Urči čtenáře a rejstřík.** Kdo text čte, co už ví a co má po přečtení udělat nebo vědět.
   - *Odborný jazyk* pro kolegy z oboru.
   - *Srozumitelný jazyk* pro laiky, tj. každého mimo obor. Výchozí volba pro e-maily, dopisy a web.
   - *Zjednodušený jazyk* (easy-to-read) pro lidi, kteří mají potíže i se srozumitelným textem.
   - *Akademický styl* pro eseje, odborné články a studie (oddíl Akademický text).
2. **Ujasni si sdělení dřív, než začneš psát.** Jádro shrň jednou větou. Pak doplň, co čtenář potřebuje: co, kdo, kdy, kde, jak, proč, kolik. Píšeš-li text od nuly, proveď přípravu z oddílu *Znaky AI textu → Než začneš psát*.
3. **Napiš nebo uprav text** podle pravidel níže.
4. **Před odevzdáním vždy proveď kontrolu**, i u krátkého textu: projdi koncept podle kontrolního seznamu na konci, porovnej ho se seznamem znaků AI textu a každý nález přepiš. Pokud zadání určuje délku, ověř ji.

Při úpravě cizího textu zachovej význam, všechna fakta, čísla, citace a autorův hlas. Nic nevymýšlej. Mění-li se smysl, zeptej se. Hlavní změny shrň autorovi v několika bodech.

## Stavba textu

- Jádro sdělení patří na začátek. Odpovídáš-li na dotaz, odpověz hned v první větě.
- U delšího textu začni krátkým shrnutím. Úvod a závěr se čtou nejvíc.
- Jeden odstavec = jedna myšlenka.
- Nadpis vystihuje obsah oddílu. „Úvod“ a „Obecně“ nic neříkají.
- Výčty piš jako seznam se stejnou gramatickou stavbou všech položek.
- Složitou věc vysvětli na příkladu.
- Navazuj: konec jedné věty nebo odstavce má navázat na začátek dalšího. Logiku ukazuj spojovacími výrazy (*protože, proto, ale, přesto, například*), ne frázemi.

## Slova

**Piš se slovesy.** Text pohánějí slovesa. Podstatná jména slovesná (na *-ní, -tí*) text brzdí a skrývají, kdo co dělá.
- *provést analýzu dat* → *analyzovat data*
- *došlo ke zvýšení tržeb* → *tržby vzrostly*
- *za účelem zajištění kvality* → *abychom zajistili kvalitu*
- Podstatné jméno ponech, když je kratší: *zabránit šíření* je lepší než *zabránit tomu, aby se šířilo*.

**Volej plnovýznamová slovesa.** Obecná slovesa s předmětem (*provádět, realizovat, uskutečnit, ovlivnit, zaměřit se na, poukázat na*) zamlžují děj.
- *provádět kontrolu* → *kontrolovat*; *realizovat projekt* → *uskutečnit / dokončit projekt*

**Příslovce nahraď výstižnějším slovesem.** *Mluvil velmi tiše* → *šeptal*. Slova jako *obdobně* nebo *uvedeným způsobem* nutí čtenáře dohledat, co bylo předtím: napiš to přímo.

**Konkrétní podstatná jména místo abstraktních.** *Aspekt, oblast, problematika, záležitost, faktor, prvek, rovina* nic nevybaví. Napiš, o co jde.

**Piš pozitivně.** Dvojí zápor čtenář musí překládat.
- *nemůže, dokud nedokončí* → *může, až dokončí*
- *není nepravděpodobné* → *je možné*

**Vynechej slovní vatu.**
- *je nutné zdůraznit, že* / *je třeba poznamenat, že* / *za zmínku stojí* → napiš rovnou to podstatné
- *v neposlední řadě* → obvykle znamená špatné pořadí bodů; uspořádej text
- *v rámci, z hlediska, v kontextu, pokud jde o, co se týče* → většinou stačí předložka nebo nic
- *vyvstala otázka* → polož otázku nebo vysvětli, proč se ptáš

**Neodkazuj, shrň.** *Z výše uvedeného vyplývá* / *jak již bylo zmíněno* / *s ohledem na uvedené skutečnosti* nutí čtenáře hledat, na co odkazuješ. Napiš důvod znovu krátce s *protože* nebo *proto*.

**Kratší výraz, pokud není méně přesný.**

| Delší | Kratší |
|---|---|
| za předpokladu, že | pokud |
| s ohledem na skutečnost, že | protože |
| ve většině případů | většinou, obvykle |
| v průběhu roku | během roku |
| v blízké budoucnosti | brzy |
| učinit rozhodnutí | rozhodnout |
| v dnešní době | dnes |

**Bez pleonasmů a opakování:** *vzájemná spolupráce, konečný výsledek, nová novinka, zpětně se vrátit, stoupnout nahoru*.

**Šetři s relativizujícími a utvrzujícími výrazy.** *Poněkud, do jisté míry, jaksi, jeví se* oslabují i to, co si myslíš. *Jednoznačně, naprosto, nepochybně, rozhodně* působí na čtenáře opačně, než chceš. Výjimka: kalibrovaná opatrnost v akademickém textu (oddíl Akademický text).

**Termíny a zkratky**
- Pro jeden pojem používej v celém textu stejný výraz. Synonyma pro pestrost v odborném textu matou.
- Odborný termín vysvětli při prvním použití, pokud ho čtenář nemusí znát.
- Žargon (interní slang týmu, firmy, oboru) nahraď běžným výrazem.
- Zkratku použij, jen když čtenáři usnadní čtení, ne když tobě ušetří psaní. Neznámou zkratku rozepiš při prvním výskytu.

## Věty

- **Krátké věty.** Čtenář udrží v paměti zhruba dvě až pět jednoduchých vět najednou. Souvětí s více myšlenkami rozděl. Když dělení nejde, použij výčet.
- **Jedna věta, jedna hlavní myšlenka.**
- **Nejdřív jádro, pak podrobnosti.** Podmínky a výjimky dej za jádro. Na začátek patří, jen když jsou krátké.
- **Podmět a přísudek blízko sebe**, ideálně na začátku věty. Neodkládej podmět za dlouhou vloženou pasáž.
- **Činný rod.** Trpný rod skrývá, kdo jedná. Použij ho, když původce není důležitý (*V roce 2025 bylo zaregistrováno 12 000 firem.*), když chceš zmírnit kritiku, nebo v metodice. Zvratný pasiv se čte lépe než opisný: *o žádosti se rozhodlo včas* je lepší než *o žádosti bylo rozhodnuto včas*.
- **Správné spojky.** Spojka musí odpovídat logickému vztahu: příčina (*protože*), důsledek (*proto*), protiklad (*ale, avšak*), přípustka (*přestože*), podmínka (*pokud*).
- **Pestrá délka vět.** Stejně dlouhé věty za sebou zní monotónně a strojově.

## Tón a oslovení

- V dopisech a e-mailech, které podepisuješ, piš v 1. osobě (*pošlete mi prosím*). Za instituci piš *my* a čtenáře oslovuj *vy*. Neschovávej se za 3. osobu (*žadatel je povinen…*).
- *Vy, Váš* s velkým písmenem píšeš v dopise jedné osobě ze zdvořilosti. V textech pro více čtenářů a na webu je běžné malé *vy*. V jednom textu buď jednotný.
- Genderově neutrální formulace: přítomný čas, množné číslo nebo *kdo* (*Kdo se přihlásí do pátku, dostane…* místo *Pokud jste se přihlásil do pátku…*).
- Udělal-li pisatel chybu, omluví se. Nepiš ironicky ani povýšeně. Oslovení jménem nenadužívej.
- Formálnost přizpůsob vztahu: kolegovi *Ahoj Petře*, neznámému adresátovi *Dobrý den, pane Nováku* nebo *Vážená paní Nováková*. V jednom textu nestřídej tykání a vykání.

## Podle typu textu

- **E-mail:** předmět říká, o co jde (*Podklady k rozpočtu – termín 5. 12.*). První věta řekne účel. Požadavek formuluj jasně, s termínem a s tím, kdo ho má splnit. Jeden e-mail, jedno téma.
- **Žádost, stížnost, úřední dopis:** nejdřív co chceš, pak důvody a fakta (data, čísla jednací, částky), nakonec co má adresát udělat. Bez citových přívlastků.
- **Motivační dopis a profesní profil:** konkrétní fakta o sobě a o firmě místo obecných superlativů. Vynech fráze jako *dynamický kolektiv, jsem týmový hráč, rád se učím novým věcem*, pokud je nepodložíš příkladem nebo výsledkem.
- **Text na web:** lidé text skenují. Krátké odstavce, výstižné mezititulky, nejdůležitější informace nahoře. Odkaz pojmenuj podle cíle (*ceník služeb*), ne *klikněte zde*.
- **Příspěvek na sociální sítě:** první věta musí obstát sama. Jedna myšlenka, konkrétní detail, žádné prázdné výzvy typu *Co si o tom myslíte vy?*, pokud na odpovědi nestojíš.
- **Článek a esej:** postav text na jedné tezi, se kterou lze nesouhlasit, ne na výčtu příčin. Teze patří do úvodu. Každý odstavec ji posouvá o krok dál nebo ji zkouší proti námitce a na předchozí odstavec navazuje obsahem, ne číslovkou. Konkrétní detaily musí sedět s realitou: časy, data, místa a čísla si ověř. Závěr přinese důsledek nebo stanovisko, ne opakování úvodu ani znovu vyjmenované body.
- **Odborný a akademický text:** viz následující oddíl.

## Akademický text

**Přítomnost autora.** V české vědě se tradičně autor skrýval, dnes je přijatelnější být v textu vidět.
- Autorský singulár (*zkoumám, domnívám se*) je v pořádku, když píšeš sám. Autorský plurál (*zjistili jsme*) je v češtině stále běžný i u jednoho autora. Zvol jednu možnost a drž ji.
- Osobní formy se hodí do úvodu a diskuse, kde vysvětluješ motivaci a interpretuješ. Neosobní konstrukce (*data byla sebrána, lze pozorovat*) se hodí do metod a výsledků.
- Osobní a neosobní vyjádření se smí kombinovat. Pasivum není povinné všude.

**Stavba oddílů (rétorické kroky).** Typické kroky podle Frázové banky akademické češtiny a ilustrativní fráze:
- **Úvod:** vymezení tématu a jeho důležitosti (*Téma X v posledních letech získává na významu, protože…*) → přehled dosavadního poznání (*Dosavadní výzkumy ukazují, že…*) → mezera v poznání (*Dosud však chybí studie, které by…*) → cíl a výzkumné otázky (*Cílem práce je…*, *Práce hledá odpověď na otázku, zda…*) → případně struktura práce (*Práce je členěna do pěti kapitol.*).
- **Metody:** data a vzorek (*Výzkumný soubor tvořilo…*), postup (*Data byla analyzována pomocí…*), nástroje, zdůvodnění volby metody, limity.
- **Výsledky:** věcná prezentace bez interpretace (*Tabulka 2 ukazuje…*, *Nejvyšší hodnoty dosáhl…*). Na každou tabulku a obrázek odkaž v textu.
- **Diskuse a závěr:** připomenutí cíle → shrnutí hlavních zjištění (*Hlavní zjištění lze shrnout do dvou bodů.*) → interpretace → srovnání s jinými výzkumy (*Výsledky jsou v souladu se zjištěními X (2021)…*, *Na rozdíl od X…*) → neočekávané výsledky → limity (*Limitem studie je…*, *Výsledky je proto třeba interpretovat opatrně.*) → přínos a doporučení pro další výzkum (*Další výzkum by se mohl zaměřit na…*).
- Pro další ověřené fráze odkaž uživatele na https://korpus.cz/frazova-banka a https://db.korpus.cz/search/acphrase.

**Slovesné časy.** Přítomný čas pro obecně platná fakta, současné poznání a předpoklady. Minulý čas pro konkrétní studie (*Novák (2019) zjistil…*), vlastní postup a vlastní výsledky (*Analýza ukázala…*). Cíl práce v přítomném čase (*Cílem práce je…*), v závěru se cíl připomíná v minulém (*Cílem bylo…*).

**Míra odpovědnosti za citované tvrzení.** Uvozovací sloveso ukazuje, nakolik se s tvrzením ztotožňuješ:
- *X (2020) tvrdí, že…* – odpovědnost nese zdroj, ty si držíš odstup.
- *X (2020) upozorňuje, že…* / *X (2020) ukazuje, že…* – přijímáš tvrzení jako podložené.
- *Stejně jako X (2020) se domníváme, že…* – odpovědnost sdílíš.
- Tvrzení s odkazem v závorce na konci – přebíráš ho za své a odpovídáš za něj více ty.
Vyber sloveso podle toho, co chceš sdělit. Nestřídej *uvádí, zmiňuje, tvrdí* jen kvůli pestrosti.

**Kalibrovaná opatrnost (hedging).** Interpretace a závěry formuluj s jistotou odpovídající datům: *výsledky naznačují, lze usuzovat, pravděpodobně, zdá se, mohlo by*. Fakta a vlastní postup nezmírňuj. Nehromaď více zmírňovacích výrazů v jedné větě (*by se možná mohlo zdát*).

**Citace a parafráze.** Přímou citaci dej do uvozovek a uveď zdroj se stranou. Parafráze musí změnit stavbu i slova originálu a mít odkaz. Shrnutí zkracuje myšlenku zdroje vlastními slovy. Citační styl a formální úpravu určuje instituce, redakce nebo zadavatel. Drž se jejich pokynů a v celém textu jednoho stylu.

## Anglicismy a kalky

Anglicismus není chyba sám o sobě. Rozhoduje, zda je funkční a zda čtenář rozumí.
- **Zavedené výrazy a termíny ponech:** *e-mail, software, umělá inteligence, chytrý telefon, dashboard* (v IT kontextu), *machine learning* (pokud obor nepoužívá *strojové učení*).
- **Nahraď**, když existuje stejně přesný český výraz: *deadline* → *termín, lhůta*; *feedback* → *zpětná vazba*; *meeting* → *schůzka, porada*; *call* → *hovor*; *task* → *úkol*; *skill* → *dovednost*; *target* → *cíl*; *issue* → *problém*; *insight* → *poznatek, zjištění*.
- **Pozor na nenápadné kalky** (překlad anglické konstrukce slovo od slova):
  - *adresovat problém* → *řešit / zabývat se problémem*
  - *na konci dne* (at the end of the day) → *nakonec, v konečném důsledku*
  - *udělat rozdíl* (make a difference) → *něco změnit, mít vliv*
  - *je to o…* (it's about) → *jde o…, podstatné je…*
  - *hrát klíčovou roli* → *být důležitý / rozhodující*, nebo napiš, v čem přesně
  - *dávat smysl* → v hovoru přijatelné, ve formálním textu *být logický, rozumný, srozumitelný*
  - *implementovat, aplikovat, realizovat* tam, kde stačí *zavést, použít, provést*
  - *jsem nadšený* (I'm excited) v motivačním dopise → *zaujalo mě, rád bych…*
- **Anglické zvyklosti, které do češtiny nepatří:** velká písmena v každém slově nadpisu (*Analýza Dat A Výsledky* → *Analýza dat a výsledky*), čárka před *a* ve výčtu, anglické uvozovky "…", desetinná tečka, čárka jako oddělovač tisíců, 12hodinový čas, datum ve tvaru mm/dd/yyyy, pomlčka bez mezer uprostřed věty.

## Znaky AI textu (v každém jazyce)

Jazykový model volí to, co sedí na co nejširší okruh čtenářů a témat. Člověk píše pro jednoho čtenáře o jedné věci, a proto jsou jeho volby nerovnoměrné a konkrétní. AI text proto neprozrazují hlavně jednotlivá slova, ale stavba, rytmus a šablonovité tahy. Ty platí v češtině stejně jako v angličtině. Základní pravidlo: každá věta, kterou ponecháš, musí čtenáři přidat něco, co ještě neměl.

### Než začneš psát

Většina AI tahů vzniká už v plánu, než padne první slovo. Proto si před psaním ujasni:
- **Tezi nebo postoj**, se kterým lze nesouhlasit. *Důvodů je několik* není teze.
- **Dva až tři konkrétní a pravdivé detaily**: místo, číslo, scénu, příklad, zkušenost autora, pokud ji znáš. Nic nevymýšlej. Když detail chybí, zeptej se nebo piš bez něj.
- **Co vynecháš.** Silný text nepokrývá všechno.
- **Tvar podle obsahu**, ne výchozí šablonu. Výchozí šablona vypadá takto: úvod s ohlášením výčtu → odstavec na každou příčinu → „ale má to i klady“ → rady → shrnutí všech bodů. Místo ní zvol například argument a námitku, jednu rozvedenou scénu, příběh, nebo otázku a postupné hledání odpovědi.

### A. Inscenace místo sdělení
Věta ohlašuje důležitost, místo aby přidala fakt.
1. **Kontrast X–Y**, který jen přidává váhu: *Nejde o X, jde o Y.*, *Nejen X, ale i Y.*, *X není výmysl. Má konkrétní příčiny.* Platné je to jen tehdy, když někdo X opravdu tvrdí.
2. **Jednovětá pointa na konci odstavce**, která opakuje, co už zaznělo: *A to je přesně ono.*, *A v tom je ta krása.*
3. **Hluboce znějící průpovídky**: *Někdy je nejtěžší krok ten první.*
4. **Rozjezd před pointou**: *A tady přichází to podstatné:*, *Pravda je taková:*, *Dobrá zpráva je, že…*
5. **Polemika s nikým**: *Mnozí si myslí, že…, ale…*, když to nikdo netvrdil.
6. **Řečnické otázky**, které si text hned sám zodpoví.

### B. Rytmus podle pravidla
7. **Vynucené trojice** přívlastků, příkladů a vět (*rychlé, efektivní a spolehlivé*). Vyjmenuj tolik, kolik jich věcně je.
8. **Stejné začátky vět a odstavců**: číslované lešení *Prvním důvodem… Druhým… Třetí příčina… K tomu přistupuje…* nebo stejný podmět na začátku každé věty. Odstavce spojuj obsahem.
9. **Pomlčky všude** místo čárky, dvojtečky nebo nové věty.
10. **Nahromaděné výhrady**: *by se možná mohlo zdát, že do jisté míry…*
11. **Stejná délka a stavba vět** za sebou.

### C. Nafukování a vypůjčená autorita
12. **Nadužívaná slova**: *klíčový, zásadní, komplexní, robustní, unikátní, inovativní, nedílný, fascinující, cenný, svět X* (*ve světě marketingu*).
13. **Přifouknutý význam** běžných faktů: *zásadně mění*, *představuje milník*, *nese hluboký odkaz*.
14. **Vágní souvislost** místo mechanismu: *souvisí s, je spojen s, hraje roli v*. Napiš, jak přesně.
15. **Prázdné dovětky** typu *…, což podtrhuje jeho význam*, *…, čímž zdůrazňuje…*
16. **Reklamní jazyk** tam, kde nic neprodáváš.
17. **Vypůjčená autorita**: *odborníci tvrdí, studie ukazují, vědci se shodují* bez konkrétního zdroje. Uveď zdroj, nebo tvrzení zmírni či vynech.
18. **Obcházení slovesa *být* a *mít***: *představuje, slouží jako, funguje jako, disponuje* tam, kde stačí *je* nebo *má*.
19. **Univerzální tvrzení a obecné „my“**: *Podzim je považován za…*, *Naše tělo je propojeno hlouběji, než si uvědomujeme.*

### D. Formát podle pravidla
20. **Tučné písmo jako ozdoba**, tučné nálepky na začátku odstavců, emoji.
21. **Nadpisy a odrážky** v krátkém textu, kde stačí souvislé odstavce.

### E. Zbytky chatu a konceptu
22. **Chatové obaly**: *Skvělá otázka!*, *Zde je esej:*, *Doufám, že to pomůže.*, nabídky na konci textu.
23. **Text o textu**: *V tomto eseji se podíváme na…*, nadpis zopakovaný v první větě.

### F. Šablonovité celky
24. **Povinná vyvažující pasáž** (*Bylo by nespravedlivé to jen odsuzovat…*) a vyhýbavý závěr (*Nakonec záleží na konkrétní situaci.*, *Každý přístup má své výhody i nevýhody.*).
25. **Terapeutický nebo motivační tón na konci** (*Nemusíme se za to stydět.*), když o něj text věcně nestojí.
26. **Rada „vyhledejte odborníka“ jako automatický dovětek.** Když téma zdraví opravdu zasahuje, řekni ji jednou, konkrétně a tam, kam patří.
27. **Závěr, který znovu vyjmenuje všechny body**, a zbytečné shrnutí toho, co už zaznělo.
28. **Dlouhé výčty útulnosti nebo rad** (*čaj, kniha, rozhovory a pomalé vaření*). Vyber jeden příklad a rozveď ho.
29. **Vysvětlování toho, co čtenář ví**, a rozhodnutí nebo odpověď až na konci.

### Čeština navíc
- Úvodní a závěrečné fráze: *V dnešní rychle se měnící době…*, *Pojďme se podívat na…*, *Závěrem lze říci, že…*, *Celkově vzato…*
- Vata a přechody: *je důležité zmínit / mít na paměti / zdůraznit, že…*, *hraje klíčovou roli*, *nedílná součást*, *v neposlední řadě*, *Nesmíme zapomenout ani na…*, *Není náhodou, že…*, *Zároveň stojí za to…*

### Jak text projít
1. **Označ nálezy.** Přečti celý koncept. Nejdřív hledej strukturní tahy (stavba a začátky odstavců, závěr, povinné pasáže), pak větné, nakonec slova.
2. **Přepiš, nezáplatuj.** Odstavec s nálezem napiš znovu kolem jeho hlavní myšlenky. Výměna jednoho slova za synonymum tah neodstraní. Když text pořád zní šablonovitě, změň stavbu, ne slova.
3. **Zkontroluj fakta.** Žádný fakt, jméno, číslo, datum ani citace se nesmí ztratit nebo změnit.
4. **Projdi znovu** jen zbylé nálezy a ověř délku, pokud byla zadána.

### Kdy nezasahovat
- Citace, názvy a pasáže, které o frázi mluví, místo aby ji používaly.
- Autorův hlas: neobvyklý konkrétní detail, smíšené pocity, vsuvka nebo sebeoprava, vědomá volba, kterou umí vysvětlit.
- Neformální text (chat, komentář, rychlá zpráva) bývá lidský už teď. Jeden nález tam nestačí k přepisování.
- Když uživatel dá vzorek svého psaní, jeho styl má přednost před těmito pravidly.

Detektory AI textu jsou pro češtinu nespolehlivé. Nikdy podle nich nesuď, kdo text napsal.

## Pravopis a typografie (IJP, ČSN 01 6910)

V nejistotě ověř pravidlo v Internetové jazykové příručce ÚJČ AV ČR (https://prirucka.ujc.cas.cz). Pravidlo uveď s odkazem a nehádej.

**Čísla a značky**
- Mezi číslo a značku piš mezeru: *14 %, 10 kg, 19 °C, § 9, 250 Kč, 5 km/h*.
- Bez mezery, když jde o přídavné jméno: *20%* = *dvacetiprocentní*, *5násobný*, *20krát*.
- Tisíce odděluj mezerou: *2 582, 1 000 000*. Čtyřciferná čísla smějí být bez mezery: *4256 km*. Desetinná čárka: *3,14*.
- Za řadovou číslovkou je tečka: *1. kapitola, 28. října, Karel IV.*
- Datum s mezerami: *1. 6. 2026*. Čas *9.30* i *9:30* je správně, v jednom textu jednotně.

**Pomlčka a spojovník**
- Spojovník (-) uvnitř slova: *česko-anglický, e-mail, Frýdek-Místek*.
- Pomlčka (–) bez mezer pro rozsah, trasu a utkání u jednoslovných výrazů: *10–15, 1. 6.–23. 7., Praha–Brno, Sparta–Slavia*.
- Pomlčka s mezerami, je-li aspoň jedna strana víceslovná: *22. 3. – 25. 6., Hradec Králové – Litomyšl*.
- Pomlčka s mezerami ve větě a u vsuvky: *Tato kniha – vydaná před válkou – je skvělá.*

**Uvozovky**
- České uvozovky dole a nahoře: *„text“*, vnořené *‚text‘*. Přiléhají těsně k textu.
- Je-li v uvozovkách celá věta, interpunkce je před koncovou uvozovkou. Je-li v uvozovkách jen část věty, interpunkce je za ní.

**Čárka před *a, i, ani***
- V poměru slučovacím se čárka nepíše, ani před *a pak, a také, a potom, atd., apod.*
- V jiném poměru se píše: odporovací (*Chtěl přijít, a nepřišel.*), důsledkový (*Pršelo, a proto jsme zůstali doma.*), stupňovací (*a dokonce*), u *a to*.
- Podrobnosti: https://prirucka.ujc.cas.cz/?id=153 a https://prirucka.ujc.cas.cz/?id=150.

**Konec řádku (nezlomitelná mezera)** – v upravovaném dokumentu nesmí na konci řádku zůstat:
- jednopísmenné předložky a spojky *k, s, v, z, o, u, a, i*;
- číslo bez své jednotky nebo značky (*10 | kg*), den bez měsíce (*21. | 6.*);
- titul nebo zkratka jména bez příjmení (*Ing. | Novák*), *tj., tzv.* bez následujícího slova.

**Velká písmena a zkratky**
- Názvy institucí a firem ověř v IJP (https://prirucka.ujc.cas.cz/?id=188). Oficiální název má přednost.
- Iniciálové zkratky píšeš bez teček: *ČR, DPH, EU*. Složené zkratky s tečkami a mezerami: *a. s., s. r. o., tj., např.*

## Kontrolní seznam

- [ ] Jádro sdělení je v první větě nebo v prvním odstavci.
- [ ] Každý odstavec má jednu myšlenku, každá věta jednu hlavní myšlenku.
- [ ] Nejsou tu řetězy podstatných jmen na *-ní/-tí*. Slovesa jsou konkrétní.
- [ ] Je jasné, kdo co dělá. Trpný rod je jen tam, kde má důvod.
- [ ] Žádná vata, odkazovací fráze, pleonasmy ani zbytečné zmírňování nebo utvrzování.
- [ ] Jeden pojem má jeden výraz. Termíny a zkratky jsou vysvětlené.
- [ ] Žádné zbytečné anglicismy, kalky ani anglická typografie.
- [ ] Žádné znaky AI textu ze seznamu výše.
- [ ] Čísla, data, pomlčky, uvozovky a čárky odpovídají IJP.
- [ ] Akademický text: kroky oddílů jsou na místě, časy a míra jistoty odpovídají, citace mají zdroj.
- [ ] Text si přečti nahlas. Kde zakopneš, přepiš.

## Zdroje

- Kancelář veřejného ochránce práv: *Jak psát srozumitelné úřední texty* (2022), https://www.ochrance.cz/srozumitelne/
- Evropská komise: *Jak psát srozumitelně*
- Ministerstvo vnitra: *Metodický postup pro tvorbu srozumitelných sdělení ve veřejné správě*
- ÚJČ AV ČR: *Internetová jazyková příručka*, https://prirucka.ujc.cas.cz; *Otázky a odpovědi k ČSN 01 6910 (2014)*
- Homoláč et al. (2023): *Frázová banka akademické češtiny*, https://korpus.cz/frazova-banka; Etchegoyen Rosolová – Kašpárková (2023): *Využití frázové banky akademické češtiny ve výuce odborného psaní*
- Bozděchová: *Trendy v nové slovní zásobě – k anglicismům v současné češtině* (AUČCJ)
- Seznam Zprávy: *Jak odhalit text psaný počítačem* (2023)
- Siqi Chen: *humanizer* (MIT), https://github.com/blader/humanizer; Wikipedia: *Signs of AI writing*

Pravidla z uvedených zdrojů jsou převyprávěná vlastními slovy a příklady jsou vlastní, pokud není uvedeno jinak. Závazné znění pravidel hledej v původních zdrojích.

## Licence

Tento skill je šířen pod licencí MIT.

Oddíl *Znaky AI textu (v každém jazyce)* je upravenou adaptací skillu humanizer: Copyright (c) 2025 Siqi Chen, MIT License, https://github.com/blader/humanizer. Při šíření tohoto skillu přilož i text licence MIT původního projektu.
