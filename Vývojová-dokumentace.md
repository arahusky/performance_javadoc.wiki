Tato část Wiki popisuje zajímavé věci při implementaci programu.

<h2> Javadoc compiler </h2>
<h3>ID prvků na stránce</h3>
Pro každý **div, který zobrazuje performance info o jednom konkrétním generátoru** pro jednu konkrétní metodu je identifikátor sestavený z jeho generátoru a to následovně: **packageName_className_methodName_methodAbbreviatedParams_number**, kde:
* _methodAbbreviatedParams_ je string sestavený z parametrů tak, že se vždy vezme první písmeno z názvu typu
* _number_ pak číslo určující kolikrát už je na dané stránce tento generátor použit (pro případ, že by se daný generátor na jedné stránce objevil víckrát).

Jednotlivé prvky divu (=parametry generátoru + submit button + graf), pak mají ID odvozené z daného divu a jejich pořadí, popřípadě pak ještě nějakého suffixu (slider, sliderTextbox,...)

<h3>Načítání .java zdrojových souborů</h3>
Jelikož anotace testovaných metod odkazují na další .java zdrojové soubory, bylo nutné umožnit jejich snadné čtení. Jako jednou varianta se nabízelo využít funkcí, které nám Java nabízí od verze 6.0 v podobě tříd v balíčku javax.lang.model (http://stackoverflow.com/questions/6999500/java-source-code-parsers-generators). Ten mi ale přišel zbytečně složitý. Vzhledem k tomu, že ale pracujeme s Javadocem, který dovoluje rozšíření na základě docletů (třída které dědí od com.sun.javadoc.Doclet a implementuje metodu public static boolean start(RootDoc root)), jako řešení vyplynulo napsat si **další vlastní doclet** (viz. třída  cz.cuni.mff.d3s.tools.perfdoc.doclets.formats.html.ClassParser).

<h3>Kontrola hodnot od uživatele</h3>
Zde se zaměřme zejména na **slidery** dovolující uživateli zvolit si nějaké hodnoty vůči nimž bude chtít danou metodu změřit. Vzhledem k tomu, že může být občas velmi obtížné natáhnout si sliderem tu správnou hodnotu, zůstává textbox zobrazující hodnotu editovalelný a jako hodnota, která se bude kontrolovat (a posléze posílat), je právě hodnota v tomto textboxu. 

Ta ale může být úplně **libovolná** (libovolný string), tudíž je zde namístě před samotným odesláním zkontrolovat její tvar. Ten by měl brát pouze čísla z rozsahu definovým sliderem a také pouze určitých hodnot (dle hodnoty step slideru). 

Jako nejtěžší pak byla kontrola právě **správného stepu** (e.g. min = -10, max = 10, step = 0.1), a to hlavně kvůli tomu, že může být step libovolný double (a to třeba při uvedeném příkladu může dělat pěknou paseku, protože číslo **0.1 nelze v double přesně reprezentovat**). Bylo tedy při pozdějším počítání (zjišťování dělitelnosti) nutné převést všechna čísla na celá a pak počítat s nimi.

```javascript
function isDivisible(u, d) {
    var numD = Math.max(u.toString().replace(/^\d+\./, '').length, 
                        d.toString().replace(/^\d+\./, '').length);
    u = Math.round(u * Math.pow(10, numD));
    d = Math.round(d * Math.pow(10, numD));
    return (u % d) === 0;
}
```

<h3>HTTP Server</h3>
Jako HTTP server bude použit com.sun.net.httpserver

<h3>JSON Parser</h3>
http://www.json.org/java/index.html

<h3>Logging</h3>
Vzhledem k vícevláknovému serveru je nutné zajistit thread-safe logging. Ten je ale třídou java.util.logging.Logger zajištěn (http://docs.oracle.com/javase/7/docs/api/java/util/logging/Logger.html)

<h3>Table sorter</h3>
http://tablesorter.com/docs/example-option-sort-list.html	

