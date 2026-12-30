# Glossario editoriale italiano

Questo file raccoglie le **regole editoriali, grammaticali e semantiche** del pack italiano che una singola coppia `en → target` nei fogli `corpus/flat/` o nei glossari sincronizzati (`peoples.json`, `demonyms.json`, `creature-families.json`, `placename-aliases.json`) non basta a spiegare.

- Per nomi di oggetti, creature, PNG, luoghi, FATE, quest, classi/job, azioni, stati e comandi con slash, la fonte primaria è il rispettivo foglio vivente in `corpus/flat/` (vedi [README.md](README.md)).
- Per termini di lore, appellativi e protezioni non presenti nei fogli `flat/`, consulta [overrides.json](overrides.json).
- Per decisioni puntuali e riconciliazioni recenti, consulta [DECISIONS.md](DECISIONS.md).
- Le istruzioni esplicite dell'utente e le decisioni specifiche successive prevalgono sempre.

---

## Licenze e avvisi nella UI

- Gli avvisi e le informazioni di licenza mostrati **nelle finestre di gioco** si traducono come il resto della UI, comprese le informazioni sulle esibizioni (`AddonTransient#247`, `AddonTransient#1016`).
- Le **licenze generali e gli avvisi dei software di terze parti** consultabili dalla lobby restano originali in inglese, incluso `AddonTransient#173`.
- Mantengono la forma originale anche i crediti (`CreditListText.json`), i titoli musicali in `Orchestrion.json` (se ne traducono solo le descrizioni) e i loghi di patch/espansione.

---

## Concordanza di genere del personaggio giocante

- Gli appellativi e gli accordi riferiti al personaggio giocante si adattano al genere tramite macro Lumina **`<if(gnum4,femminile,maschile)>`** (ordine: **femminile, maschile**; mai raw `<hex:...>` né pseudomacro `<If(PlayerParameter(Gender)...)>`).
- Le formulazioni naturalmente neutre sono preferibili quando conservano fedelmente significato, titoli canonici, intensità e voce. Una condizione `if(gnum4,...)` presente nella sorgente EN non va preservata per forza se la resa neutra è naturale e scorrevole.
- **Titoli di missioni e mandati**: anche i titoli riferiti al personaggio giocante si adattano con `<if(gnum4,femminile,maschile)>`. Verifica sempre il referente: titoli riferiti a PNG, oggetti o collettivi seguono il proprio referente.
- **Titolo `Warrior of Light`**: sempre **Guerriero della Luce / Guerriera della Luce** (`<if(gnum4,Guerriera della Luce,Guerriero della Luce)>`), mai «Eroe della Luce» salvo sorgente diversa.
- **Coppie d'uso principali** (non mostrare mai barre `/` in gioco): `avventuriero / avventuriera`, `Guerriero / Guerriera della Luce`, `eroe / eroina`, `amico / amica`, `forestiero / forestiera`, `signore / signora`.
- **Segmenti completi**: includi nella macro tutti gli elementi che variano insieme (articoli, preposizioni articolate, apostrofi, nomi, aggettivi, participi: es. `<if(gnum4,un'avventuriera esperta,un avventuriero esperto)>`). I possessivi concordano con ciò che è posseduto.
- **Limiti**: non applicare `gnum4` a PNG, terzi, collettivi (`Gilda degli Avventurieri`) o etichette di categoria generiche (`Scheda dell'Avventuriero`, stato `Nuovo Avventuriero` in astratto; usalo invece quando il testo identifica direttamente il PG con quel titolo: `<if(gnum4,Nuova Avventuriera,Nuovo Avventuriero)>`).
- **Condizioni native `IfPcGender`**: conservare `ObjectId` e l'ordine dei rami **maschile, femminile** (non intercambiabile con `gnum4`).

---

## Obiettivi operativi delle quest e `Slay`

- **Imperativo 2ª persona singolare**: negli obiettivi operativi delle quest rivolgersi al giocatore all'imperativo (`Parla`, `Sconfiggi`, `Raccogli`, `Consegna`), non all'infinito prescrittivo. Non applicare a titoli, frammenti nominali, stati di avanzamento, diario o dialoghi.
- **`Slay` negli obiettivi di combattimento**: preferire **sconfiggere** (imperativo **Sconfiggi**) a *uccidere / Uccidi* negli incarichi ordinari, nei relativi richiami del diario e nei mandati. Conservare **uccidere** solo quando morte, omicidio o esecuzione sono narrativamente rilevanti. Non estendere a nomi propri, titoli, azioni o suffissi come *of Slaying*.

