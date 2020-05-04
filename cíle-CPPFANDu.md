Projekt si klade za cíl přepsat původní zveřejněný PC-FAND 4.2x do "něčeho modernějšího".
S ohledem na to, že PC-FAND je napsán v Borland Pascalu s využitím přímého přístupu k HW a často se používá vložený assembler, rozhodl jsem se jej přepsat do C++. Přišlo mi to jako nejvhodnější varianta. Např. Python nebo C# jsou už příliš vzdálené původnímu přístupu.
Na přepisu jsem začal pracovat začátkem dubna 2020. Nejdříve jsem se snažil zjistit, kde kód "začíná". Pak jsem začal s přepisem jednotlivých funkcí a procedur, podle toho, na co se původní kód odkazoval a co volal. Od začátku je dodržováno původní rozdělení do souborů.
Po pár dnech jsem se rozhodl, že začnu přepisovat celé soubory. Napsal jsem si v C# konzolovku, která převádí původní PAS soubory do CPP. Není to sice ideální, ale i tak to ušetří dost času.
Pro původní Pascal string jsem napsal třídu pstring.
V souborech legacy.h a legacy.cpp je napsána emulace některých pascal příkazů (val, str, ...), aby nebylo nutné stále dokola přepisovat původní kód.

Asi po měsíci musím uznat, že původní programátoři byli opravdu borci. Z Pascalu vyždímali snad všechno, co jim umožnil. Opravdu smekám nad tím, co dokázali. Jen je škoda, že v kódu nejsou skoro žádné poznámky a komentáře.

CPPFAND má být 32/64bit konzolovou aplikací v C++. Ideálně, kdyby fungoval multiplatformě, ale to není aktuální cíl. Využivá totiž Windows přístup ke konzoli, ke klávesnici, k souborům atp. O přepisu grafických knihoven "G*.PAS" zatím neuvažuji. Velkým úspěchem bude, pokud se podaří přes CPPFAND spouštět úlohy z PC-FANDu 4.2x, pak si dokážu představit, že by mohlo zůstat jádro v C++ ve formě knihoven a nad ním by bylo možné postavit program v něčem abstraktnějším, např. Java, C#, Python atp.

Pokud by se našel někdo se zkušenostmi s PC-FANDem, Pascalem a C++, tak budu velice rád za každou pomoc.


