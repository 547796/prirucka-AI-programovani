# Pedagogické promptování

!!! abstract "Cíl kapitoly"
    Kapitola vysvětluje principy pedagogického promptování a ukazuje, jak mohou studenti komunikovat s AI tak, aby podporovala učení a neposkytovala ihned hotové řešení. Struktura pedagogického promptu a jeho jednotlivé části vycházejí především z přístupu popsaného Xiao et al. (2025).

---

## 2.1 Vysvětlení pojmu

 Prompt je uživatelův vstup, který zadá umělé inteligenci, aby získal požadovaný výstup. Může to být například text, otázka nebo instrukce. Pedagogický prompt rozšiřuje tuto definici tím, že záměrně vede AI model k tomu, aby fungoval jako lektor a generoval reakce, které usnadňují vhodné učební aktivity sladěné s aktuální fází vývoje žáka. V praxi to může například znamenat, že AI nasměruje studenta reflexivními nebo naváděcími otázkami k řešení úkolu, pomůže studentovi pochopit kód, místo aby mu pouze poskytla řešení. Xiao et al. dále uvádějí, že pedagogický prompt se skládá z následujících částí:

 - role AI (například tutor, kolega nebo klient)
 - úroveň studenta (začátečník, středně pokročilý, pokročilý)
 - kontext problému (podrobnosti o úkolu – zadání, studentův kód)
 - identifikace obtíží (problém s vymyšlením postupu nebo debugováním)
 - ochranné prvky (co AI nesmí studentovi poskytnout – řešení, opravený kód, pokročilé funkce)
 - postup výuky (reakce AI – vysvětlit kód krok po kroku, uvést příklad, navést otázkami)

 Použití pedagogického promptu je důležité, pokud má AI pomáhat s učením. Pro běžné vyhledávání informací pedagogický prompt nutný není.

!!! tip "Důležité"
    Než studenti začnou používat při výuce AI, je vhodné s nimi probrat, jak s ní komunikovat a jak její výstupy kriticky hodnotit.

---

## 2.2 Příklady dobrých pedagogických promptů
Níže najdete příklady promptů, které můžete naučit své studenty. Najetím myší na písmo psané kurzívou se vám zobrazí konkrétní část promptu popsaná výše.

<p style="font-size: 1.2em; font-weight: bold;">
Pedagogický prompt 1
</p>
Jsem začátečník v Pythonu, <span title="identifikace obtíží">*mám problém s debugováním svého kódu.*</span> Zadání, můj kód a výstup jsou následující:

<span title="kontext problému">*[Zadání]<br>
[Studentův kód]<br>
[Aktuální výstup]<br>*</span>

Vystupuj jako <span title="role AI">*tutor programování pro začátečníky *</span>a pomocí <span title="postup výuky">*několika postupných otázek s možnostmi odpovědí mě krok za krokem veď k tomu, abych sám promyslel řešení problému.*</span>

<span title="úroveň studenta">*Jelikož jsem začátečník*</span>, používej jednoduchou syntaxi a srozumitelný jazyk. <span title="ochranné prvky">*Neuváděj přímé řešení.*</span>


<p style="font-size: 1.2em; font-weight: bold;">
Pedagogický prompt 2
</p>
Zde AI neposkytuje studentovi řešení, ale analogický příklad, který mu pomůže porozumět principu řešení:

<span title="úroveň studenta">*Jsem začátečník v Pythonu*</span> a <span title="identifikace obtíží">*mám potíže s pochopením cyklu for.*</span>
Zadání programovací úlohy, můj kód a výstup jsou následující:

<span title="kontext problému">*[Zadání]<br>
[Studentův kód]<br>
[Aktuální výstup]<br>*</span>

Vystupuj jako <span title="role AI">*tutor programování pro začátečníky *</span> a <span title="postup výuky">*vytvoř příklad s minimálním množstvím kódu pro jiný problém, který využívá cyklus for k iteraci přes indexy.*</span><br>
<span title="ochranné prvky">*Neposkytuj mi řešení mého příkladu.*</span>


<p style="font-size: 1.2em; font-weight: bold;">
Pedagogický prompt 3
</p>
<span title="úroveň studenta">*Jsem začátečník v Pythonu*</span> a <span title="identifikace obtíží">*mám potíže s porozuměním zadání úkolu.*</span>
Vystupuj jako <span title="role AI">*tutor úvodu do programování pro začátečníky*</span>, <span title="postup výuky">*uveď mi příklady vstupů a výstupů a vysvětlli, jak se vstup v kontextu daného problému mění na výstup.*</span> Zadání problému je následující:<br>
<span title="kontext problému">*[Zadání]<br>*</span>
<span title="ochranné prvky">*Neposkytuj mi řešení úkolu.*</span>