---

## Titoli, cariche, sigle e convenzioni morfologiche

- **Titoli nobiliari, cavallereschi e onorifici (regola uniforme su tutto il gioco)**:
  - **`Ser + Nome` / `Lord + Nome` / `Lady + Nome` (persone)**: mantenere in inglese **senza articolo** in tutto il gioco, non solo a Ishgard (`Ser Aymeric`, `Ser Alaimbert`, `Ser Otis Velona`, `Ser Guttler`, `Lord Haurchefant`, `Lord Hien`, `Lord Lolorito`, `Lord Godbert Manderville`, `Lord Valens`, `Lord Mettius`, `Lord Gnaeus`, `Lord Ugetsu`, `Lord Nerva`, `Lady Cuordighiaccio`, `Lady Lilira`, `Lady Yugiri`, `Lady Minfilia`, `Lady Fran`, `Lady Aldiytha`, `Lady Lauda`, `Lady Amandine`, ecc.). Conservare le eccezioni dettate dal ruolo (`Principessa Sauldia`). Per `Ser` davanti a carica cavalleresca usare `ser cavaliere`, `ser dragone`, ecc.; per `<if(gnum4,Lady,Ser)>` usare `<if(gnum4,Lady,Ser)>`.
  - **Primali, divinità ed epiteti (`Lord/Lady of ...`)**: sempre in italiano (`il Signore Ramuh`, `il Signore Ifrit`, `il Signore Ravana`, `il Signore Zodiark`, `il Signore Diabolos`, `Signore del Fulmine`, `Signora del Vortice`).
  - **Composti di carica**: mantenere **`Lord Comandante`**; gli altri composti istituzionali eliminano `Lord` (`sovrintendente`, `presidente`, `reggente`, `capitano`, `contessa` per `High Lady`). I titoli feudali classici (`Count`, `Viscount`, `Baron`, `Duke`, `Marquis`, `Squire`) si traducono in italiano.
  - **`My lord` / `Milord` / `M'lord` e `My lady` / `Milady` / `M'lady`**: sempre in italiano (**`mio signore`** / **`mia signora`**) ovunque, compresa Ishgard.
  - **`Sir` (isolato), `Ma'am`, `Madam`, `Madame`**: sempre **`signore` / `signora`** (mantenere **`Maestà`** per il `Ma'am` reale rivolto alla regina Sphene, e **`Sir`** invariato solo come nome proprio dell'IA Omicron Stigma-1). Evitare rese arcaiche casuali come *messere*, *madama* o *madamigella* (conservare solo usi comici, nomi propri, sostantivi comuni o personificazioni intenzionali come *Messer Barbigli*, *Madama Farfalla*, *Madame M*, *madama rinata*, *madama Ishgard*, *madama* ironico di Hilda).
  - **Formule deferenti `Your/His/Her + ...`**: **`Maestà`** per sovrani e per **`Grace`** riferito alla Sultana Nanamo e **`Radiance`** riferito all'Imperatore garleano; **`Vostra/Sua Grazia`** per la Principessa di Rubino (Sui-no-Sato) e **`Vostra/Sua Eccellenza`** per alti prelati (Vescovo Vartinoix); **`Altezza`**, **`Eminenza`**, **`Santità`**, **`Signoria`** negli altri usi protocollari; usi religiosi/poetici (*grazia divina*, *splendore*, *luce*) in italiano minuscolo.
- **Ammiraglio (`Admiral` / `Chief Admiral`)**: sempre al maschile **Ammiraglio** / **Ammiraglio Supremo** anche per le donne (`Ammiraglio Bloefhiswyn`, `l'Ammiraglio`). Non confondere con `flagship` (*ammiraglia* / *nave ammiraglia*).
- **Il capitano Lyna (`Captain Lyna`)**: il titolo militare per Lyna e la carica di comando della guardia del Crystarium resta al maschile fisso (**il capitano Lyna**, **al capitano**, **un altro capitano**), con accordi personali/predicativi femminili a senso (*Il capitano Lyna può stare tranquilla*, *è andata*). Non estendere ad altre capitane (Rhoswen, H'rhanbolo, Alpa, Makoto, Radlia, Yedlihmad, Guardia Radiosa) né al titolo del PG (`<if(gnum4,capitana,capitano)>`).
- **`Master` / `Mistress` e titoli specifici**:
  - **Criterio generale**: cortesia/rango civile → **`Signor` / `Signora`** oppure **`Signorina`** secondo il parlante e il tono della scena (es. per *Mistress Tataru* e *Mistress Krile* coesistono *Signora/signora* nei parlanti più cerimoniosi e *Signorina/signorina* in quelli più amichevoli o giovani; per *Mistress Alisaie* prevale *signorina Alisaie*); artigiani, ingegneri e capigilda di mestiere → **`Mastro` / `Maestra`** (senza articolo); studiosi, mentori e maestri marziali o magici → **`Maestro` / `Maestra`**; servitori → **`padrone` / `padrona`**.
  - `Mistress / Miss Momodi` → **Signora Momodi** (con articolo/preposizione articolata in 3ª persona: *la Signora Momodi*).
  - `Master Papashan` / `Master Garlond` → **Mastro Papashan** / **Mastro Garlond** (senza articolo).
  - `Master Dickon` → **Mastro Dickon** (da parte di allievi/artigiani come Debroye e Cookingway; *Signor Dickon* ammesso da clienti/esterni come Alisaie).
  - `Master Calyx` → **maestro Calyx** (minuscolo nel corpo della frase).
  - `Mistress / Master Matoya` → **Maestra Matoya** (Ardashir/studiosi); **padrona Matoya** (poroggo servitori).
  - Eccezioni personali fisse: **`Lady Mowen`**, **`Dama Venat`**, **`Lord Lolorito`**, **`Sommo Vrtra`**.
  - `Redolent Rose` / `Master Rose` → **Rosa Profumata** (mantenendo *Mastro/maestro* se precede il titolo).
  - `Forgemaster` → **mastro di forgia / maestra di forgia** (conservando *Mastro Fabbro* dove già canonizzato per Brithael/Iola/LeveClient).
  - `Elder Seedseer` (Kan-E-Senna) → **Anziana Veggente** (*Anziano Veggente* per predecessori maschi); `Antecedent` (Minfilia) → **Antecedente**; `Archon` → **Arconte / Arconti**; `Vow` + nome → **il Voto Wuk Lamat / il Voto Koana** (`Vow of Resolve/Reason` → **Voto della Risolutezza / della Ragione**).
  - `House Manderville` → **Casata Manderville** (con articolo/preposizione: *della Casata Manderville*).
  - `Private` (Grandi Compagnie) → **Soldato/Soldatessa Semplice** (sempre con *Semplice*).
- **Norme ortografiche e morfologiche ricorrenti**:
  - **`Ascian` / `Asciani`**: sostantivo singolare sempre **`Ascian`** (anche nei marcatori parlante `(-Ascian-)`, mai *Asciano*); plurale sempre **`Asciani`** (`gli Asciani`, mai *gli Ascian*); uso aggettivale minuscolo (`asciano/asciana`) ammesso.
  - **Articoli obbligatori**: **`gli Gnath`** / `degli Gnath` / `quegli Gnath` (mai *i/dei/quei Gnath*); **`uno Shetona`** / `lo Shetona` / `gli Shetona` (mai *un Shetona*).
  - **Toponimi `Camp <Nome>` (`Campo ...`)**: sempre **senza articolo**, con preposizione semplice (`a/di/da/su Campo Tranquillo`, `Campo Testadrago`, `Campo Ossasecca`, `Campo Belvedere`, `Campo Lago di Bronzo`, `Campo Cimanuvola`, `Campo Vetrorotto`, `Dipinto di Campo ...`, ecc.; mai `al/del/dal/sul/il Campo <Nome>`). Esclusi i nomi comuni/descrittivi o con articolo proprio (`Il Campo Ardente`, `Campo Base della Spedizione`, `il Campo Coltivato`, `Stazione di Campo Yuweyawata`).
  - **Altre famiglie di toponimi (articoli/preposizioni)**: **senza articolo** per `Castrum ...` (`a/di/da Castrum ...`), `Ponte Alto`, `Via della Perla`, `Capo Geras`, `Piccola Ala Mhigo`, **`Nidodrago`** (`The Aery`) e l'intera famiglia `Nido ...` (**`Nido di Falco`**, **`Nido di Drago`**, `Nido delle Vipere`, `Nido del Ratto`, `Nido dei Dæmoni`, `Nido dell'Airone`, `Nido del Gufo`; `a/di/da/per/su/verso/Ø Nido ...`; mantenendo l'articolo retto da *lungo*: `lungo il Ponte Alto`, `lungo la Via della Perla`). **Con articolo** per `Baia del Vespro`, le piazze (`alla/della/nella Piazza ...`, incl. `Guida della Piazza ...`), `Viale Smeraldo` (`sul/al/del Viale Smeraldo`), `Forte Jobb`, `Monte Rokkon`, `Punta della Provvidenza`, `Bivio di Holminster`, `Porta di Marea Meridionale`, `Bosco dei Cedri`, `Isola Erbaccia` (`all'`), `Valle Suprema`, `Città dei Canali` e gli altri hub (`Pedaggio del Redivivo`, `Carenaggio di Moraby`, `Rifugio dei Redenti`, `Stazione Sterpenero`, `Capanna Biancospino`, `Sosta Granponente`, `Borgo di Sharlayan`, ecc.; eccezioni fisse invariate: titoli *Fuochi / All'Ombra di Monte Gulg* e *Mandati di Capanna Biancospino*).
  - **Accenti, forme e ortografia**: **`dèi`** (plurale di *dio*) con accento grave in prosa (preservando i nomi propri maiuscoli come *Arco degli Dei*, *Faretra degli Dei*, *Presa degli Dei*); **`dragonessa / dragonesse`** (mai *draghessa*); **`dalmascano / dalmascana / dalmascani / dalmascane`** (mai *dalmasco*); **`Doman` / `Domans`**: usare **`domano / domana / domane`** al singolare e femminile plurale, ma per il **maschile plurale** evitare l'omografia con l'avverbio *domani* usando **`di Doma`** per gli aggettivi (*rifugiati di Doma*, *bambini di Doma*, *fratelli di Doma*) e **`gente/popolo/abitanti/cittadini/quelli di Doma`** (secondo registro e concordanza) per il sostantivo plurale; **`il Vuoto`** con V maiuscola quando indica il piano del Tredicesimo (minuscolo solo in senso fisico/generico); forma tronca **`signor`** / **`Signor`** davanti a nome/cognome o `<split(...)>` (mai *signore `<split(...)>`*; resta invariato `mio signore`); evitare `d` eufonica superflua davanti a vocale diversa (`a entrambi`, non *ad entrambi*).
  - **Sigle e abbreviazioni canoniche**:
  - `NPC` / `NPCs` → **PNG** (maschile invariabile maiuscolo: *il PNG*, *i PNG*, *un PNG*).
  - `Item Level` → **Livello Oggetto**; `IL` (o vincoli di spazio UI) → **Liv.Ogg.**
  - `GC` forme brevi: **della Fiamma** / **Vipera Gemella** (fem. sing.; **della Vipera** in equipaggiamento e gradi) / **della Tempesta**.
  - Unità di misura eorzeane: distanze maschili (`ilm/ilmi`, `fulm/fulmi`, `yalm/yalmi`, `malm/malmi`); pesi femminili (`onza/onze`, `ponza/ponze`, `tonza/tonze`).
  - Gradi Mahjong: **9° Kyu … 1° Kyu / 1° Dan … 10° Dan** (Kyu/Dan invariati).
- **Equipaggiamento e materiali**:
  - Materiali composti: preferire **`in [materiale] di [creatura/origine]`** per evitare doppi «di» (*grimorio in pelle di lobo pregiato*, non *di pelle di*). Non applicare a contenitori/misure (*tazza di tisana*).
  - `Elm` → forma elisa obbligatoria **d'olmo** (*tronco d'olmo*).
  - `Dated` (1.0) → **obsoleto / obsoleta** (non *d'epoca*).
  - `Cryptlurker` → **del Predatore delle Cripte**; materiali `Crypt` → **della Cripta** (*Estere/Spago/Polvere della Cripta*).
  - Serie PvP composte a parola singola: `Snakestongue` → **Linguaserpe**, `Bearsmaw` → **Fauciorso**, `Hawkwing` → **Alafalco**, `Lionsmane` → **Chiomaleone**, `Birdsong` → **Cantaugello**, `Swansgrace` → **Graziacigno**, `Wolfseye` → **Occhiolupo**, `Elkhorn` → **Cornoalce**, `Elktail` → **Codalce**, `Hellwolf` → **Infernalupo**, `Roseblood` → **Rosasangue**, `Evenstar` → **Stellavespro**, `Daystar` → **Stelladiurna**, `Gloam` → **Crepuscolo**, `Auroral` → **Aurorale**, `Hoplon` → **Oplone**.

---

## Distinzioni semantiche ricorrenti

| Termine EN | Regola e distinzione canonica IT |
| --- | --- |
| `tempering` / `tempered` | **asservimento** / **asservito/a/i/e** / **asservire** solo per il fenomeno dei Primali (sostituisce *tempra*, *soggiogamento*). Non applicare a metallurgia, carattere, `Tempered Will/Release`, né `EObjName#2003024-2003031` (*armi dei temperati*). |
| `Primal` / `Eikon` / `Eidolon` | `Primal(s)` → **primale / primali** (articolo accordato al genere; `primal` aggettivo generico può essere *primordiale*; `The Primals` invariato). `Eikon(s)` e `Eidolon(s)` → **eone / eoni** (non estendere a `eikonic`). |
| `Dungeon` | Attività istanziata → **Spedizione**; ambiente fisico (*this dungeon*, ingresso/interno) → **sotterraneo**. |
| `Duty` | Attività di gioco → **Incarico / Incarichi**; dovere morale/titoli narrativi (*Saga of Dawn and Duty*) → **dovere**. |
| `Minion` / `Companion` | `Minion` → **mascotte** (fem. invariabile); `Companion` → **compagno**. |
| `Sprite` / `Imp` | `Sprite` → **spiritello / spiritelli**; `Imp` → **folletto / folletti**. Non applicare a `woodland sprites` quando indica le Silfidi. |
| `Bomb` / `Bombard` / `Ice Bombard` | `Bomb` → **Piro / Piros**; `Bombard` → **Bombardo / Bombardi** (nemici e titoli), **Bombarda / Bombarde** (oggetti); `Ice Bombard` → **Bombarda / Bombarde di ghiaccio**; `Bombardier` → **Bombardiere**. |
| `Venture` | Valuta dei servitori (`Item#21072`) → **gettone / gettoni di spedizione**; incarico del servitore → **spedizione**. |
| `Linkpearl` / `Linkshell` | `Linkpearl` → **fonoperla / fonoperle** (`/fonoperla`); `Linkshell` → **fonorete / fonoreti**. |
| `Kupo` | Intercalare parlato dei Moguri → **kupò** (con accento); composti nominali (`noce kupo`, `albero kupo`) → **kupo** (senza accento). |
| `Conjury` / `Conjurer` | `Conjury` → **Magia degli Incantatori**; `Conjurer` → **Incantatore / Incantatrice**; `Conjurers' Guild` → **Gilda degli Incantatori**. |
| `great wyrm` / `great dragon` | `great wyrm(s)` → **grande dragone / grandi dragoni**; `great dragon(s)` → **grande drago / grandi draghi**. |
| `voidgate` / `rift` | `voidgate(s)` → **portale / portali del Vuoto**; `rift` → **fenditura** (salvo nomi propri di `PlaceName`). |
| `Arms` / `Stack` / `Range` | `Arms` araldico → **stemma**; `Stack` di effetti → **accumulo / accumuli** (non *cumuli*); `Range` di livello → **soglia**, spaziale → **portata / raggio**. |
| `Soothe` / `Rally` | Comando `/soothe` → `/rassicura`, richiamo senza slash → **rassicura**, emote → **Calmare**. `Rally` (Domatore `Action#44905`) → **Slancio**, emote → **Incitare**, comando `/rally` → `/incoraggia`. |
| `Nameday` | Secondo registro: **compleanno** (uso comune/UI), **genetliaco** (registro alto/solenne), **giorno del nome** (contesti rituali/tradizionali). |
| `Memoriate` | In prosa: **portatore / portatrice di Memoria**; verificare UI/etichette dedicate in `DECISIONS.md`. |
| `the cloud` (Alexandria) | **la nube** / **nella nube** (sistema informatico di Memoria Vivente). |
| `Heavensward` | **Heavensward** per l'espansione; **Verso i cieli** per la missione (`Quest#67205`), le memorie di Edmont e i relativi rimandi (**Verso i Cieli** nelle azioni `Heavensward*` e in *Sempre in Marcia Verso i Cieli*). |
| `overdweller` | **sopramondo** (pl. `sopramondi`, invariabile per genere al singolare: *la/il sopramondo*; supera *sopraterra*). |
| `unenhanced` (Arcadion) | Appellativo → **non potenziato / non potenziata** (accordato al referente); descrizioni neutre della meccanica restano contestuali. |
| `landlord` (Moguri) | Appellativo moguri per chi vive a terra → **Signore / Signora di Sotto** (pl. **Signori / Signore di Sotto**). Distinto dal locatore comune. |
| `leafbleed` | **fogliasangue** sia per la malattia (*il morbo fogliasangue* / *il fogliasangue*) sia per le creature (`BNpcName#177` segg.). |
| `phainite` / `pyrophainite` | **faenite** / **pirofaenite** ovunque (invariati `Phaenna`, `phainospongos`, `phainico`, `Phainoalloy`, `Phainon`). |

---

## Popoli, creature e parlati con regole estese

### Silfide / Silfidi (`Sylph` / `Sylphs`)
- Sempre **silfide / silfidi** (femminile, sostituisce *silfo/i* e *silfa/e* sostantivo), anche in etichette nemici e parlanti. Il nome proprio **Sylphie** resta invariato.
- **`Sylpheed(s)`**: anteporre **silfide / silfidi** al tratto al femminile (*silfide ringhiante*, *silfide strillatrice*).
- **Aggettivi**: **silfico / silfica / silfici / silfiche** (mai *silfa/silfe* aggettivo).
- **Touched ones**: **le toccate** nel parlato silfico; **le asservite** nella prosa dove appropriato.
- **Parlato**: autoreferenza e riferimenti a silfidi al **femminile** (`questa qui / queste qui`, `quella lì / quelle lì`), anche quando sottintese o nominate da altri; `walking one(s)` usa la **resa ibrida snellita** (dec. 24 dic 2026): **`quello/quella che cammina` / `quelli che camminano`** (o **`chi cammina`** in prosa/diario) dove descrittivo o giocoso, e **`camminante / camminanti`** in vocativi, plurali con modificatori/specificazioni (*i camminanti di Gridania*, *le terre dei camminanti*) o riprese brevi. Evitare ripetizioni ravvicinate nella stessa battuta (dopo la prima menzione preferire soggetto sottinteso, pronome o ripresa snella) ed evitare congiuntivi esortativi in 3ª persona con effetto «Lei» (*Il camminante torni...*, *non si preoccupi*). Per altri referenti conservare la terza persona accordata al referente (`quello che / quelli che`).

### Iaguaro / Iaguari (`Coeurl` / `Coeurls`)
- Sempre **iaguaro / iaguari** in tutto il corpus (articoli: *lo/uno/dello iaguaro*, *gli/degli iaguari*; esclusioni: `CreditListText#4642` e `Action#699-700` *microchu*).
- Composti canonici: `Coeurlfist` → **Pugnoiaguaro** (`Coeurlpaw` → **Zampaiaguaro**); `Coeurlclaw(s)` → **Zanne di Iaguaro** (`Bracconiere/a delle Zanne di Iaguaro`); `Coeurlregina` → **Iaguaroregina**; `bandercoeurl` → **banderiaguaro/i**; `Coeurl Form` → **Forma/Postura Iaguaro**.

### Altre specie e veicoli con regole di accordo
- **`Leafkin`**: **fillomorfo / fillomorfi** (maschile; distinto da `seedkin` = **fitomorfi**).
- **`Air-wheeler(s)`**: **aeromoto** (femminile invariabile: *le aeromoto*; codici modello A9/C9/M9 invariati).
- **`Vacuum suit(s)`** (Esplorazione Cosmica): **tuta spaziale / tute spaziali** (femminile; verbi *salire a bordo / scendere*). Cavalcature nominate: *tuta spaziale ad alta mobilità* (`High Mobility`), *a gravità instabile* (`Volatile Gravity`), *a fabbricazione rapida* (`Rapid-fab`), *per il giardinaggio extraterrestre* (`Xenoscaping`), *da scavo* (`Excavating`).
- **`Branchbearer`**: **portatore di rami / portatori di rami**; nei composti il nome resta al singolare (*frutto/frutti del portatore di rami*, *corno/corni del portatore di rami*).

### Parlato Goblin e Moblin (revisione leggibilità del 21 dicembre 2026)
- **Goblin**: conservare `Pshhh/Shkohhh`, terza persona e composti iconici trasparenti (`nogobbo/a/i/e`, `nogobbamico/a/i/e`, `gobbo/a/i/e`, `gobbogente`, `gobbamico/a/i`, `bravigobbi`, `capogobbo/i`, `maxicapo/i`, `Manoblu`, `sbrilladindi`, `sbrillucchi`, `affarucci`, `gobbosacco`, `gobbozaino`, `Roccagoblin`, `gobbocasa`, `gobbotenda`, `gobbosalone`, `caciogobbo`, `gobbosucco`, `gobbomaschera`, `sassiluce`, `gobbobum`, `frizzabotti`, `cannabum`, prefisso macchine `gobbo-`, `girarotella`, `gnamgnam`, `brontolapancia`, `piedilesti`, `maxicuore`, `occhivispi`, `zucca` per `braincase`, senza limite numerico per frase). Sciogliere in italiano naturale e corretto verbi composti, infiniti spezzati e metafore opache (`ciarlalingua`, `sapitutto`, `ferrobotte`, `ariaetere`, `furbofare`, `pensazucca`, `prestamano`, `pigliaocchio`, `leggifogli`, ecc.). Usare `<if(gnum4,nogobba,nogobbo)>` quando riferito al PG.
- **Moblin**: stessa regola di leggibilità e grammatica corretta. Conservare `Pfff/Pfffkohhh`, terza persona e termini culturali trasparenti (`Borgoargilla`, `giurativasi`, `pattovasi`, `cocci`, `scintille`, `scuotiterra`, `faccepiatte`, `maniaiuto`, `maniarte`, `bassaterra`/`bassoterrestre`, `mobbie`, `sbrilladindi`, `terradono`, `tenuta`, `granscale`, `mobmaschera`, `amicavasi/amicovasi`, `marcitè`, `zucca` per `braincase`). Sciogliere verbi composti/sostantivi opachi (`furbofare`, `ciarlalingua`, `pensazucca`, `scappalabbra`, `sentifelice`, ecc.) ed evitare intrusioni di `nogobbo`.

---

## Combattenti Arcadion (M1–M12)

Mantenere **in inglese** i nomi d'arena dei combattenti in tutto il corpus:
- **M1** `Black Cat` · **M2** `Honey B. Lovely` / `Honey B.` · **M3** `Brute Bomber` · **M4** `Wicked Thunder` · **M5** `Dancing Green` · **M6** `Sugar Riot` · **M7** `Brute Abombinator` · **M8** `Howling Blade` · **M9** `Vamp Fatale` · **M10** `the Xtremes` · **M11** `The Tyrant` · **M12** `Lindwurm`.
- Mosse di Black Cat: nomi d'attacco brevi e spettacolari (`Black Cat Crossing` → **Artigli Incrociati**, `Leaping Black Cat Crossing` → **Artigli Volanti**). `Honey B. Live` e `Honey B. Finale` restano in inglese.

---

## Riferimenti ai Final Fantasy Pixel Remaster

| EN | Resa italiana canonica | Fonte / Ambito |
| --- | --- | --- |
| `Flare` (e composti) | **Fusione** (`Verfusione`, `Megafusione` `/megafusione`, `Gigafusione`, `Terafusione`, `Exafusione`, `Fusione Mortale/Solare/Astrale/Umbrale/Stellare`) | FF PR (dec. 21 dic 2026) |
| `Flare Star` / `Meltdown` | **Folgore Astrale** / **Liquefazione** | FFVI PR (dec. 21 dic 2026) |
| `Blizzard` (incantesimi) | **Bufera** (femminile: `Bufera II/III/IV`, `Buferaga`, `Sfera di Bufera`, `Bufera Occulta III`) | FF PR (dec. 21 dic 2026) |
| `Haste` (azione/status) | **Andante** (`BaseParam#47.1` resta *Rapidità*; `DeepDungeonFloorEffectUI#5` *Celerità*) | FF PR |
| `Raise` (incantesimo) | **Reiz** (`Reiz L`, `Reiz Variante`; distinto dalla rianimazione generica) | FF PR |
| `Chicken Knife` | **Coltello del Codardo** | FFV PR (dec. 22 dic 2026) |
| `Typhon` | **Tyfon** (compagno di Ultros e cavalcatura) | FFVI PR |
| `Air Force` | **Aerocannone** (Sigmascape e cavalcatura; il GATE Gold Saucer resta `Air Force One`) | FFVI PR |
| `Halicarnassus` | **Alicarnasso** (Omega; il boss di Villa Haukke resta `Halicarnassus`) | FFV PR |
| `Octomammoth` | **Octomammut** (boss Lapis Manalis e carta; il pesce resta `Ottomammut`) | FFIV PR |
| `Phantom Forest` | **Foresta dei Fantasmi** (Sigmascape) | FFVI PR |
| `Forsaken` / `Trine` | **Derelitto** / **Triade** (attacchi di Kefka; `Anyx Trino` invariato) | FFVI PR |
| `Barnabas` | **Barnaba** (automa di Lugae) | FFIV PR |
| `The Lunar Subterrane` | **La Gola Lunare** (spedizione e toponimi correlati) | FFIV PR |
| `the hunt` (Lindblum) | **Sagra della caccia** (solo festa rievocata in `KinGzh007_05180`) | FFIX IT |

---

## Nomi dei Loporrit (Decisione dell'utente)

Adattamenti confermati dall'utente (prevalentemente imperativi in `-alo`/`-ilo`, con alcune forme in `-olo` in stile nani; `Way`/`Ways` isolato → **Lo** invariabile: *un Lo*, *i nostri Lo*; `Dreaming Ways` → **Sógnalo**, *i Sógnalo*). Non inventare nuovi adattamenti senza conferma.

| EN | IT | EN | IT | EN | IT |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Aimingway | Púntalo | Gamingway | Giócalo | Removingway | Sgómbralo |
| Blastingway | Scóppialo | Goingmyway | Vagabóndolo | Repairingway | Ripáralo |
| Blossomingway | Sbóccialo | Greeningway | Piántalo | Reportingway | Notizíalo |
| Boostingway | Cáricalo | Grindingway | Mácinalo | Researchingway | Studíalo |
| Broodingway | Crúcciolo | Growingway | Créscilo | Ridingway | Caválcalo |
| Buildingway | Fábbricalo | Guidingway | Guídalo | Runningway | Córrilo |
| Campingway | Téndalo | helpingway | Aiútalo | Savingway | Sálvalo |
| Cheatingway | Fúrbolo | Hoppingway | Sáltalo | Scanningway | Scansiónalo |
| chefingway / chefingways | Cucínalo / Cucínali | Hummingway | Mórmolo | Searchingway | Cércalo |
| Coiningway | Monétalo | Huntingway | Cáccialo | Servingway | Maggiordómolo |
| Commandingway | Comándalo | Inspectingway | Contróllalo | Shakingway | Scuótilo |
| Cookingway | Cucínalo | Inventingway | Invéntalo | Shiningway | Luccícalo |
| Counselingway | Consíglialo | Jammingway | Rítmalo | Shootingway | Spáralo |
| Craftingway | Artigiánolo | Keepingway | Custódilo | Singingway | Cántalo |
| Cruisingway | Návigalo | Knockingway | Bússalo | Skippingway | Bálzalo |
| Crushingway | Schiáccialo | Learningway | Impáralo | Sleepingway | Písolo |
| Dancingway | Dánzalo | Lightingway | Lumínalo | Snappingway | Schióccalo |
| Demolishingway | Abbáttilo | Limingway | Rímalo | Sparkingway | Scintíllalo |
| Desertingway | Desértolo | Livingway | Vívilo | Splittingway | Spáccalo |
| Diggingway | Scávalo | Lovingway | Adóralo | Stuffingway | Pupázzolo |
| Divingway | Túffalo | Lurkingway | Furtívolo | Surfingway | Súrfalo |
| Dramatizingway | Drámmalo | Managingway | Organízzalo | Sweepingway | Spázzalo |
| Dreamingway | Sógnalo | Mappingway | Cartográfalo | Talkingway | Spiégalo |
| Drivingway | Pilótalo | Mixingway | Méscolo | Terrifyingway | Spavéntalo |
| Droningway | Rónzalo | Mopingway | Bróntolo | Theorizingway | Teorízzalo |
| Enchantingway | Incántalo | Namingway | Nóminalo | Thinkingway | Pénsalo |
| Eyeballingway | Adócchialo | Nothingway | Ozíolo | Thrillingway | Brívidolo |
| Fallingway | Rúzzolo | Orbitingway | Gíralo | Tradingway | Véndilo |
| Fightingway | Combáttilo | Packingway | Bagágliolo | Trainingway | Addéstralo |
| Findingway | Tróvalo | Paintingway | Píttalo | Warringway | Ménalo |
| Fishingway | Péscalo | Phasingway | Régolo | Watchingway | Guárdalo |
| Fixingway | Aggiústalo | Pickingway | Préndilo | Weavingway | Fílalo |
| Floppingway | Cióndolo | Piercingway | Trivéllalo | Weddingway | Innéstalo |
| Forbiddingway | Proibítolo | Pipingway | Túbolo | Winningway | Triónfalo |
| Fusingway | Fóndilo | Protectingway | Protéggilo | Wobblingway | Dóndolo |
| | | Puddingway | Budínolo | Workingway | Lavóralo |
| | | Readingway | Léggilo | Yawningway | Sbadíglialo |
| | | Recordingway | Regístralo | | |
