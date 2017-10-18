# TUTORIAL

## Step 1
Per preparare la scena ho inserito le due immagini di riferimento, la vista frontale e quella laterale di destra. 

## Step 2: Modellazione del manico
Partendo da una box ho inserito il numero di segmento che mi servivano per iniziare la moderazione: 8 segmenti in altezza, 3 in larghezza e uno in lunghezza. Dopodiché ho convertito il volume in un editable poly schiacciando il tasto destro e selezionando Convert To. Usando la selezione dei vertici e quella degli edges e lo strumento sposta (tasto W) ho modellato il manico per ottenere la forma desiderata.
![](https://github.com/ericatronconi/labmod17_ex1/blob/master/img/tutorial/IMG_0964.jpg)

Per la parte finale del manico ho selezionato i vertici e nella direzione corretta; utilizzando sempre la selezione dei vertici ho modellato le parti sporgenti del manico e quelle concave (in alto e prima della piega finale) usando lo strumento sposta. Per farle risultare più sporgenti e rigide prima di applicare il turbo smooth ho aggiunto dei loops utilizzando il comando swift loop (tasto di ricerca X e digitando).
![](https://github.com/ericatronconi/labmod17_ex1/blob/master/img/tutorial/IMG_0966.jpg)

## Step 3: Realizzazione del buco del manico
Per realizzare il buco del manico ho utilizzato cilindro di dimensioni maggiori dello spessore del manico e numero di segmenti casuali, poi l’ho posizionato all’interno del manico e ho applicato il Convert To Editable Poly. Dopodichè ho modificato la forma del cilindro spostando i vertici e scalando l’oggetto (tasto R) per ottenere il foro. Successivamente nel pannello Modify ho selezionato Compound Object (aggiungere oggetto e tendina sottostante) e Boolean, poi ho selezionato i due oggetti e cliccato Subtract nelle opzioni per sottrarre il cilindro al manico e poi cancellare il volume. Ho collegato i due piani del volume del manico utilizzando lo strumento Bridge con la selezione degli edges e con la selezione die vertici sono ricorsa a Weld per sistemare eventuali errori di topologia.
![](https://github.com/ericatronconi/labmod17_ex1/blob/master/img/tutorial/IMG_0994.jpg)

## Step 4: Realizzazione della paletta
Per la seconda parte dell’oggetto sono partita nuovamente da una box dimensionandola in base alla foto di riferimento e aggiungendo segmento in base a quanti me ne servissero. Per modellare ho prima reso l’oggetto trasparente con alt+X e utilizzando la selezione dei vertici ho modificato la forma in base alla foto. Mi sono servita di Swift Loops per rendere le parti del bordo più squadrate possibili in vista di un Turbo Smooth finale. 
![](https://github.com/ericatronconi/labmod17_ex1/blob/master/img/tutorial/IMG_0970.jpg)

## Step 5: Realizzazione dei buchi
Per i buchi della paletta ho utilizzato una tecnica diversa, prima con il comando Cut (alt+C)  su entrambe le facce del box e poi cancellando i poligoni che chiudono il foro con la selezione poligonale e Canc. Per unire le estremità dei due piani ho utilizzato lo strumento Bridge. Infine ho ruotato la paletta con lo strumento ruota (tasto E) per allinearla con l’immagine di riferimento laterale e conferire l’inclinazione necessaria. 
![](https://github.com/ericatronconi/labmod17_ex1/blob/master/img/tutorial/IMG_0987.jpg)
![](https://github.com/ericatronconi/labmod17_ex1/blob/master/img/tutorial/IMG_0989.jpg)

## Step 6: Attaccare i due volumi
Per attaccare le due parti dell’oggetto ho allineato le estremità nel modo desiderato e ho utilizzato lo strumento Attach selezionando dal menù opzioni i due oggetti da unire.
![](https://github.com/ericatronconi/labmod17_ex1/blob/master/img/tutorial/IMG_0990.jpg)
