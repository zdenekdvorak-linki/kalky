# Anglicismy a kalky v češtině

Seznam kalků, tedy doslovně přeložených anglických vazeb, které zní česky
nepřirozeně, i když jsou gramaticky správně. Vznikl při redakční práci pro
různé weby a roste z každého textu, ve kterém nějaký kalk najdeme.

Ke každé odrážce patří regex v `calques.json` ve stejné složce. Test v repu
hlídá, že dokument a JSON mají stejné klíče a že každý regex chytí svou
ukázkovou větu a mine protipříklad.

**Nový kalk přidávej skriptem `scripts/add_calque.py`**, ne ruční editací.
Zapisuje do obou souborů naráz a regex předtím ověří.

## Anglicismy a kalky (vyhýbat se)

Nepřekládej anglické vazby doslova. Kalk zní česky nepřirozeně, i když je gramaticky správný. Když píšeš obrat, který ti „zní povědomě z angličtiny", ověř, jestli není doslovný převod.

- „běžet před realitou" (z „to run ahead of") → **„předbíhat realitu"**
- „uvnitř sedí / nesedí X" / „uvnitř pracuje X" (z „inside sits/works") → **„uvnitř najdete X" / „základem je X" / „Provoz zajišťuje X"**. Pozn.: „článek" ve významu „galvanický článek" (baterie) zní krkolomně a plete se s „článkem na webu" — piš „baterie" / „akumulátor".
- „žene text enginem" (z „to drive/run through") → **„pohání ho"**
- „zařízení odpovídá majiteli" (z „answers to") → **„patří majiteli"**
- „nese krytí / rating" (z „to carry a rating") → **„má krytí" / „je odolné podle"**
- „nad displejem / nad hardwarem běží software" (z „runs on top of / atop") → **„základem softwaru je X" / „X pohání zařízení"**
- „ovladač nese tlačítka" / „čepičky nesou symboly" / „tělo nese port" (z „to carry / to bear / to feature") → **„na ovladači jsou tlačítka" / „na čepičkách jsou symboly" / „na těle najdete port"**. Věc pasivně „nenese" své součásti ani popisky, prostě je má nebo na ní jsou.
- „reakce na pohyb běží mimo aplikaci" / „automatika běží i bez internetu" (z „to run") → **„na pohyb reaguje i bez aplikace" / „automatika funguje i bez internetu"**. Sloveso „běžet" si nech pro procesy a programy, funkce zařízení prostě fungují nebo reagují.
- „nejnižší stupeň sedne k posteli" / „varianta sedne do malého bytu" (z „to fit / to sit well") → **„hodí se k posteli" / „hodí se do malého bytu"**. „Sednout" ve významu „vyhovovat" je hovorové a nepřesné, „hodit se" je jednoznačné.
- „peníze leží v sadách" / „výhoda leží v ceně" / „problém leží jinde" / „předěl leží jinde" (z „the money lies in / to lie in") → **„nejvíc ušetříte na sadách" / „výhodou je cena" / „problém je jinde" / „rozdíl je jinde"**. Abstraktní věc v češtině nikde neleží, prostě někde je, nebo ji rovnou popíšeš slovesem.
- „skutečné peníze najdete v balení" / „velké peníze jsou v příslušenství" (z „the real money is in") → **„skutečnou úsporu najdete s příslušenstvím"**. Stejná anglická figura jako u „leží": v české větě pojmenuj rovnou to, o co jde (úspora, rozdíl, cena), ne „peníze" jako abstraktní entitu.
- „mechanika stojí na jednoduchém pravidle" / „hlavní úspora stojí na bonusu" (z „to rest on / to be built on") → **„akce funguje s jednoduchým pravidlem" / „hlavní úsporu přináší bonus"**. Popiš, co věc dělá, místo aby na něčem stála.
- „nejhlubší škrt" / „hluboká sleva" (z „deep cut / deep discount") → **„nejvyšší sleva"**. Sleva se v češtině měří výškou, ne hloubkou. U cenových akcí piš rovnou „sleva", slovo „škrt" si nech pro rozpočty.

- „přínos spočívá v ceně" (z „the benefit lies in") → **„hlavní je cena"**

- „kategorie nese 30 % tržeb" (z „to carry a share") → **„kategorie má 30 % tržeb"**

- „článek slib nedoručí" (z „to deliver on a promise") → **„článek slib nesplní"**

- „přesně ta výměna, kterou popisuje" (z „trade-off") → **„přesně ten kompromis, který popisuje"**

- „autor drží podíl na 5 %" (z „to hold a share at") → **„autor má podíl 5 %"**

- „kde to sedí konkrétně" (z „where it sits") → **„kde je problém konkrétně"**

