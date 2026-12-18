# FeedBridge

Medzistupeň medzi WooCommerce produktovým feedom a Metou (Commerce Manager). Berie feed vygenerovaný Woo pluginom, aplikuje pravidlá na úrovni projektu (1 projekt = 1 eshop), voliteľne vyrobí obrázky s novým pozadím a vystaví upravený feed na verejnej URL, ktorú si Meta sťahuje ako naplánovaný feed.

Používateľ (Nowera) je WordPress/Woo vývojár a robí reklamy klientom, takže nástroj musí zvládať viac klientskych eshopov. Komunikácia a UI sú po slovensky.

## Príkazy

```bash
npm install
npm test                  # test/run.js (pipeline + obrázky) a test/api.js (HTTP vrstva); bez internetu a kľúčov
ADMIN_PASSWORD=x PUBLIC_URL=http://localhost:3000 npm run dev
```

Node >= 22.13 (používa vstavaný `node:sqlite`, bez natívnych závislostí okrem `sharp`). Spúšťaj s `--no-warnings`, `node:sqlite` vypisuje experimental warning.

## Architektúra

```
src/server.js          Express: verejné /feeds/:slug.xml a /img/*, admin /admin + /api za Basic auth
src/db.js              SQLite: projects (config ako JSON), runs (log + súhrn, max 100 na projekt)
src/config.js          env konfigurácia + defaultProjectConfig()
src/runner.js          triggerRun() (zámok na projekt) + scheduler (tick každú minútu)
src/feed/parse.js      RSS 2.0 / Google Merchant -> objekty (odstraňuje g: prefix)
src/feed/rules.js      pravidlový engine, podmienky, šablóny, validácia pre Metu
src/feed/xml.js        serializácia späť do RSS s g: prefixom
src/feed/pipeline.js   previewProject() (bez obrázkov) a runProject() (plný beh, atomický zápis feedu)
src/images.js          vystrihnutie produktu (whitekey/removebg/rembg), pozadie, kompozícia, cache
public/                admin UI (vanilla JS, bez buildu)
```

Dáta: `DATA_DIR/feedbridge.db`, `feeds/<slug>.xml`, `images/<slug>/<hash>.jpg`, `cache/{orig,cutouts,bg}`.

## Dôležité rozhodnutia a invarianty

