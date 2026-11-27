# Data DYJE pro GitHub

- **data/demo/vranov_synthetic_24h/**: smyšlené průtoky za 24 hodin, 25 bodů hladiny, smyšlená křivka hladina–objem a manifest se SHA-256.
- **data/catalog/**: inventář historických epizod a samostatné CSV s publikovanými kulminacemi VD Vranov. Nejsou to vstupní hodinové řady.

## Použití
Rozbal ZIP do kořene repozitáře DYJE. Zachovej strukturu data/. Pokud už máš soubor .gitattributes, pouze do něj připoj pravidlo z balíčku. Udrží původní bajty CSV, aby se při práci s Gitem nerozbil SHA-256. Jako vstup pro vědecké přehrání vyber data/demo/vranov_synthetic_24h/dataset.json. Všechny jeho CSV musí zůstat ve stejné složce.

CSV: UTF-8, oddělovač čárka, desetinná tečka. Časy v UTC. intervals.csv obsahuje průměrné průtoky za interval v m³/s; levels.csv okamžitou hladinu na hranicích intervalů v m; hv.csv křivku hladina–objem v m a m³. Při změně CSV musíš přepočítat jeho SHA-256 v manifestu.

Ukázka je zcela umělá; její výškový systém není Bpv. Smyšlený přítok byl zadán před výpočtem hladin, nikoli odvozený z nich. Hladiny záměrně vycházejí z konstrukční bilance; shoda je test importu a bilance, nikoli nezávislá validace.

## Skutečné podklady
- [Povodí Moravy: Vranovská přehrada, s. 10–11](https://www.pmo.cz/download/mimoradna-priloha-vranovska-prehrada-web.pdf). CSV přepisuje vybrané zveřejněné souhrnné hodnoty. Nejde o hodinová měření ani o náhradu originálu; prázdná pole nejsou nuly.
- [ČHMÚ: historická hydrologická data](https://opendata.chmi.cz/hydrology/historical/data/) a [podmínky otevřených dat ČHMÚ](https://www.chmi.cz/-/kde-najdu-otev%C5%99en%C3%A1-data-%C4%8Dhm%C3%BA-). U každé přidávané řady ověř licenci a uveď sadu, profil, jednotku, časovou konvenci a provedené úpravy. Vodočet na toku není hladina v nádrži.
- Originální neveřejné sešity, databáze a manipulační dokumenty balíček neobsahuje. Ukládej je mimo Git, dokud nemáš pokryté zveřejnění. Odděluj měření, vyhodnocení správce, náhradní profil, rekonstrukci a simulaci.
DYJE | Research software for reservoir operation

DYJE is a desktop research application for studying how hydrological forecasts can inform reservoir operation during floods. It was developed as part of doctoral research on the Dyje (Thaya) river basin, with the Vranov Reservoir as the main case study.

The application lets researchers replay historical events, compare simulated reservoir levels and flows with available observations, and run scenarios with different forecast inputs and operating strategies. It exports time series, charts, and reports that document the inputs and assumptions behind each run.

The repository includes a synthetic example for testing and a separate package of open hydrological data from the Czech Hydrometeorological Institute (ČHMÚ). Observations, reconstructed series, and model outputs are kept distinct. Reproducing a simulation does not establish its accuracy against independent observations.

Research use only. DYJE is not intended for real-time reservoir operation, flood warnings, or emergency decisions.