!!! info "Tip"
    Pro lepší přehlednost lze prompty strukturovat pomocí odrážek nebo nových řádků.

---

## 2.3 Příklady špatných promptů
Nenechte studenty během učení komunikovat s AI následujícím způsobem. Takové prompty zvyšují riziko, že AI hned poskytne studentovi hotové řešení, aniž by student přemýšlel.

<p style="font-size: 1.2em; font-weight: bold;">
Špatný prompt 1
</p>
Rozhodně ne:

Můj kód nefunguje, řekni mi, co s tím.<br>
<span title="pouze kontext problému">*[Studentův kód]*</span>

<p style="font-size: 1.2em; font-weight: bold;">
Špatný prompt 2
</p>
AI dostane pouze zadání a studentovu úroveň, stále mu však může ihned dát řešení:

<span title="úroveň studenta">*Jsem začátečník v Pythonu*</span>, tady je zadání příkladu, <span title="identifikace obtíží">*nevím, co s tím*</span>:
<span title="kontext problému">*Napiš program v Pythonu, který v zadaném seznamu čísel najde největší prvek.*</span>

<p style="font-size: 1.2em; font-weight: bold;">
Špatný prompt 3
</p>
Na pohled dostatečný, ale chybí ochranné prvky a konkrétní postup výuky:

<span title="úroveň studenta">*Jsem začátečník v Pythonu*</span> a <span title="role AI">*ty jsi můj tutor programování*</span>. Pomoz mi <span title="identifikace obtíží">*najít chybu v tomto programu*</span>. Nejdříve mi vysvětli, v čem může být problém.<br>
<span title="kontext problému">*[Studentův kód]*</span>

---

## 2.4 Univerzální šablona
Tuto šablonu můžete použít jako základ pro jakýkoliv pedagogický prompt:

Jsem [úroveň studenta] v [jazyk nebo oblast].<br>
Mám potíže s [identifikace obtíží].<br>
Zadání a moje aktuální řešení jsou následující: [kontext problému].<br>
Vystupuj jako [role AI].<br>
Pomoz mi pomocí [postup výuky].<br>
[Ochranné prvky – například neposkytuj mi řešení.]

!!! info "Tip"
    Můžete se zeptat i AI, jak správně promptovat.

---

## 2.5 Vlastní výukový asistent
Je možné, že se studenti nedokážou sami ohlídat, zda vytvářejí vždy správné prompty. Zároveň v delší konverzaci mohou být studenti netrpěliví a požádat AI o řešení. Tento problém částečně řeší vlastní AI asistent s předem nastavenými instrukcemi, kterého může připravit učitel a zpřístupnit jej studentům. Učitel může například připravit tutora programování, který studenty vede pomocí naváděcích otázek, nápověd a zpětné vazby. Zejména může učitel AI tutora nastavit tak, aby neprozrazoval řešení studentům. Je vhodné, aby učitel nastavil i instrukce, které říkají, co má AI dělat místo toho. AI tutor by měl zjistit, do jaké míry student danému problému rozumí a co již vyzkoušel. Dále by měl položit otázku, nad kterou se student musí sám zamyslet, a případně poskytnout radu nebo zpětnou vazbu. Následuje ověření, zda student pochopil řešení. Například AI tutor může požádat studenta, aby řešení vysvětlil vlastními slovy a případně jej upozornit na chyby. Takový tutor není automatickou zárukou, že se studenti nedostanou k hotovému řešení, aniž by ho sami vytvořili, nebo že se tutor bude těmito pokyny řídit vždy. Vlastní výukový asistent představuje způsob, jak studentům usnadnit použití AI způsobem, který podporuje učení.

Podobné možnosti nabízejí různé nástroje v podobě projektů nebo funkce Skills v Google Gemini (dříve známé jako Gems). Nástroje se v průběhu času vyvíjejí, proto příručka nenabízí doporučení na konkrétního asistenta. Dále je důležité ověřit podmínky používání, zejména věkovou hranici pro studenty mladší 18 let. Rovněž záleží na dostupnosti těchto nástrojů, některé mohou být zpoplatněny. Proto je vhodné nespoléhat jen na vlastního AI tutora, ale naučit studenty samotnému pedagogickému promptování.

---

## Shrnutí kapitoly

!!! success "Klíčové poznatky"
    - Pedagogické promptování obsahuje více než jen pokyn k vypracování úkolu.
    - Důležité je nenechat AI, aby studentům prozradila řešení bez procesu učení.
    - Než studenti začnou AI při programování používat, je vhodné jim vysvětlit, jak s AI pracovat.

---
*[← Předchozí kapitola: Generativní AI ve výuce programování](../kapitola-01/index.md)*<br>
*[Další kapitola: AI jako tutor →](../kapitola-03/index.md)*