- „motor ztráty důvěry" (z „the driver of") → **„zdroj ztráty důvěry"**

- „placená zeď" (z „paywall") → **„paywall"**

- „Google začal tlačit články publiku" (z „to push content to") → **„Google začal články ukazovat publiku"**

- „per-článkový test" (z „per-article") → **„test na úrovni jednotlivých článků"**

- „propad sazby" (z „a drop in the rate") → **„propad proklikovosti"**

- „napříč vším" (z „across everything") → **„u všech"**

- „propad se otevřel" (z „the gap opened") → **„propad začal"**

- „časování jednoduchý práh nepodporuje" (z „the timing does not support") → **„časování jednoduchému prahu neodpovídá"**

- „hype slovník" (z „hype vocabulary") → **„nafouknutý slovník"**

- „je předmětem otevřené otázky" (z „is subject to an open question") → **„zůstává otevřená otázka"**

- „jít o X Kč níž / dolů (o ceně)" (z „prices go down by X") → **„být o X Kč levnější / stát o X Kč míň / zlevnit o X Kč"**

- „je fér přiznat / říct" (z „it's fair to say / admit") → **„je třeba přiznat; musím přiznat"**

- „web stojí vedle firemního" (z „to stand next to / to sit alongside") → **„mám dva weby / vedle firemního mám ještě osobní"**

- „rovnou z krabice" (z „out of the box") → **„rovnou od výroby / už z výroby / předinstalovaný"**

- „křemík ve významu čip" (z „the same silicon") → **„čip / procesor"**

- „v/pod/za X sedí komponenta" (z „the module houses / a sensor sits inside") → **„je / je uvnitř / obsahuje (napiš rovnou, co tam je)"**

- „ceny startují na X (prices start at X)" (z „prices start at $269") → **„ceny začínají na 269 dolarech / pořídíte od 269 dolarů"**

- „štědrá výbava/paměť (generous specs)" (z „a generous set of specs") → **„bohatá výbava, nadstandardní výbava"**

- „signál/síť bojuje s X" (z „the signal struggles/battles with X") → **„rušení signál oslabuje / signál je oslabený"**

- „obsah kreslí/vykresluje X PPI" (z „text/type renders at X PPI") → **„displej vykresluje písmo v ostrosti X PPI (nebo: písmo má rozlišení X PPI)"**

- „obrazovka spánku" (z „sleep screen") → **„obrázek po uspání / spořič, který čtečka ukáže po uspání"**

- „navrchu / vzadu sedí komponenta" (z „the button sits on top") → **„v horní části najdete / je umístěné"**

- „vrstvu vyhazuje ven / drops the layer" (z „drops/throws out the layer") → **„je bez X / vynechává X (neživotná věc nemůže vyhazovat)"**

- „drží (nižší|vyšší) cenu / holds a lower price" (z „holds a lower/higher price") → **„má cenu / nabízí cenu (drží se u ceny, ne cenu)"**

- „chodit-do-vyhledavace" (z „to go into search / to go to the search engine") → **„ve vyhledávači nemá co dělat / nemá se dostat do vyhledávání"**

- „poháněný modelem / AI" (z „powered by (model / AI)") → **„využívá model X / běží na modelu X"**

