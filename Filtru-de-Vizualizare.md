 [Filtrul-Vizualizare](Filtrul-Vizualizare) este utilizat pentru a gasi un set de fotografii dupa un criteriu de cautare. 

Poti ajunge in meniul [Filtru-Vizualizare](Filtru-Vizualizare) astfel

* faci clic pe,sau atingi simbolul filtrului sau meniul filtru in [Vizualizare-Galerie](Vizualizare-Galerie)
* faci clic pe,sau atingi simbolul filtrului sau meniul [Harta-Geografica](https://github.com/k3b/AndroFotoFinder/wiki/geographic-map)

## Poti cauta de la zero, dupa unul sau mai multe criterii:

* **Cale** nume: o combinatie de fisiere si numele fisierului cu fotografii
	* poti [colecta un fisier](Fisier-Colector) cu "..." buton.
	* poti intra si cauta un desen,o mostra, utilizand metacaracterele **%** .
	* Exemplu: cautand dupa calea "%kreta%" include aceste fisiere
		* /mnt/extsd/media/photos/Urlaub/0709Kreta/Ausfluee/AgiosNicolaus/07Kr043.jpg
		* /mnt/extsd/media/photos/Maps/Kreta.jpg
* **Date** cand a fost facuta fotografia. Primul loc este **de la-date** al doilea loc este **la-date** 
	* poti colecta o gama de date prin **Date colector** cu "..." buton. 
	* poti introduce un inceput-date si/sau un sfarsit-date in formatul yyyy-mm-dd .
	* Exemplu: 
		* cautand date din "2007-01-01" si "" iti v-a arata fotografii facute din 2007.
		* cautand date "" si "2008-01-01" iti v-a arata fotografii facute inainte 1-Ianuarie 2008.
		* cautand date din "2007-01-01" si "2008-01-01" iti v-a arata fotografii facute in 2007.
* [ ] Fara nicio informatie geo : Cand este bifat 
	* sunt vizibile numai fotografiile fara informatii-geo
	* intrarile locurilor de latitudine/longitudine sunt ascunse.
* **Zona Geo ** unde fotografia a fost facuta la Lat(itudine nordica) si Lon(gitudine estica). Primul loc este **de la** al doilea loc este **catre** .
	* poti selecta o zona geo pe  [Harta-Geografica](Harta-Geografica) cu "..." butonul. 
	* poti introduce un inceput si/sau un sfarsit de valori in format de grade si zecimale .
	* valorile negative indica latitudinea sudica sau longitudinea "vestica".
* Butonul "Ok" face filtrarea curenta si apdateaza vizitatorul:
  * [Vizualizare-Galerie](Vizualizare-Galerie): pentru a face apdatarea fotografiilor care sunt vizibile.
* Butonul "Anulare" sau butonul intoarcere inchide colectorul fara sa afecteze [Vizualizare-Galerie](Vizualizare-Galerie).
*  "Filtrul Curatire" goleste toate campurile de filtrare ceeace inseamna ca nu exista "niciun filtru".

Fiecare camp in [Filtru-Vizualizare](Filtru-Vizualizare) corespunde la un camp de [EXTRA de.k3b.extra.FILTER](atentapi#filtru) al [Atent API](https://github.com/k3b/AndroFotoFinder/wiki/intentapi).

 Meniul de Comenzi

* Daca apasati meniul "Salveaza Marcaje ca ..." vei fi intrebat de numele fisierului [Marcaj](Marcaje) fisier unde  [Criteriul Curent](Vizualizare-Galerie#SetareCurenta) v-a fi salvat.
* Daca apasati meniul "Incarca Marcaj de la ..." poti alege care fisier [Marcaj](Marcaje) poate fi incarcat in campurile filtrului.
	* Daca apasati-indelung pe fisierul [Marcaj](Marcaje)vei obtine un meniucontext
		* Incarca fisierul selectat [Marcaj](Marcaje) intrun editor de text pentru a fi editat
		* Redenumeste, pentru a schimba numele fisierului selectat [Marcaj](Marcaje)
		* Sterge, pentru a sterge fisierul selectat [Marcaj](Marcaje)
