# Otevřená data ČHMÚ pro DYJI

**Poskytovatel:** Český hydrometeorologický ústav (ČHMÚ). **Licence dat:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Metadatový záznam s licencí a distribucí](https://geoportal.gov.cz/php/micka/record/basic/674990aa-6fec-4cbd-b651-1523f8c0a8017c). Zdroje jednotlivých souborů, jejich pokrytí a kontrolní součty jsou v `zdroje_a_kontrola.csv`.

- `original/`: nezměněné roční JSON z ČHMÚ, obsahují QH a případně HH.
- `q_hourly/`: export řady QH (vyhodnocený hodinový průměr průtoku v m³/s) do CSV v UTF-8. Původní časové značky UTC a číselné hodnoty jsou zachovány; bez interpolací, posunů a doplňování nul. Prázdná hodnota není nula; chybějící hodiny nevkládáme. Roky a soubory bez stažených dat najdeš v přehledu.
- `stanice.csv`: ID, WIGOS a úloha profilů. Podhradí a Vysočany jsou dílčí profily nad nádrží, ne úplný přítok do nádrže. Hamry jsou profil pod nádrží, ne totožná řada s vykazovaným odtokem z VD od Povodí Moravy. HH je vodní stav na toku, nikoli hladina nádrže v m n. m.
- Při použití v bilančním modelu dolož význam a přiřazení průměru k časovému intervalu; tento export časové značky nepřepisuje. Nepoužívej jej samotný jako nezávislé ověření hladiny.

Při publikaci zachovej tuto atribuci a uveď úpravu „výběr řady QH a převod z JSON do CSV“. Licence na data se liší od případné licence kódu. Rozbal balíček do kořene repozitáře tak, aby vzniklo `data/chmu/`.
