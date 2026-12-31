# Aktivita: Promptování

**Časový odhad:** 15–20 minut

---

## Cíl aktivity

Žáci si prakticky vyzkouší tvorbu pedagogického promptu. Sami si musí dobře zvolit, jaké instrukce AI dají. Aktivita předpokládá, že jste žáky seznámili s *[pedagogickým promptováním](../kapitola-02/index.md)*. Můžete využít i šablonu, která se nachází v odkazované kapitole (část 2.4). Zadání aktivity musí učitel vhodně doplnit pro své žáky. Pomocí navazující varianty si žáci uvědomí význam jednotlivých částí promptu. Je vhodné aktivitu zařadit do stejné hodiny, kdy se žáci seznamují s pedagogickým promptováním.

---

## Zadání

Student informatiky má problém s úkolem. Pomozte mu sestavit pedagogický prompt podle následujících informací o studentovi.

- úroveň: začátečník v [*programovací jazyk, který žák zná, případně jaké principy už umí (větvení, cykly, seznamy, ...)*]
- potíže: neví si rady, jak vytvořit logiku cyklu
- kontext: [*jednoduchá programovací úloha, kterou žák zná (např. hledání minima v poli); musí obsahovat cyklus, jinak upravte potíže*]
- ochranné prvky: neposkytovat řešení
- role AI: ??
- postup výuky: ??

Musíte správně určit, jakou roli má AI zastávat, a postup, jakým by studentovi měla pomoci s jeho problémem. Jakmile budete mít hotový prompt, ověřte si jeho funkčnost tím, že jej dáte AI.

**Navazující varianta**

Až budete mít správný prompt, odeberte z něj nějakou pedagogicky důležitou informaci (úroveň žáka, ochranné prvky, roli AI, postup výuky) a zkuste tento prompt dát AI v novém chatu. Porovnejte AI výstupy. Neodebírejte z promptu logicky nezbytné informace, jako je kontext nebo potíže.

---

??? success "Vzorové řešení"
    Role AI: tutor / učitel programování pro začátečníky <br>
    Postup výuky: naváděcí otázky

    Jsem začátečník v Pythonu, znám větvení a cykly. Mám potíže s úkolem, nevím, jak vytvořit logiku pro cyklus. Zadání je následující:<br>
    [Zadání]<br>
    Vystupuj jako tutor programování pro začátečníky a pomocí vhodných otázek mě naveď, jak by cyklus měl fungovat. Nedávej mi řešení ani hotový kód.

---

## Reflexe

!!! example "Na konci aktivity se zamyslete nad otázkami:"
    - Proč je vhodné zvolit roli AI jako tutora? V čem se tato role liší od kódovacího asistenta nebo debuggeru?
    - Proč je vhodné použít naváděcí otázky jako postup výuky?
    - Jak moc se změnily AI výstupy po odebrání části promptu? Jak to mohlo ovlivnit proces učení?

*[← Zpět na přehled aktivit](index.md)*