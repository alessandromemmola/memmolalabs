# Viewer — aggiornamento multilingua (versione di test)

## Installazione prudente
1. Conservare una copia della cartella Viewer attuale. Prima del test su dati reali, esportare un backup Viewer tramite il gestore profili.
2. Per provare senza toccare la produzione, estrarre la cartella `viewer` in una cartella di prova. Da CMD, posizionarsi nella cartella che contiene `viewer` e avviare `py -m http.server 8080`.
3. Aprire http://localhost:8080/viewer/ in Chrome o Edge. Usare un profilo di test: l'archivio locale è distinto da quello di memmolalabs.com.
4. Solo dopo il collaudo, caricare sul server **prima** la nuova cartella `i18n`, **poi** `index.html` e `service-worker.js`. Gli altri file originali sono inclusi per comodità e non occorre sostituirli. Non cancellare i dati del sito o IndexedDB. Il nuovo worker usa `ml-viewer-v10` e rimuove soltanto vecchie cache del Viewer.

## Test consigliati
- Creare un profilo con PIN; cambiare tutte e cinque le lingue nella pagina profili, nella dashboard e in una valutazione aperta.
- Tornare all'italiano dopo giapponese/cinese; ricaricare il Viewer e verificare la preferenza.
- Aprire le tre demo, esaminare le schede, le dotazioni, lo schema interattivo, i grafici e il confronto.
- Importare un file reale `.autobit`, `.immobit` e `.scentweave`, verificando nome e note in italiano e con caratteri asiatici; il testo libero non viene tradotto.
- Provare backup e ripristino su un profilo di test, non su dati di produzione.
- Attendere il completamento dell'installazione del service worker (DevTools > Application > Service Workers), poi attivare Offline da DevTools, ricaricare e cambiare lingua. Chart.js, JSZip e i font web dipendono ancora dal caricamento iniziale delle risorse CDN originali.

## Implementazione
Cinque dizionari JS locali in `i18n/`, 28 chiavi UI e 539 voci testuali per lingua. Il selettore conserva `ml_viewer_lang`, compatibile con preferenze IT/EN; al primo avvio usa le lingue del browser (zh-TW/HK/MO -> zh-Hant, zh-CN/SG -> zh-Hans; gli script espliciti hanno precedenza). Le stringhe dei file personali non sono inviate a un servizio di traduzione. Le note e i nomi restano originali. Le date e la formattazione numerica seguono il locale; le somme restano in EUR, senza conversioni. I dizionari cinesi usano traduzioni AutoBit quando disponibili e nuove traduzioni con adattamento in tradizionale; è consigliata revisione linguistica nativa.

## Limiti della verifica
Controllo sintattico JS, parità delle chiavi e test delle funzioni di rendering dei tre prodotti in cinque lingue effettuati in Node con DOM simulato. Il browser dell'ambiente di preparazione ha bloccato l'accesso alla pagina locale; non sono stati verificati direttamente grafici Chart.js, import ZIP, PIN/IndexedDB, layout o cache offline in un browser reale. Le pagine legali `license.html` / `license.txt`, i dati demo personali, i testi liberi e i dettagli nativi del browser rimangono nella lingua originale. Possibili stringhe residue in percorsi eccezionali. Nessuna modifica alle formule di scoring, allo schema dei file, alla cifratura o alla base dati.