- „přemosťuje do X (bridges into X)" (z „bridges into Matter / bridges devices into the network") → **„propojí s X, pustí do X, začlení do sítě X"**

- „tlačítko / konektor sedí na hraně" (z „the button sits on the bottom edge") → **„tlačítko je na spodní straně"**

- „překládá na X (translates to X)" (z „which the manufacturer translates to 90 days") → **„což podle výrobce odpovídá 90 dnům"**

- „držet jednotný design / styl" (z „to hold / keep a consistent design") → **„sjednotit design / zachovat jednotný styl"**

- „za zlomek času" (z „in a fraction of the time") → **„mnohem rychleji, za pár minut místo hodin"**

- „ceny začínají na X" (z „prices start at X") → **„nejlevnější verze stojí X / ceny začínají od X"**

- „objednávky startují / spouští (datum)" (z „orders start / open on (date)") → **„objednat půjde od…, prodej začíná…"**

- „rozdat internet / Wi-Fi" (z „hand out internet / give out Wi-Fi") → **„připojit k internetu, sdílet připojení"**



- „svítí N nitů" (z „shines / glows at N nits") → **„jas displeje dosahuje 3 000 nitů; displej má jas 3 000 nitů"**

- „displej svítí (= má podsvícení)" (z „the display glows / lights up") → **„displej má podsvícení / přední světlo"**

- „nejschopnější model" (z „our most capable model") → **„nejvýkonnější model"**

- „jezdí na baterii" (z „runs on a battery") → **„napájí ji baterie AA / funguje na baterii AA"**

- „poslat do prodeje" (z „to send to market / ship to") → **„začít prodávat / uvést na trh / začne prodávat v Evropě"**

- „vede skladem" (z „carries in stock") → **„má skladem"**

- „cena nekončí" (z „the price doesn't end there") → **„cenou náklady nekončí"**

- „nabít z kabelu" (z „charge from a cable") → **„nabíjet kabelem / přes kabel"**

- „nejvíc peněz rozhoduje" (z „what decides the most money") → **„největší vliv na cenu má"**

- „rozměry mohou rozhodnout" (z „size can make the difference") → **„mohou mít vliv"**

- „přístroj vyfoukne prach" (z „the device blows out / emits dust") → **„pustí zpátky do místnosti / propustí (filtrem) / vypustí"**

- „pracovat vzdáleně" (z „to work remotely") → **„pracovat na dálku / z domova"**

- „naše expertíza (ve významu odbornost)" (z „our expertise") → **„naše odbornost / znalosti / zkušenosti"**

- „evidence ukazuje (ve významu důkazy)" (z „the evidence shows / suggests") → **„důkazy ukazují / data naznačují"**

- „cestovní mapa (projektu, reformy)" (z „road map") → **„plán / harmonogram"**

- „vitální role / součást" (z „vital role / part") → **„zásadní role / součást"**

- „přístroj míří na náročné posluchače" (z „is aimed at / targets") → **„je určený pro náročné posluchače / hodí se pro"**

- „klíčové je vědět" (z „it's key to (know)") → **„důležité je vědět / zásadní je"**

- „zvukový zážitek" (z „audio / listening experience") → **„zvuk / poslech"**

- „jazyk prostředí pokrývá angličtinu" (z „covers English and German") → **„umí anglicky a německy / nabízí angličtinu a němčinu"**

- „jede na Matteru" (z „runs on Matter / Thread") → **„funguje přes Matter / komunikuje přes Thread"**

- „je relevantní pro" (z „is relevant for") → **„hodí se pro / týká se"**

- „získává na významu / získává využití" (z „gains importance / gains wider use") → **„je stále důležitější / najde širší uplatnění"**

- „větší sourozenec (o modelu)" (z „bigger / pricier sibling") → **„větší model / dražší varianta téže řady"**

- „audio společník" (z „audio / travel companion") → **„pojmenuj přístroj: sluchátka, reproduktor, čtečka"**

