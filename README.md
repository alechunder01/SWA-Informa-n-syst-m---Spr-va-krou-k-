# Informační systém - Půjčovna lyží
Webový informační systém pro půjčovnu lyží, který umožňuje evidenci zákazníků, rezervací a dostupnosti lyžařského vybavení. Cílem systému je zjednodušit provoz půjčovny a zpřehlednit proces půjčování pro zaměstnance i zákazníky.

[Odkaz na Figmu](https://www.figma.com/design/dqgk11p5QKlWPQWsOB2b43/SkiRent?node-id=2-1170&t=XOSUDmIAOEMIdpid-1)

## Cíl systémů a komu slouží
Cílová skupina:
- Zákazníci
- Zaměstnanci půjčovny
- Administrátor půjčovny

Cíl systému:
- umožnit snadnou rezervaci lyží
- evidovat půjčené vybavení
- nahradit papírování

## Základní funkce
- organizace zboží
- organizace rezervací
- hlídání tržeb

## Role
**Zákazník**
- prohlížet si nabídku dostupného zboží
- rezervovat si vybavení
- zaplatit

**Zaměstnanec**
- potvrdit rezervaci
- potvrdit vyzvednutí/vrácení lyží
- přidat informace o poškození

**Administrátor**
- spravovat účty zaměstnanců
- nastavovat ceny
- přehled

**Tabulka práv**
![obrázek tabulky práv](tabulka.png "Tabulka práv")

## Spravovaná data
| Název datové entity  | Popis                                                                 |
| -------------------- | --------------------------------------------------------------------- |
| **Zákazníci**        | Jméno, příjmení, kontakt, datum narození, historie půjček             |
| **Vybavení**         | Typ (lyže, boty, helma), značka, velikost, stav, cena/den, dostupnost |
| **Rezervace**        | Zákazník, vybavení, datum od–do, cena, stav                           |
| **Zaměstnanci**      | Jméno, role, směna, přihlašovací údaje                                |
| **Servisní záznamy** | Vybavení, datum servisu, typ opravy, technik                          |
| **Ceník**            | Typ vybavení, sazba, sezónní sleva                                    |
