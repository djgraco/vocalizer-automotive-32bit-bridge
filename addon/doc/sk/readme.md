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

### Chyba hlasového výstupu

NVDA môže zobraziť nasledujúce hlásenie:

- **Nie je možné spustiť hlasový výstup "vocalizerAutomotive".**
- **Nie je možné spustiť hlasový výstup "vocalizerAutomotive32".**

V chybovom dialógu NVDA používa interný názov ovládača. V zozname syntetizérov
naďalej vyberajte **Nuance Vocalizer 5.5**.

Táto chyba sa môže vyskytnúť, ak nie je nainštalovaný žiadny hlas alebo
licencia nebola importovaná či je neplatná. Skontrolujte:

1. Či je nainštalovaný a zapnutý aspoň jeden hlasový doplnok Vocalizer Automotive.
   Samotný ovládač neobsahuje hlasy.
2. Či ste importovali svoju platnú licenciu. V prípade potreby v ponuke NVDA
   použite **Vocalizer Automotive > Zadať licenciu** a vyberte svoj súbor.

Po doplnení hlasu alebo licencie reštartujte NVDA a znova vyberte
**Nuance Vocalizer 5.5**. Ak chyba pretrváva, pri jej hlásení priložte presné
znenie hlásenia a príslušné záznamy z logu NVDA.

### Syntetizér sa načíta, ale nehovorí

Ak NVDA prijme výber syntetizéra bez chybového dialógu, ale reč nepočuť,
skontrolujte hlasitosť NVDA, hlasitosť a stlmenie v mixéri hlasitosti Windows
a výstupné zariadenie vybrané v nastaveniach NVDA. Overte aj to, či sú
slúchadlá alebo reproduktory pripojené k správnemu výstupu.

### Hlas sa nemení spolu s jazykom

Skontrolujte priradenie hlasu k danému jazyku a nastavenie automatického
prepínania jazyka v NVDA. Overte, či dokument poskytuje informácie o jazyku
textu a či máte nainštalovaný príslušný hlas.

### Nahlásenie problému

Problémy s touto verziou doplnku hláste v
[repozitári projektu](https://github.com/djgraco/vocalizer-automotive-32bit-bridge/issues).
Uveďte verziu doplnku a NVDA, použitý hlas a kroky na zopakovanie problému.