- „32 GB tvoří strop" (z „is the ceiling / cap") → **„maximum je 32 GB / víc paměti nemá"**

- „čísla sedí (= vyplatí se)" (z „the numbers add up") → **„vyplatí se / dává ekonomický smysl"**

- „přináší pohodlí" (z „brings convenience / peace of mind") → **„je pohodlnější / nemusíte se bát"**

- „čistý design" (z „clean design / clean lines") → **„jednoduchý vzhled / střídmé tvary"**

- „Uživatelé mohou" (z „users can") → **„jde / dá se / můžete"**

- „následovně (uvozuje výčet)" (z „as follows") → **„takto / dvojtečka"**

- „jsou následující:" (z „are the following") → **„jsou tyto: / jen dvojtečka"**

- „následovný postup / následujícně" (z „the following") → **„tento postup / takto"**

- „eventuálně (= nakonec)" (z „eventually") → **„nakonec / časem"**

- „kontrolovat osvětlení (= ovládat)" (z „to control") → **„ovládat / řídit"**

- „virtuálně žádný (= prakticky)" (z „virtually no / all") → **„prakticky / téměř"**

- „seriózní problém (= vážný)" (z „serious problem") → **„vážný problém"**

- „telefon přichází s (= obsahuje)" (z „comes with") → **„má / obsahuje / v balení je"**

- „Pro otevření souboru, klikněte" (z „To open the file, click") → **„Chcete-li otevřít soubor, klikněte"**

- „mnohem komplexnější (= složitější)" (z „far more complex") → **„mnohem složitější"**

- „shledat jako nemožné" (z „to find it (impossible)") → **„připadalo mi to nemožné / bylo to nemožné"**

- „referovat k" (z „to refer to") → **„odkazovat na"**

- „exekuce kódu" (z „code execution") → **„spuštění kódu / provedení příkazu"**

- „poslední dekáda (= desetiletí)" (z „decade") → **„desetiletí"**

- „adresovat problém" (z „to address an issue") → **„řešit / zabývat se / reagovat na"**

- „dává to logiku" (z „(kontaminace make sense / mít logiku)") → **„má to logiku"**

- „lehký jogurt (= light)" (z „light") → **„nízkotučný / se sníženým obsahem cukru"**

- „subjekt fotografie (= motiv)" (z „subject") → **„motiv / objekt"**

- „ultimátní (= nejlepší)" (z „ultimate") → **„nejlepší / dokonalý / definitivní"**

- „nastavení žijí v souboru" (z „lives in (a file, the cloud)") → **„je uložené v / najdete v"**

- „nákladový motor" (z „cost driver") → **„hlavní položka nákladů / nejvíc peněz jde na"**

- „na denní bázi" (z „on a daily basis") → **„denně / každý týden / pravidelně"**

- „firma je v problémech" (z „to be in trouble") → **„má problémy / je v potížích"**

- „na konci dne (= nakonec)" (z „at the end of the day") → **„nakonec / v konečném důsledku"**

- „Jste si jisti, že chcete" (z „Are you sure you want…?") → **„Opravdu chcete…?"**

- „Přečtěte si více" (z „Read more / Learn more") → **„Další informace / Číst dál"**

- „kruciální" (z „crucial") → **„zásadní / rozhodující"**

- „signaturní design / jídlo" (z „signature (dish, design)") → **„typický / charakteristický / poznávací"**

- „kompetice (= soutěž, konkurence)" (z „competition") → **„soutěž / konkurence"**

- „orchestrovat služby" (z „to orchestrate") → **„řídit / koordinovat / organizovat"**

- „designérská kolaborace" (z „collaboration (brand collab)") → **„spolupráce / společná kolekce"**

- „diseminace výsledků" (z „dissemination") → **„šíření / zveřejnění"**

- „aplikovat na pozici" (z „to apply for a job") → **„ucházet se o místo / poslat přihlášku"**

