# czech-writing

Skill pro Claude, který pomáhá psát přirozenou, srozumitelnou a typograficky správnou češtinu.

*English: a Claude skill with rules for natural, clear and correctly formatted Czech.*

## Co umí

- píše a upravuje e-maily, dopisy, eseje, web i odborné texty,
- odstraňuje znaky strojově psaného textu,
- hlídá anglicismy a kalky,
- kontroluje pravopis a typografii podle IJP a ČSN 01 6910.

## Příklad

| Před | Po |
|---|---|
| provést analýzu dat | analyzovat data |
| došlo ke zvýšení tržeb | tržby vzrostly |
| za předpokladu, že | pokud |

## Instalace

**Claude Code:** zkopírujte složku `skills/czech-writing` do `~/.claude/skills/`.

**Aplikace Claude:** zabalte složku `skills/czech-writing` do ZIP a nahrajte ji jako skill (pokud to váš účet umožňuje).

## Zdroje a licence

Zdroje jsou uvedeny na konci souboru `SKILL.md`. Licence MIT, viz `LICENSE`. Část o znacích AI textu je adaptací skillu [humanizer](https://github.com/blader/humanizer) (Siqi Chen, MIT).
