# Vocalizer Automotive 5.5

Vocalizer Automotive sprístupňuje hlasy Nuance Vocalizer v NVDA.

## Výber syntetizéra a hlasu

1. Otvorte dialóg výberu syntetizéra skratkou **NVDA+Control+S**.
2. Vyberte **Nuance Vocalizer 5.5** a potvrďte tlačidlom **OK**.
3. V nastaveniach NVDA otvorte kategóriu **Hlas**, kde môžete vybrať hlas
   a variant a upraviť rýchlosť, výšku a hlasitosť reči.

Syntetizér má rovnaký názov v 32-bitovom aj 64-bitovom NVDA.
Tento variant je experimentálny a môže mať problémy s prerušovaním
reči a poradím výpovedí.

## Licencia

Na používanie hlasov potrebujete vlastnú platnú licenciu Vocalizer Automotive.

Ak potrebujete zadať licenciu, v ponuke NVDA otvorte **Vocalizer Automotive**
a vyberte **Zadať licenciu**. Vyberte svoj licenčný súbor a po importe
reštartujte NVDA.

Ak je licencia už prítomná, ponuka môže obsahovať položku **Odstrániť licenciu**
namiesto **Zadať licenciu**. Tá odstráni licenciu z tejto kópie NVDA.

## Automatické prepínanie jazyka

Táto funkcia umožňuje priradiť hlasy k jazykom:

1. V ponuke NVDA otvorte **Vocalizer Automotive > Nastavenia automatického
   prepínania jazyka**.
2. V zozname **Názov jazyka** vyberte jazyk.
3. V zozname **Názov hlasu** vyberte hlas, ktorý má čítať text v tomto jazyku.
4. Zopakujte výber pre ďalšie jazyky a potvrďte tlačidlom **OK**.

Dostupné sú iba jazyky a hlasy nainštalované v tejto kópii NVDA. V nastaveniach
**Hlas** v NVDA zapnite automatické prepínanie jazyka. Zmena hlasu závisí
od informácií o jazyku poskytovaných dokumentom alebo aplikáciou.

## Stíšenie zvuku a SonicPitch

V 64-bitovom NVDA 2026.2 a novšom môžete stíšiť zvuk ostatných aplikácií,
keď NVDA hovorí. Skratka **NVDA+Shift+D** prepína režimy stíšenia zvuku.

Tento variant podporuje SonicPitch na zmenu výšky reči v 64-bitovom NVDA.
V 32-bitovom NVDA SonicPitch nespracúva reč tohto syntetizéra.

## Riešenie problémov

### Syntetizér nie je dostupný alebo nehovorí

Overte, či sú hlasové doplnky Vocalizer Automotive nainštalované a zapnuté
a či je licencia platná. Po zmene hlasov alebo licencie reštartujte NVDA.
V zozname syntetizérov hľadajte názov **Nuance Vocalizer 5.5**.

Ak reč stále nepočuť, skontrolujte hlasitosť a výstupné zariadenie vybrané v NVDA.

### Hlas sa nemení spolu s jazykom

Skontrolujte priradenie hlasu k danému jazyku a nastavenie automatického
prepínania jazyka v NVDA. Overte, či dokument poskytuje informácie o jazyku
textu a či máte nainštalovaný príslušný hlas.

### Nahlásenie problému

Problémy s touto verziou doplnku hláste v
[repozitári projektu](https://github.com/djgraco/vocalizer-automotive-32bit-bridge/issues).
Uveďte verziu doplnku a NVDA, použitý hlas a kroky na zopakovanie problému.