- „skvělá zkušenost (= zážitek)" (z „a great experience") → **„skvělý zážitek / dojem"**

- „věc je, že" (z „the thing is…") → **„jde o to, že / problém je v tom, že"**

- „je to, co to je" (z „it is what it is") → **„tak to prostě je / nedá se nic dělat"**

- „čelit realitě" (z „to face reality") → **„smířit se s realitou / přijmout skutečnost"**

- „zněl zklamaně" (z „he sounded disappointed") → **„z hlasu bylo slyšet zklamání / působil zklamaně"**

- „kořenové příčiny" (z „root causes") → **„základní příčiny / skutečná příčina"**

- „přinese přidanou hodnotu" (z „adds value / brings added value") → **„užitek / něco navíc (napiš co)"**

- „stále více důležitější" (z „more and more important") → **„stále důležitější"**

- „považovat jako" (z „to consider as") → **„považovat za"**

- „outdoor kamera" (z „outdoor camera / activities") → **„venkovní kamera / venkovní aktivity"**

- „patetický (= ubohý)" (z „pathetic") → **„ubohý / žalostný / mizerný"**

- „kid-friendly / pet-friendly" (z „kid-friendly, pet-friendly, eco-friendly") → **„vhodný pro děti / pro zvířata / šetrný k přírodě"**

- „must-have doplněk" (z „a must-have") → **„nezbytný / povinná výbava"**

- „chill-out zóna" (z „chill-out zone") → **„odpočinková zóna / koutek na odpočinek"**

- „adults only hotel" (z „adults-only hotel") → **„hotel jen pro dospělé"**

- „nosí prokliky / návštěvnost" (z „to bring clicks / traffic") → **„posílá, přivádí, získává"**

- „dá Androidu displej (aplikace dá zařízení vzhled/funkci)" (z „gives Android a display / gives your phone a look") → **„napodobí na Androidu displej; Android s ní vypadá jako…; přidá do telefonu funkci"**

- „přepínač čeká v nastavení (funkce čeká v menu)" (z „the most important switch awaits in the settings") → **„najdete v nastavení; je v nastavení"**

- „dole leží číselník (prvek rozhraní leží/sedí)" (z „the keypad sits / lies at the bottom") → **„dole najdete číselník; dole je číselník; dole se nachází"**

- „vývod sedí nízko u země" (z „the outlet sits low to the ground") → **„vývod je nízko u země"**

- „sloupec nese štítkovou kapacitu" (z „the column carries the rated capacity") → **„sloupec uvádí štítkovou kapacitu"**

- „hmotnost dělá na pohodlí nejvíc" (z „makes the most difference") → **„pohodlí nejvíc ovlivní hmotnost"**

- „čidlo to říká otevřeněji" (z „the sensor / the data / the datasheet says") → **„čidlo to označuje / z dat vyplývá / v datasheetu stojí"**

- „výrobce / značka píše parametr" (z „the manufacturer says / lists 10 kPa") → **„výrobce uvádí / udává 10 kPa"**

- „účinek nesou suroviny" (z „the effect is carried by / these ingredients carry the effect") → **„za účinkem stojí, účinné jsou hlavně"**

- „pleť pne" (z „skin feels tight") → **„pleť je napjatá, pleť se napíná, pocit pnutí"**

- „kapsle nese 425 mg" (z „each capsule carries 425 mg") → **„kapsle obsahuje 425 mg, v kapsli je 425 mg"**

- „odvlhčovač dá litry (přístroj dá výkon/vodu)" (z „the dehumidifier gives 20 litres / gives half the output") → **„zvládne, odvlhčí, dostane ze vzduchu"**

- „práce teče" (z „how work flows") → **„jak práce probíhá / jak u vás práce postupuje"**

- „zjistíme na krátkém hovoru" (z „we will find out on a short call") → **„při krátkém hovoru / v krátkém telefonátu / po telefonu"**

- „pojďme probrat" (z „let's discuss") → **„probereme spolu / proberme"**

