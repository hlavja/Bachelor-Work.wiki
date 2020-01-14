Dobry den,
jsem jeden z tutoru SSC.
Napadlo me par napadu, co na web pridat.
1. Každý tutor by mohl mit vlastní vizitku, kde by měl i popřípadě nějaké další infa, co může dále nabídnout. Klidně importovat vizitku s fotkou z IS/STAG, popripade nekde kolonku udelat vlastni.

HLAJ - Orion je používán jen pro přihlášení, hlubší možnosti využití Stagu nejsou možné bez API ze strany Stagu (je jenom pro propojení s PHP), popravdě si neumím moc představit použitelnost vizitky, sám vím jak s vizitkami zacházím, když nějakou dostanu a zároveň se mi již dva roky nezmenšil paklík vizitek v práci, zároveň by vznikaly náklady na tisk.

2. Dále mi napadlo udělat stránku i na coursewaru. Tam si myslím, že studenti trávi i dost času a kdyby to tam bylo zaveden jako například předmět SSC, tak by si to i mohli vyhledat a zjistit tak informace navíc.

HLAJ - Otázka na vedoucího SSC.

3. Zkusit si trochu pohrat s designem, aby nevypadal jak ZCU Template.

HLAJ - Moderní bootstrap design (používán ve velké míře), samozřejmě je možnost na vylepšení, bohužel v rámci bakalářské práce bys s designem nic nedělal.

S pozdravem
XXX


***

Dobrý den,

posílám připomínky k aplikaci SSC2.

1. Bylo by užitečné poslat žadatelům o roli tutora email, že byli do systému přijati. Teď nás sice paní doktorka Tomiczková potvrdí, ale my nemáme žádnou zpětnou vazbu.

HLAJ - Validní poznámka, nyní je informace o přijetí jen v systému po přihlášení v podobě zobrazení nových kategorií. TODO: Přidat notifikaci emailem o přijetí/zamítnutí přihlášky.

2. V záložce "Vypsat lekci" taky nedostáváme žádnou zpětnou vazbu. Vyplním datum, čas od; předmět a tutor je pro mě již předvyplněn. Ale nevím co znamená počet opakování a nevím jaký je čas do, jestli jsem lekci vytvořil jen na jednu vyučovací hodinu, nebo na dvě nemám ponětí.

HLAJ - Zpětná vazba je validní poznámka, chtěla by doimplementovat. Pokud je tutorem jen jednoho předmětu je pro něj tento předmět předvyplněn, pokud vícero, tak je možno předmět změnit. 
TODO: Notifikace o úspěšném uložení vypsání lekce.
     - Počet opakování, čas do > možno přidat tooltip (jen k vytipovaným položkám), ale spíše bych to viděl na zaškolení (tutoriálu) pro Tutory jak systém využívat

3. Po potvrzení nemám zpětnou vazbu, že žádost byla vytvořena a ani v seznamu lekcí ani v záložce "moje lekce" vytvořené lekce nevidím.

HLAJ - Po přijetí lekce by byla dobrá notifikace emailem o přijetí. Veškeré vypsané lekce schválené/neschválené jsou vypsány v záložce "Moje lekce" (testováno).
TODO: Implementace emailové notifikace při schválení lekce administrátorem.

4. Nevím jestli to není funkcionalita na záložce "Moje lekce", ale rád bych měl možnost vypsané lekce smazat (samozřejmě dokud nejsou potvrzené), v případě jejich chybného zadání.

HLAJ - Probrat s Vášou možnosti mazání lekcí. Již probíráno, kdy jsme se dohodli na nemožnosti mazání lekcí.

S pozdravem
XXX


