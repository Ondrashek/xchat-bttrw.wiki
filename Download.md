## Windows

### Download

Stáhněte si instalační soubor <http://nomi.cz/download/releases/xchat-bttrw/win32/xchat-bttrw-latest.exe>.

### Instalace

Po stažení soubor spusťte. Mělo by se Vám zobrazit následující okno:

[[media/xchat-bttrw-install1.png]]

Klikněte na tlačítko **Další**

[[media/xchat-bttrw-install2.png]]

Pročtěte si licenci GPL a pokud souhlasíte vyberte **Souhlasím s podmínkami licenční smlouvy** a klikněte na tlačítko **Další**

[[media/xchat-bttrw-install3.png]]

Pokud chcete změnit adresář, kam bude program nainstalován klikněte na **Procházet...** a vyberte jiný adresář. V opačném případě pokračujte v instalaci tlačítkem **Další**.

[[media/xchat-bttrw-install4.png]]

Zde můžete změnit název položky, která se vytvoří v nabídce Start pro spuštění programu, popř. vypnout vytvoření odkazu v nabídce Start. Pro pokračování stiskněte tlačítko **Další**.

[[media/xchat-bttrw-install5.png]]

Pokud chcete vytvořit odkaz na plochu, popř. do rychlého spuštění zapněte dotyčné položky. Pro pokračování stiskněte tlačítko **Další**.

[[media/xchat-bttrw-install6.png]]

Rekapitulace před spuštěním instalace, pokud je vše vpořadku klikněte na tlačítko **Instalovat**.

**Nyní probíhá instalace, vyčkejte prosím**

[[media/xchat-bttrw-install7.png]]

Vyplňte všechny políčka a klikněte na **Uložit**

[[media/xchat-bttrw-install8.png]]

Instalace je hotova, po stisknutí tlačítka **Dokončit** se program spustí.

Pokud jste vše udělali správně, tak se brána přihlásí a vypíše licenci.

Po napsání `/list` se vypíše seznam místností (kanálu). Pro vstup do místnosti napište `/join #cislo` nebo klikněte na `#cislo` v seznamu mistností pravým tlačítkem a vyberte **Join channel**.

**!!!** Pokud používáte NOD32, samo to fungovat nebude. Řešení problému je [[zde|nod32-fix]]. **!!!**

## Unix

_xchat-bttrw_ není pro žádný Unix distribuován v binární podobě. Zdrojové kódy jsou v git repozitáři na adrese <https://github.com/Ondrashek/xchat-bttrw>.

 - Pro prvotní check-out zdrojových kódu do adresáře `xchat-bttrw` zavolejte git clone: `git clone git://github.com/liskin/xchat-bttrw.git`
 - Pro přesun do adresáře `xchat-bttrw` zavolejte: `cd xchat-bttrw`
 - Pro kompilaci zdrojových kódů zavolejte: `gmake`
 - Pro spuštění brány napište: `./gate &`
 - Pro update na nejnovější verzi pak používejte (musíte být v adresáří `xchat-bttrw`): `git pull && gmake dep && gmake`

Poznámky ke konkrétním systémům:
 * **Linux**  
   Funguje bez problémů na gcc 3.2 a vyšším.
 * **FreeBSD**  
   Funguje ve verzi 5.4 s gcc 3.4 (a možná i níž), na starších jsme to netestovali.  
   Pokud máte IPv6 a chcete, aby `gate` poslouchal i na IPv4 adrese, nastavte si sysctl `net.inet6.ip6.v6only` na 0, anebo si upravte voláni fce `listen` v `gate.cc`.
 * **NetBSD**  
   Funguje s gcc 3.2 a výš.