- „srozumitelně napříč kanály" (z „across channels") → **„ve všech kanálech / všude, kde je značka vidět"**

- „rezervovat hovor" (z „book a call") → **„domluvit si konzultaci / vybrat termín / sjednat schůzku"**

- „píšete od nuly" (z „to write / build from scratch") → **„pokaždé znovu / od začátku / úplně nově"**

- „výtka míří" (z „the criticism is aimed at / targets") → **„výtka se týká"**

- „otevře předobjednávky" (z „opens preorders") → **„předobjednat půjde od… / začne přijímat předobjednávky"**

- „tlak nic nerozlišuje" (z „pressure barely differentiates") → **„tlak se skoro neliší"**

- „výrobce řekl cenu" (z „the company said the price") → **„cenu neuvedl / nezveřejnil, cena zatím není známá (firma nemluví)"**

- „přední světlo" (z „front light") → **„podsvícení / podsvícený displej"**

- „displej ukáže N barev" (z „the display shows N colors") → **„vykreslí / umí vykreslit N barev"**

- „za své peníze dostanete" (z „for your money you get") → **„za tu cenu dostanete / v balení najdete"**

- „titul odešel (z nabídky)" (z „the title left (Netflix)") → **„Netflix titul stáhl / titul už není dostupný / zmizel z nabídky"**

- „delit_se_o_silnici" (z „share the road") → **„brát ohled na ostatní na silnici / jezdit ohleduplně"**

- „těsto stojí na špaldové mouce" (z „the dough is built on") → **„těsto je ze špaldové mouky / základem je špaldová mouka"**

- „přístroj si vezme N W" (z „the device takes / draws N W") → **„„má příkon N W“ / „odebírá N W“"**

- „vyhrazeny-reproduktor" (z „dedicated speaker") → **„samostatný reproduktor / reproduktor určený pro (řeč)"**

- „dotaz / stránka sedí na N. místě / na pozici N" (z „the query sits at position N / ranks Nth") → **„je na N. místě / web je na dotaz N. / má pozici N"**

- „servírovat obrázky ve WebP" (z „to serve images in WebP") → **„dodávat ve WebP / posílat prohlížeči ve WebP"**

- „vypisovat kanonizaci / og značku (= generovat)" (z „to output the canonical / a meta tag") → **„generovat / uvádět"**

- „jdou ve stejném pořadí" (z „the sections go in the same order") → **„následují ve stejném pořadí"**

- „stránky přijímají návštěvníky" (z „pages receive visitors (from Google)") → **„na stránky chodí návštěvníci / stránek, na které chodí návštěvníci"**

- „web dostává kliknutí" (z „the site gets / receives clicks") → **„web získává kliknutí / z Google přichází N kliknutí"**

- „most (Hue Bridge)" (z „bridge") → **„řídicí jednotka, nebo Hue Bridge / Bridge Pro"**

- „obvyklí podezřelí" (z „the usual suspects") → **„nejčastější příčiny / obvyklí viníci"**

- „persona dostává značku v N odpovědích" (z „sellers get Knihobot in 16 of 20 answers") → **„u persony se značka objevila v N odpovědích / AI personě značku nabídla"**

- „persona vidí značku v N odpovědích" (z „the title hunter sees Bookbot in only 1 of 6 answers") → **„personě AI značku nabídla jen v N odpovědích / u persony značka zazněla"**

- „první běh vrátil odpovědi" (z „the first run returned answers for 10 prompts") → **„první běh přinesl odpovědi"**

- „nakoupit od prodejců" (z „to shop from vendors") → **„koupíte přímo od prodejců / prodejci tu nabízejí"**

- „akci zařazuje do města" (z „to schedule an event (in a city)") → **„akci tu pořádá / koná se tu pravidelně"**

- „6 hodin zapnuto a 18 vypnuto" (z „on a timer: 6 hours on, 18 hours off") → **„časovač, který nechá světla 6 hodin svítit a na 18 hodin zhasne"**

