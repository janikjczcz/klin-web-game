# KLÍN — postup pro GDevelop

## Demo
Rozbal ZIP a otevři index.html v prohlížeči. Internet není potřeba. Hudbu zapni tlačítkem. Demo je HTML/JS předloha, nikoli nativní GDevelop projekt.

## 1. Projekt
Vytvoř prázdný 2D projekt, rozlišení 720 × 960, orientace na výšku. Vytvoř scény Menu, Hammer, Cat, Result, GameOver. Použij pozadí #35434a, herní plochu #f1dfbf a tlačítka #f6cb69. Přidej obrázky z assets jako Sprite (PNG verze jsou přiložené). Texty jako Text, tlačítka jako Button nebo Sprite s Text.

## 2. Proměnné
Globální: Score=0, Lives=3, Round=0, Won=0, NextGame=0. Lokální ve scénách: Duration, Position, ZoneStart, ZoneWidth, Happiness, Resolved. Globální hodnoty přetrvají změnu scény.

## 3. Menu
Událost: kliknutí na Hrát (nebo dotyk uvolněn nad tlačítkem) → nastav Score=0, Lives=3, Round=1; změň scénu na Hammer. Pro klávesnici přidej stisk mezerníku, pouze jednou při stisku. Hudbu lze spustit po interakci uživatele, opakování zapnuto, hlasitost 25 %; použij jeden hudební kanál a neobnovuj jej při každém kole.

## 4. Hammer
Objekty: HammerArt, Track (šířka 500), Zone, Needle, HitButton, TimerText. Track umísti x=110, y=620. Na začátku scény: Duration=max(3.5,7-GlobalVariable(Score)*0.18), ZoneWidth=max(10,30-GlobalVariable(Score)*1.1), ZoneStart=RandomInRange(15, 70-Variable(ZoneWidth)+15), Resolved=0, resetuj časovač RoundTimer. Nastav Zone X=110+ZoneStart*5 a šířku ZoneWidth*5 (hodnoty proměnných vlož pomocí editoru výrazů).
Každý snímek: Position=100-abs(mod(TimerElapsedTime("RoundTimer")*(85+GlobalVariable(Score)*4),200)-100). Needle X=110+Position*5. TimerText aktualizuj na zbývající sekundy.
Událost: HitButton uvolněn nebo mezerník právě stisknut, Resolved=0, čas < Duration. Podudálost pokud Position >= ZoneStart a Position <= ZoneStart+ZoneWidth: Won=1; jinak Won=0. Nastav Resolved=1 a přejdi na Result. Samostatná událost: čas >= Duration a Resolved=0 → Won=0, Resolved=1, Result.

## 5. Cat
Objekty: CatArt, Track, Fill, PetButton, HappinessText, TimerText. Na začátku: Happiness=50, Duration=max(3.5,7-Score*0.18), Resolved=0, reset časovače. Každý snímek: Happiness=max(0,Happiness-TimeDelta()*(8+Score*0.35)); Fill.Width=Happiness*5; text ukazuje zaokrouhlenou hodnotu. Při uvolnění PetButton nebo novém stisku mezerníku před koncem: Happiness=min(100,Happiness+12), přehraj pet.wav. Po vypršení času: Won=1, pokud Happiness>=60, jinak Won=0; Resolved=1 a Result.

## 6. Result
Na začátku scény: pokud Won=1, přičti Score+1 a přehraj win.wav, jinak Lives-1 a lose.wav. Zobraz výsledek, skóre a životy. Tlačítko Další: pokud Lives=0, přejdi na GameOver; jinak Round+1, při Round=2 přejdi na Cat, později zvol náhodně Hammer nebo Cat pomocí Random(1). GameOver zobrazí skóre a tlačítko zpět do Menu. Volitelně ukládej rekord do Storage.

## 7. Kontrola
Vyzkoušej zásah uvnitř i mimo zónu, vypršení času, kočku nad/pod 60 %, tři prohry a restart. Ověř mobilní dotyk i klávesnici. U podmínek držení tlačítka použij Trigger once, nebo událost uvolnění. Názvy akcí/výrazů se mohou lišit podle verze GDevelopu; vybírej je z editoru. Tento návod nebyl ověřen přímo v GDevelopu.

## Assety
SVG jsou editovatelné vektorové obrázky, PNG pro import. WAV: music (8sekundová smyčka), win, lose, pet. Vše vytvořeno pro tento prototyp, bez převzatých samplů či cizí grafiky. Můžeš je upravovat a používat i v komerční hře, v rozsahu práv, která k nim OpenAI může poskytnout. Bez povinné atribuce.