- Pravidlá sú usporiadaný zoznam (`config.rules`), typy: `exclude set replace clean_html truncate price remove`. Každé má voliteľné `when` (AND podmienky). Pridanie typu = `rules.js` (applyRules) + `RULE_TYPES`/`ruleBody` v `public/app.js`.
- Vstupný formát je zámerne len RSS 2.0 (to generujú Woo pluginy). Vnorené polia (`shipping`) a opakované (`additional_image_link`) sa zachovávajú.
- Zlyhaný beh NESMIE prepísať posledný dobrý feed: feed sa zapisuje cez `.tmp` + rename a až po úspešnom spracovaní; prázdny zdroj je chyba.
- Obrázky: výrez produktu sa cacheuje zvlášť (`cache/cutouts`, kľúč = URL + provider), výsledný JPEG podľa hashu všetkých nastavení. Zmena pozadia teda nevolá remove.bg znova. Nepoužívané súbory sa po behu mažú (`pruneImages`).
- Výstupné obrázky majú min. 500 px (požiadavka Mety).
- `image_link` vo výstupe ukazuje na `PUBLIC_URL/img/...`, preto musí byť `PUBLIC_URL` verejná HTTPS adresa.
- Admin API používa Basic auth (`ADMIN_USER`/`ADMIN_PASSWORD` + ďalší ľudia v `ADMIN_USERS` ako `meno:sha256(hesla)` oddelené čiarkou); `/feeds` a `/img` sú verejné.
- Poistka poklesu (`config.safety.maxDropPct`, default 50, 0 = vypnuté, rovnako ako `drop_guard` v nwr-product-feeds): beh porovná počet unikátnych ID s publikovaným feedom ešte pred obrázkami. Pri 0 ID alebo väčšom poklese hodí `GuardError`, takže feed sa neprepíše. Meta v režime „nahradiť“ by chýbajúce produkty zmazala. Obísť sa dá len manuálne cez `POST /run {force:true}` (UI sa pýta); scheduler nikdy.
- Slug sa po vytvorení nemení (PUT vráti 409), lebo na ňom visí URL feedu v Mete.
- Na konci `applyRules` sa `availability` normalizuje na hodnoty Mety (`in_stock` → `in stock`, `backorder` → `available for order`). Podmienky nad `availability` akceptujú oba zápisy. `condition` je povinné, `brand/gtin/mpn` je len odporúčanie (`checkItem().warnings`).
- Obrázky: ten istý súbor sa vyrába len raz (`once()` v images.js) a všetko sa zapisuje cez `writeAtomic`. Varianty so spoločnou fotkou tak neplatia remove.bg viackrát.
- Jeden proces nad DB: pri štarte `recoverStaleRuns()` označí behy `running` ako `error`.
- Všetko, čo sa sťahuje z dát (zdrojový feed, `image_link`, URL pozadia), ide cez `safeFetch` v `src/net.js`: blokuje interné adresy aj po presmerovaní a pri spájaní, má strop veľkosti. Adresy z vlastnej konfigurácie (`REMBG_URL`, `NOTIFY_WEBHOOK_URL`) idú bežným `fetch`. Lokálne a v testoch `ALLOW_PRIVATE_FETCH=1` alebo `FETCH_ALLOW_HOSTS=host:port`.
- Originály sa po `ORIG_CACHE_HOURS` overujú podmieneným GET; kľúč výrezu aj výstupu je odtlačok OBSAHU originálu, nie URL. Vymenená fotka pod rovnakou URL tak dostane nový obrázok.
- `pruneImages` nemaže hneď: použitým súborom obnoví čas, nepoužívané zmaže po `IMAGE_RETENTION_DAYS` (Meta môže mať starú URL ešte v načítanom feede). `pruneCache` raz denne.
- `images.mode`: `cutout` (výrez), `photo` (celá fotka ako karta), `auto` (podľa bielych okrajov). Reálne katalógy miešajú produktové a lifestyle fotky.
- Knižnica pozadí: `DATA_DIR/assets`, API `/api/assets` (PUT surové telo, validácia cez sharp). Pozadie `{type:'image', asset:'nazov.jpg'}`.
- Upozornenia (`src/notify.js`): webhook len pri ZMENE stavu behu (chyba, poistka, zotavenie).
- Nasadenie: `deploy/compose.yml` (Traefik labels, sieť `root_default`), image z GHCR cez `.github/workflows/ci.yml`.
- Exportné profily (`config.profiles[]`: id, slug, name, channel `meta|google`, enabled, imageMode `project|original`, rules): jeden beh stiahne zdroj raz a každému zapnutému profilu zapíše vlastný feed `/feeds/<slug profilu>.xml`. Pravidlá = pravidlá projektu + pravidlá profilu, na konci normalizácia a validácia pre kanál (`CHANNELS` v rules.js). Projekt bez profilov dostane pri čítaní predvolený `{id:'main', slug: slug projektu}`, takže stará URL platí ďalej.
- Slug profilu je po uložení nemenný a jedinečný naprieč všetkými projektmi aj profilmi (`readProfiles`, `slugTaken`). Zmazaný profil = zmazaný feed. Počas behu sa profil ani projekt zmazať nedá (409).
- Google profil dostáva VŽDY pôvodnú fotku (`imageModeOf`), nikdy vygenerovanú grafiku. Až budú šablóny, čisté šablóny sa môžu povoliť, promo nikdy.
- Poistka poklesu je na profil. Zastavený profil ostatné nezastaví; výsledok je v `summary.profiles[slug]`, súhrnne `summary.error/guard/guardProfiles`. `runProject` vyhadzuje chybu len pri zlyhaní zdroja. `force` = `true` alebo zoznam slugov.
- Obrázky zdieľajú všetky profily projektu (`images/<slug projektu>/`); pri upratovaní sa rátajú aj obrázky zo zverejnených feedov profilov, ktoré tento raz nezapísali.
- História konfigurácie: tabuľka `config_versions` (posledných 30), obnovenie vracia pravidlá a nastavenia, zoznam profilov a ich URL necháva.
- Magnific API (`src/magnific.js`, `MAGNIFIC_API_KEY`, hlavička `x-magnific-api-key`): provider výrezu `magnific` a generovanie pozadí do knižnice (`POST /api/assets/generate`). API si fotku sťahuje samo z URL a nevie WebP, preto verejná cesta `/src/<odtlačok>.jpg` (originál z cache ako JPEG).
- Režim `auto`: biely okraj = výrez vždy; pri AI provideroch (rembg, magnific, removebg) aj jednofarebný štúdiový okraj (podiel pixelov okraja blízko mediánu ≥ 0,8). Lifestyle fotka ostáva celá.
- Cenový badge (`src/badge.js`, `src/text.js`): vrstva na pôvodnej fotke (`images.base: 'photo'`), výmena pozadia (`'background'`) je voliteľná a badge vie ležať aj na nej. `resolveBadge()` rozhodne, či položka badge dostane (zľava v platnosti, rovnaká mena, `minDiscount`, `when`) a vráti celý vzhľad; ten ide do kľúča cache, takže zmena ceny, farby či textu = nový súbor a nová URL. Zmena vzhľadu v kóde = zvýšiť `BADGE_VERSION`.
- Text sa kreslí ako krivky z pribalených fontov (`src/fonts`, OFL, latin + latin-ext) cez opentype.js. V Docker image nie sú systémové fonty, `<text>` v SVG by sa nevykreslil.
- Presety: `card` (karta v rohu, leží na fotke) a `strip` (pás; pri pôvodnej fotke je to päta POD fotkou, fotku nezakrýva). Rozmery sú ladené na čitateľnosť na dlaždici ~150 px: nová cena 116-124 px pri plátne 1080, stará ~60 %, rovná čiara, žiadne prechody.
- Farby badge sú odkazy na značku projektu (`config.brand`: primary, accent, font) alebo vlastný hex; nečitateľnú kombináciu renderer nahradí kontrastnou a vráti poznámku. Farby aj text idú do SVG len cez validáciu (hex) a krivky, nikdy ako surový reťazec.
- Stará konfigurácia bez `images.base` = výmena pozadia (správanie sa nemení), nový projekt = pôvodná fotka. Bez badge a bez `applyToAll` sa obrázok produktu vôbec nemení.
- Prečiarknutá cena sa berie z `badge.referenceField` (default `price`). Právne má ísť o najnižšiu cenu za 30 dní pred zľavou; nástroj ju nevie zistiť, musí prísť zo zdroja.
- Jeden výpočet ceny pre všetko: `resolvePricing()` v rules.js (predajná cena, referenčná cena, skutočná zľava a zľava zaokrúhlená NADOL, platnosť `sale_price_effective_date`, rovnaká mena). Používa ho podmienka `discount_pct`, akcie aj obrázok. Akcie mu posielajú polia cien z nastavenia badge a okamih behu (`ctx`), aby sa nerozišli s tým, čo je na obrázku.
- Layout 1-3 (`LAYOUTS` v badge.js) sú podľa návrhu vo Figme (plátno 1400 široké, Inter): miery sú v jednotkách návrhu `u = W/1400`, text je zadaný veľkosťou písma a boxy majú výšku riadka ako v CSS (`lineMetrics`). Cena, zľava a akcia sa rozhodujú nezávisle (akcia bez zľavy = len štítok; skryté ceny = štítok a zľava). Prvky majú vlastné farby (`badge.elements`), farbu štítku a prechodu určuje akcia. Pevne zvolený text sa nemení, pri slabom kontraste sa doladí podklad (`tuneBackground`). Pôvodná cena je zámerne o stupeň väčšia a tučnejšia než v návrhu. Pôvodné presety `card` a `strip` ostávajú (verzia specu 1, ich obrázky sa neprerábajú).
- Akcie (`src/campaigns.js`, `config.campaigns`): názov, farba, voliteľne dátum od-do (dni v čase Europe/Bratislava), šablóna a podmienky. Bez podmienok platí akcia len pre ručne priradené produkty. Poradie v zozname = priorita pri podmienkach. Akcia po dátume zmizne pri najbližšom behu; plánovač pri zmene dňa spustí beh hneď (`hasBoundary`, porovnáva sa s `summary.at`).
- Nastavenia produktov: `config.products[zdrojové id]` a `config.groups[item_group_id]` (celý produkt vrátane budúcich variantov). Variant prebíja skupinu po položkách; výslovné predvoľby (`campaign:'auto'`, `layout:'default'`, `prices:'show'`) existujú práve na to. Poradie: produkt > akcia > projekt. Ručne priradená akcia, ktorá neplatí, znamená žiadnu akciu. Kľúče sú ID z feedu: čítať cez `own()`, nikdy `map[id]` (ID „constructor“).
- Profil `imageMode`: `project` (s cenami a akciami), `percent` (akcia a % bez cien), `clean` (upravený formát bez grafiky), `original`. Vizuál sa dá zvoliť pre každý kanál; Google a ChatGPT majú predvolene `original` a staré záznamy bez `imageModeVersion: 2` ostávajú pri `original` (kedysi bol pevný, uložená hodnota sa ignorovala). UI pri Google promo vizuáli varuje (Merchant Center zamieta promo text na hlavnom obrázku). Nastavenia produktov sa do `clean` a `original` profilov nedostanú.
- Každý zápis projektu (PUT, `/assign`, obnovenie) musí niesť `rev`, s ktorým klient projekt načítal; inak 409. `/assign` mení len `products`/`groups` nad uloženým stavom, jedným zápisom a jedným záznamom v histórii.
- Kanál `chatgpt` (OpenAI Product Feed Spec, `src/feed/openai.js`): výstup `/feeds/<slug>.jsonl.gz` (jeden JSON riadok na variant, gzip), súbor sa určuje cez `feedNameOf/feedFileOf` v pipeline.js, nikdy natvrdo `.xml`. Položky v pipeline majú stále polia Google/Meta, na formát OpenAI sa prevádzajú až pri zápise. OpenAI si feed nesťahuje (push cez SFTP po schválení), preto tlačidlo Stiahnuť. Ten istý feed je aj ako CSV na `/feeds/<slug>.csv` a `.csv.gz` (prevod zo zverejneného jsonl.gz pri požiadavke): Ads Manager v ChatGPT berie CSV, poradie stĺpcov ako príklad OpenAI, `is_ads_eligible` z `openai.ads`. Profil nesie `openai` (seller_name povinný, inak profil zlyhá; vrátenie tovaru, krajina). Obrázky vždy pôvodné; ne-JPEG/PNG hlavná fotka ide cez `/src/<odtlačok>.jpg` a `pruneCache` drží originály, na ktoré odkazuje zverejnený jsonl.gz. Zmena kanála profilu zmaže súbor v starom formáte a počas behu sa nedá (409). `listing_has_variations` len s `variant_dict` (farba, veľkosť, materiál, vzor, `additional_variant_attribute`).
- Profil môže mať `campaign` (id akcie): všetky jeho produkty dostanú túto akciu (v rámci jej dátumov), ostatné profily nie; `resolveCampaign(..., forced)`. Vizuál `campaign` = len štítok akcie (bez cien aj bubliny so zľavou, `hidePill`). Umiestnenie štítku (Layout 1): `badge.elements.campaign.position` a prepis v profile `tagPosition` (`auto` | rohy); `auto` do specu nejde, aby sa staré obrázky neprerábali. Štítok sa vyhne zľave (pod ňu) aj cenám (nad ne / vedľa).
- Umiestnenie prvkov Layoutu 1-3: `badge.elements.price.position` (celý cenový blok, pôvodná cena nad novou) a `badge.elements.discount.position` (`auto` | rohy; `auto` do specu nejde → `pricePos`/`pillPos` len pri zmene). Prvky v jednom rohu sa skladajú od okraja (hore zľava → ceny → akcia, dole ceny → zľava → akcia, medzera 24u). Protiľahlé rohy, ktoré sa nezmestia vedľa seba, riešia `start` (roh bez cien ustúpi nad/pod ceny) a `reserved()` (štítok/názov akcie sa zúži). `layoutBoxes()` vracia obdĺžniky prvkov; test overuje, že sa pri žiadnej kombinácii rohov neprekrývajú. Predvolené rozloženie musí ostať pixelovo zhodné.
- Karta a pás: `badge.labelMode` `inside` (štítok akcie v karte, pôvodné) | `separate` (samostatný štítok `spec.tag` v rohu `badge.labelPosition`, prepis profilom `tagPosition`; auto = opačná strana než karta/pás). `separateTag()` sa vyhne karte/pásu (`blockRect`, posun nad/pod ne), farba = farba akcie, pevný štítok má podklad karty. Bez ceny (skryté ceny, bez zľavy) ostane samotný štítok len pri akcii (`now: null`, pás sa nepridá). Pri `inside` sa spec nemení.
- MCP nástroje (`mcp/server.js`, stdio, registrované cez `~/nowera-private/feedbridge/mcp.sh`): API cez Bearer `API_TOKEN` (zoznam oddelený čiarkou, každý človek vlastný token ≥16 znakov; len /api, nie /admin). Zmeny v dvoch krokoch: `POST /api/projects/:id/changes {rev, ops}` (src/changes.js `applyOps`, typované operácie, nič neukladá, vráti zhrnutie a dopad na každý feed počítaný v `impact-worker.js` s časovým limitom) → `POST /api/changes/:id/apply` (uloží presne pripravený stav cez `saveProject`, len ak sa `rev` nezmenil a slugy sú stále voľné). Pripravené zmeny žijú v pamäti 30 minút. Regex z MCP prejde `safeRegex` (žiadne opakované skupiny).
- Výber produktov profilu `selection` (`all` | `ids` + `groups` | `filter` s podmienkami) sa uplatní po pravidlách (`selector` v pipeline.js); ID sa porovnávajú so zdrojovým ID a skupinou variantov. Pravidlá majú trvalé `id` jedinečné v celom projekte (`normalizeRules`), staré dostanú deterministické z obsahu a poradia. Operátor `nin` = nie je v zozname.
- Plátno pôvodnej fotky má pomer strán `images.ratio` (1:1 predvolený, 4:5, 7:8); výmena pozadia je vždy štvorec.

## Pasce (už raz zaúčali)

- sharp: po `.blur()` vracia raw buffer 3 kanály aj pri 1-kanálovom vstupe, treba `.extractChannel(0)` (inak je alfa maska rozbitá do pruhov).
- Express handlery obaľuj cez `wrap()`, ktorý zachytí aj synchrónne chyby; validačné chyby hádž ako `HttpError(status, msg)`.
- `fast-xml-parser` s `parseTagValue:false`, aby ID-čka ako `00123` neprišli o nuly.

## Čo je overené a čo nie

Overené automaticky: parsovanie, všetky typy pravidiel, labely, ceny, vylúčenie, výstupný XML, whitekey výrez a kompozícia, cache druhého behu, podmienené pozadia, API (auth, CRUD, beh, verejný feed/obrázky, path traversal, zlyhanie zdroja).

NEoverené: vzhľad a ovládanie admin UI v prehliadači (iba syntax + že sa servíruje), provider `removebg` a `rembg` proti reálnym službám, Docker build, import výstupného feedu do reálneho Meta katalógu, beh s reálnym feedom z Woo pluginu klienta.

Pozri `HANDOFF.md` pre stav práce a ďalšie kroky.
