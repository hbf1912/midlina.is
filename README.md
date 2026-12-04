# midlina.is

Heimasíða Miðlínu ehf. – Fjármálaþjónusta.

## Skrárnar

- `index.html` – síðan sjálf. Allur texti er hér.
- `heidur.jpg` – myndin í kaflanum „Um Miðlínu“.
- `favicon.svg` – litla merkið sem birtist í flipanum í vafranum.
- `CNAME` – segir GitHub að síðan eigi að birtast á midlina.is. Ekki eyða henni.

## Að breyta texta

1. Opnaðu `index.html` hér á GitHub og smelltu á blýantinn (Edit).
2. Notaðu Ctrl+F (Cmd+F á Mac) til að finna textann sem á að breyta.
3. Breyttu aðeins textanum sjálfum, ekki því sem er innan `<` og `>`.
4. Smelltu á **Commit changes**. Síðan uppfærist á midlina.is eftir eina til tvær mínútur.

Ef eitthvað fer úrskeiðis má sjá allar fyrri útgáfur undir **History** og afrita gamla útgáfu til baka.

## Að skipta um mynd

Hladdu upp nýrri mynd með sama nafni (`heidur.jpg`) í gegnum **Add file → Upload files**. Best er að myndin sé í hlutföllunum 4:5 (t.d. 840 × 1050 px).

## Formið

Formið sendir fyrirspurnir á heidur@midlina.is í gegnum Web3Forms. Aðgangslykillinn er í `index.html`, í línunni `name="access_key"`.

## Verðskrá

- `verdskra.html` – verðskrársíðan með reiknivél fyrir bókhaldsþjónustu.
- Verðin eru í línunum sem byrja á `const BAND=` (ehf. eftir árlegri veltu), `EIN=` (einyrkjar) og `FEL=` (félög) neðst í skránni.
- „Óska eftir tilboði“ fyllir út formið neðst á síðunni, sem sendir á heidur@midlina.is í gegnum Web3Forms eins og formið á forsíðunni.
