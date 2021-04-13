Každý uživatel může být zařazen do určitých skupin, která definují přístupová práva do jednotlivých modulů. Tyto skupiny můžou být uživatelům přiděleny při jejich registraci. Nebo jim je může přidělit správce uživatelů (jedna ze skupin). 

Každý modul by standartně měl 4 základní přístupová práva. 

| opravneni | nazev | popis |
|------|-----|-----|
| ```<module>_sudo``` | Správce modulu | Tady se počítá s pokročilou manipulací s daty - tj. například editace starších záznamů a operací. Toto právo má autoaticky správce systému ```sudo``` |
| ```<module>_manager``` |  Manažer modulu | Něco navíc, než uživatel modulu. V případě skladu, toto bude nejnižší právo, které bude si moct prohlížet historii sáčků a bude mít přístup k nákupním cenám.|
| ```<module>_user``` | Uživatel modulu | Uživatel bude mít přístup k nejrůznějším operacím v modulu, u kterých se předpokládá běžné (každodenní užití). 
| ```<module>_guest``` |  Čtenář/návštěvník | Tento uživatel bude mít minimum práv. Primárně pro čtení nekritických dat.|

> Pokud to bude z nějakého důvodu potřeba, tak modul může mít více stupňů práv. Nebo některá práva může mít "zdvojená" pro přístup do určitých pod-částí.

Standartně, nadřazená skupina obsahuje všechna práva nižší úrovně přístupu. 