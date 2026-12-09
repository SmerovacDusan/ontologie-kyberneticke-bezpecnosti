# Ontologie kybernetické bezpečnosti

## Obsah
1. [O projektu](#o-projektu)
2. [Použité technologie](#použité-technologie)
3. [Struktura ontologie](#struktura-ontologie)
4. [Objektové vlastnosti](#objektové-vlastnosti)
5. [Datové vlastnosti](#datové-vlastnosti)
6. [Praktický příklad: phishingový útok](#praktický-příklad-phishingový-útok)
7. [Struktura repozitáře](#struktura-repozitáře)
8. [Jak ontologii otevřít](#jak-ontologii-otevřít)
9. [Možnosti dalšího rozšíření](#možnosti-dalšího-rozšíření)
10. [Omezení projektu](#omezení-projektu)

## O projektu

Tento projekt představuje vlastní návrh ontologie kybernetické bezpečnosti vytvořený v programu **Protégé** pomocí jazyka **OWL (Web Ontology Language)**.

Cílem projektu je modelovat základní prvky kybernetické bezpečnosti, jejich vlastnosti a vzájemné vztahy. Ontologie umožňuje strukturovaně reprezentovat informace o aktivech, hrozbách, útočnících, zranitelnostech, útocích, rizicích a bezpečnostních opatřeních.

Součástí projektu je také praktický příklad phishingového útoku na firemní e-mailový účet.

## Použité technologie

- **Protégé** – nástroj pro tvorbu a správu ontologií.
- **OWL (Web Ontology Language)** – jazyk pro reprezentaci ontologií.
- **RDF/XML** – formát pro ukládání ontologie.

## Struktura ontologie

Ontologie obsahuje osm hlavních tříd, které reprezentují základní prvky kybernetické bezpečnosti.

### Hlavní třídy

| Třída | Popis |
|---|---|
| Aktivum | Prostředek nebo informace, které je potřeba chránit. |
| Hrozba | Potenciální nebezpečí pro aktivum. |
| Utocnik | Subjekt, který provádí škodlivou činnost. |
| Zranitelnost | Slabina, kterou lze využít k provedení útoku. |
| Utok | Konkrétní škodlivá činnost zaměřená na aktivum. |
| Riziko | Možnost vzniku negativního dopadu na organizaci. |
| BezpecnostniOpatreni | Opatření sloužící k ochraně aktiv a omezení rizik. |
| BezpecnostniIncident | Událost, která narušuje bezpečnost informací nebo systémů. |

### Podtřídy

| Nadřazená třída | Podtřídy |
|---|---|
| Aktivum | Hardware, Software, Data, UzivatelskyUcet |
| Hrozba | Phishing, Malware, DDoS |
| Zranitelnost | SlabeHeslo, NedostatecneBezpecnostniPovedomi |
| BezpecnostniOpatreni | DvoufaktoroveOvereni, SkoleniZamestnancu, Firewall |

### Struktura tříd v programu Protégé
![Ukázka stromu tříd v programu Protégé](images/classes.png)

## Objektové vlastnosti

Objektové vlastnosti definují vztahy mezi jednotlivými třídami a instancemi.

| Vlastnost | Doména | Obor hodnot | Význam |
|---|---|---|---|
| ciliNa | Hrozba | Aktivum | Hrozba cílí na aktivum. |
| provadi | Utocnik | Utok | Útočník provádí útok. |
| zneuziva | Utok | Zranitelnost | Útok využívá zranitelnost. |
| ovlivnuje | Utok | Aktivum | Útok ovlivňuje aktivum. |
| zpusobuje | Utok | BezpecnostniIncident | Útok způsobuje bezpečnostní incident. |
| zvysujeRiziko | Zranitelnost | Riziko | Zranitelnost zvyšuje riziko. |
| chrani | BezpecnostniOpatreni | Aktivum | Bezpečnostní opatření chrání aktivum. |
| snizujeRiziko | BezpecnostniOpatreni | Riziko | Opatření snižuje riziko. |
| vedeK | BezpecnostniIncident | Riziko | Incident vede k riziku. |

### Objektové vlastnosti v programu Protégé
![Ukázka objektových vlastností v programu Protégé](images/object_properties.png)

## Datové vlastnosti

Datové vlastnosti slouží k ukládání konkrétních hodnot jednotlivých instancí.

| Vlastnost | Doména | Datový typ | Význam |
|---|---|---|---|
| maPopis | owl:Thing | xsd:string | Textový popis libovolné instance ontologie. |
| maUrovenRizika | Riziko | xsd:string | Úroveň rizika. |
| maZavaznost | BezpecnostniIncident | xsd:integer | Číselné vyjádření závažnosti incidentu. |
| jeAktivni | BezpecnostniOpatreni | xsd:boolean | Informace o aktivním stavu opatření. |

## Praktický příklad: phishingový útok

Pro demonstraci fungování ontologie byl vytvořen modelový scénář phishingového útoku na firemní e-mailový účet.

### Vytvořené instance

| Třída | Instance |
|---|---|
| UzivatelskyUcet | FiremniEmailovyUcet |
| Phishing | PhishingovaHrozba |
| Utocnik | Utocnik01 |
| NedostatecneBezpecnostniPovedomi | NizkeBezpecnostniPovedomi |
| Utok | PhishingovyUtok01 |
| Riziko | UnikDat |
| DvoufaktoroveOvereni | MFA |
| SkoleniZamestnancu | BezpecnostniSkoleni |
| BezpecnostniIncident | KompromitaceEmailovehoUctu |

### Instance v programu Protégé
![Ukázka instancí v programu Protégé](images/individuals.png)

### Průběh scénáře

1. Útočník vytvoří a odešle podvodnou phishingovou zprávu.
2. Hrozba cílí na firemní e-mailový účet.
3. Útok využívá nedostatečné bezpečnostní povědomí zaměstnance.
4. Zaměstnanec může zpřístupnit své přihlašovací údaje útočníkovi.
5. Dochází ke kompromitaci e-mailového účtu.
6. Vzniká riziko úniku citlivých firemních dat.
7. Vícefaktorové ověřování a školení zaměstnanců představují bezpečnostní opatření, která mohou toto riziko omezit.

### Grafické znázornění propojení instancí

Následující diagram znázorňuje vzájemné vztahy mezi instancemi ontologie na příkladu phishingového útoku na firemní e-mailový účet.
<br>
<br>
![Grafické propojení instancí ontologie](images/propojeni_instanci.png)

### Přiřazené hodnoty

| Instance | Vlastnost | Hodnota |
|---|---|---|
| UnikDat | maUrovenRizika | Vysoká |
| KompromitaceEmailovehoUctu | maZavaznost | 8 |
| MFA | jeAktivni | true |
| BezpecnostniSkoleni | jeAktivni | true |

Uvedené hodnoty jsou demonstrační a nepředstavují výsledek skutečného výpočtu rizika.

## Struktura repozitáře

```text
ontologie-kyberneticke_bezpecnosti/
│
├── ontologie_kb.owl
├── README.md
└── images/
    ├── classes.png
    ├── object_properties.png
    ├── individuals.png
    └── propojeni_instanci.png
```

## Jak ontologii otevřít

1. Stáhněte nebo naklonujte tento repozitář.
2. Spusťte program Protégé (dostupný [zde](https://protege.stanford.edu/software/#desktop-protege)).
3. Zvolte `File → Open`.
4. Vyberte soubor `ontologie_kb.owl`.
5. Po načtení lze prohlížet třídy, objektové vlastnosti, datové vlastnosti a jednotlivé instance.
6. Pro kontrolu logické konzistence lze spustit reasoner HermiT.

## Možnosti dalšího rozšíření

Ontologii lze v budoucnu rozšířit například o:

- Další typy kybernetických hrozeb a útoků.
- Podrobnější klasifikaci zranitelností.
- Modelování dalších bezpečnostních incidentů.
- Propojení s bezpečnostními standardy a rámci, například ISO/IEC 27001.
- Pravidla pro automatické odvozování nových informací.
- Pokročilejší modelování a vyhodnocování kybernetických rizik.

## Omezení projektu

Jedná se o demonstrační ontologii v rámci akademického projektu určenou především k modelování základních pojmů a vztahů v oblasti kybernetické bezpečnosti.

Ontologie v současné podobě neprovádí automatický výpočet rizik ani nenahrazuje komplexní systém řízení informační bezpečnosti.