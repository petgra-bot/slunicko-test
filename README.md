# Solární studio Sluníčko – testovací prostředí

https://slunicko.gratzer.cz – kopie ostrého webu studioslunicko.cz před nasazením
(neindexuje se, bez Google Analytics, formulář Radotín nic neukládá).

Zdroj je v repozitáři `solarni_studio` (`web/navrhy/`). Sestavení a nahrání sem:

    python3 web/navrhy/build.py
    python3 web/navrhy/test_prostredi.py --sync /cesta/k/slunicko-test

Složka `rozcestnik/` (návrhy rozcestníku Kamýk × Radotín) se při nahrání zachovává, nikde na ni neodkazujeme.