- „LED v teplé bílé" (z „140 LEDs in warm white") → **„140 teple bílých LED"**

- „světla s 8 funkcemi" (z „string lights with 8 functions") → **„8 světelných režimů"**

- „doplnit energii akumulátoru přes USB" (z „top up the battery via USB-C") → **„dobijete přes USB-C"**

- „přihlásit do Wi-Fi" (z „sign in to Wi-Fi") → **„připojit k Wi-Fi"**

- „X dělá rozdíly (= způsobuje)" (z „X makes the difference / X drives the differences") → **„liší se hlavně v X / rozdíl způsobuje X"**

- „čas padá na X" (z „the time goes to X / time is spent on X") → **„většinu času zabírá X / nejvíc času připadá na X"**

- „barva nese identitu" (z „the colour carries the identity") → **„barva slouží k identitě / vyjadřuje identitu"**

- „síla odkazů teče" (z „link equity flows") → **„přechází, šíří se, předává se"**

- „stránka sbírá zobrazení / odkazy" (z „to collect / pick up impressions") → **„má, získává, získala"**

- „rozbité odkazy" (z „broken links") → **„nefunkční odkazy, odkazy na neexistující adresy"**

- „Kolik X vydrží, závisí na Y (tázací věta jako podmět)" (z „How much X can hold depends on Y / How long X lasts depends on Y") → **„podmětem je podstatné jméno měřené veličiny: „Nosnost zavěšené skříňky závisí na materiálu zdi“, „Životnost potahu závisí na praní“ (a „unese“ místo „vydrží“, když jde o zátěž)"**

- „od N zákazníků má hodnocení" (z „rated X from N customers") → **„podle N zákazníků má hodnocení / N zákazníků ohodnotilo"**

- „platit za to <činností> (daň za výhodu)" (z „you pay for it with X / the trade-off is X") → **„za to musíte X; daní za to je X"**

- „kusy dají stěnu (díly dají rozměr/sestavu)" (z „three of these give you a 120 cm wall") → **„ze tří takových postavíte stěnu; tři takové vedle sebe měří 120 cm"**

- „robot dostal chybu serveru" (z „Googlebot received a server error") → **„robot narazil na chybu serveru / server mu vrátil chybu"**

- „je pro vás, když" (z „is for you if") → **„vyberte si ho, když / hodí se vám, když"**

- „živá hodnota / ověřeno živě (= aktuální, přímo v systému)" (z „live value / verified live / live theme") → **„aktuální hodnota, ověřeno přímo v obchodě, aktivní motiv"**

- „přebije všechno ostatní" (z „will outweigh / override everything else") → **„zastíní / zkreslí všechno ostatní"**

- „vstoupit do analýzy (o datech)" (z „entered the analysis") → **„zahrnul jsem do analýzy / do analýzy se dostal"**

- „sekce/soubor drží (obsah)" (z „the section holds instructions") → **„obsahuje, je v něm"**

- „z běhu na běh" (z „from run to run") → **„při každém běhu, od běhu k běhu"**

- „agenti startují" (z „agents start fresh / start with") → **„agenti začínají"**

- „nejste v tom sami" (z „you're not alone (in this)") → **„podle dat to tak má víc lidí / není to jen váš dojem"**

- „přehled pokrývá aktivity" (z „covers N activities") → **„zahrnuje / obsahuje"**

- „vyzrálé týdny / kohorty (o datech)" (z „mature weeks / cohorts") → **„uzavřené týdny / týdny s úplnými daty"**

- „dřevo dostanete na linku (get X onto/into Y)" (z „get wood onto your worktop") → **„dřevo do kuchyně doplníte"**

- „trend dejte na věci / dávat trendové prvky do" (z „put the trend on / put trend elements into") → **„módní barvu volte u věcí, trendy se řiďte u doplňků"**

- „vyhledávání plní bot (= obstarává)" (z „those are served / fulfilled by the bot") → **„obstarává, vyřizuje"**

- „požadavky stály backend N s" (z „requests cost the backend N seconds") → **„zabraly backendu N s, zatížily backend"**

- „trend z jednoho dne nedělám" (z „I'm not making a trend out of one day") → **„trend z toho nevyvozuji"**

- „kdo hledá recept, ať začne tady" (z „anyone looking for a recipe should start here") → **„hledáte-li recept, začněte touhle verzí"**

- „začněte tady" (z „start here") → **„tohle je pro vás / sáhněte nejdřív po…"**

- „stránka je / není cílem (pro dotaz)" (z „the page is (not) the target for the query") → **„na dotaz má odpovídat stránka X; stránka se pro trh nehodí"**

- „ceník nese cenu / stránka nese téma" (z „the price list carries the price / the page carries the topic") → **„ceník uvádí jen cenu; téma má stránka už v titulku"**

- „stránka dostává nové sekce" (z „the page gets four new sections") → **„na stránku přidávám / navrhuji čtyři nové sekce"**

- „hledanost táhne (jazyk, trh)" (z „English drives most of the search volume") → **„nejvíc hledanosti připadá na angličtinu"**

- „velký obraz (= širší souvislosti)" (z „the big picture") → **„širší souvislosti / celkový pohled / v širších souvislostech"**

- „dát (něco) na taxametr" (z „put (something) on the meter") → **„zpoplatnit / začít účtovat za"**

- „tvrzení nese obraz / obraz nese tvrzení" (z „the image carries the claim") → **„za tvrzení se počítá i obrázek; i obrázek něco tvrdí"**

- „vedle obou leží levnější varianta (o nabídce zboží)" (z „next to both sits a cheaper version") → **„obě novinky mají v nabídce levnější obdobu stejné velikosti / ve stejné velikosti koupíte i levnější kus"**

- „pohovka se nově rozkládá (= přibyla rozkládací verze)" (z „the sofa now folds out") → **„pohovka má nově rozkládací verzi / přibyla rozkládací verze; model, který čtenář zná, se nezměnil"**

- „lůžko si vezme místo (o věcech)" (z „the bed takes up space") → **„lůžko zabere místo / pohovka zabere víc místa, i když je složená"**

- „tříměsíční okno (= období)" (z „a three-month window") → **„tříměsíční období / období od–do"**

- „otevřená závada (= nevyřešená)" (z „open issue") → **„nevyřešená / dosud neopravená závada"**

- „investovat jako anděl" (z „invest as an angel") → **„jako andělský investor podpořil (startupy)"**

- „obchod na to upozorňuje sám" (z „the shop itself warns about it") → **„upozorňuje na to i obchod; „sám“ vypustit"**

- „překlad by poptávku minul" (z „would miss part of the demand") → **„přijdete o část poptávky"**

- „měřit výsledek proti Německu" (z „measure the result against Germany") → **„porovnávat výsledek s Německem"**

- „web mluví česky" (z „the website speaks Czech") → **„web je v češtině; web má českou verzi"**

- „vede bydlení" (z „leads Home (at a company)") → **„má na starosti bydlení"**

- „dodá humor" (z „adds humour to") → **„vnese trochu vtipu / odlehčí"**

- „má dostupnou podobu v…" (z „has an accessible version in clay") → **„seženete jako hliněnou; koupíte i hliněnou"**

- „nedokonalosti, které přicházejí s věkem (o věcech)" (z „imperfections that come with age") → **„nedokonalosti, které na věcech zanechá čas"**

- „krátké dny znamenají méně…" (z „short days mean less charge") → **„za krátkých dnů se baterie nabijí méně"**

- „neopěvovaný hrdina" (z „unsung hero") → **„nedoceněný, přehlížený"**

- „pokoj působí rušně" (z „the room feels busy") → **„působí přeplněně, zahlceně"**

Seznam doplňuj, jakmile na další kalk narazíš.
