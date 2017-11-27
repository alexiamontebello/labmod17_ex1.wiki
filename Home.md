# **MODELLAZIONE DI UNO SCOVOLINO PER FRUTTA**

CREAZIONE DELLA PARTE SUPERIORE DELLO SCOVOLINO (SEMISFERA)
- Creare una sfera con pochi loops, possibilmente 12 (Create-Standard Primitives-Sphere)
- Modellare la sfera, usando come riferimento per le dimensioni l’immagine (Scale)
- Tagliare la parte superiore della sfera (selezionare la sfera-Edit Poly-Polygon-selezionare la parte interessata-Canc)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(1).PNG)
![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(2).PNG)

- Creare un piccolo foro (Edit Poly-Vertex-selezionare il vetrice al centro della figura-Chamfer) 
- Selezionare la semisfera e dargli uno spessore (Shell)
- Applicare il Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(3).PNG)
![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(4).PNG)

CREAZIONE DEL MANICO 
- Creiamo un'ellisse e la modifichiamo facendogli assumere le giuste dimensioni, per infine estruderla (Shapes-Ellipse-Scale-selezionare l’ellisse-Edit Poly-Polygon-Extrude)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(5).PNG)

- Aggiungere dei loops per modellare l'ottagono dove sono presenti delle curve (Shift+R) 
- Spostare e scalere i loops inseriti nell’oggetto usando come riferimento l’immagine sotto per seguire le forme (selezionare il loops-Alt+L-Scale/Move)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(6).PNG)

- Per creare il rialzo presente nella parte superiore del manico rimpicciolire l'estremità ed estrudere la faccia (Edit Poly-Edge-selezionare l'estremità dell'oggetto-Scale-Polygon-selezionare la faccia-Extrude)
- Aggiungere dei swift loops vicino ai bordi, in modo che l'oggetto non si curvi con il Turbosooth in questo punto (Shift+R) 

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(7).PNG)

- Per modellare la curva della parte inferiore invece spostare i singoli vertici, partendo la quello centrale, fino ad ottenere una curva simile all'immagine (Edit Poly-Vertex-Move)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(8).PNG)

CREAZIONE DEL FORO PRESENTE NEL MANICO 
- Aggiungere dei loops nella parte inferiore dell'oggetto, formando un rettangolo in prossimità del buco (Shift+R)
- Divido la faccia rettangolare creata in 4 parti (Edit Poly-Polygon-Tassellate)
- Creo le diagonali del rettangolo unendo i vertici (Vertex-seleziono i vertici di una delle due diagonali-Connect) poi ripeto il procedimento con i vertici dell'altra diagonale 
- Creo un esagono partendo dal vertice centrale (Vertex-seleziono il vetrice centrale-Chamfer)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(10).PNG)

- Cancellare la faccia dell'esagono per ottenere il foro (Edit Poly-Polygon-selezionare la faccia dell'esagono-Canc)
- Unire i bordi dei fori creati (Edit Poly-Edge-Bridge)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(11).PNG) 

- Applico il Turbosmooth 

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(12).PNG)

CREAZIONE DELL'ELEMENTO ALLA BASE DEL MANICO IN ACCIAIO 
- Creare un piano e scalando o muovendo i loops creare la forma dell'elemento, aiutandosi con l'immagine dietro (Standard Primitives-Plane-Edit Poly-Edge-Scale/Move)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(13).PNG)

- Aggiungere dei loops nella parte inferiore dell'oggetto, formando un rettangolo in prossimità del buco (Shift+R)
- Divido la faccia rettangolare creata in 4 parti (Edit Poly-Polygon-Tassellate)
- Creo le diagonali del rettangolo unendo i vertici (Vertex-seleziono i vertici di una delle due diagonali-Connect) poi ripeto il procedimento con i vertici dell'altra diagonale 
- Creo un esagono partendo dal vertice centrale (Vertex-seleziono il vetrice centrale-Chamfer)
- Cancellare la faccia dell'esagono per ottenere il foro (Edit Poly-Polygon-selezionare la faccia dell'esagono-Canc)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(14).PNG)

- Trasformare l'esagono in un ottagono (Edit Poly-Edge-selezionare i bordi dell'esagono-Spherify)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(15).PNG)

- Aggiungere il Turbosmooth

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(16).PNG) 

- Adattare il piano creato alla curva del manico, spostando i singoli vertici, partendo dall'esterno (Edit Poly-Vertex-Move) 
- Dare un minimo di spessore al piano creato (Shell)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(17).PNG)

CREAZIONE DELL’ELEMENTO INTERMEDIO IN ACCIAO DELLO SCOVOLINO 
- Partire da un piano rettangolare per modellare la figura (Standard Primitives-Plane) 

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(18).PNG)

- Usando come riferimento la foto e scalare il bordo all'estremità (Edit Poly-Edge-Scale/Move)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(19).PNG)

- Dare uno spessore al piano (Shell o Edit Poly-Polygon-Extrude)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(20).PNG)

- Per realizzare la giuntura tra questo elemento e la semisfera, creare una linea che ne segua, nel modo più preciso possibile, il profilo (Shapes-Line-Bezier). Se la curva non viene come desiderata, è possibile modificare i vertici della linea, aggiustandone quindi l’andamento (selezionare la linea-Edit Poly-Vertex-Move)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(21).PNG)

- Creiamo in prolungamento dell’oggetto che seguirà, appunto, l’andamento della linea creata (selezionare l’oggetto-Edit Poly-Polygon-selezionare la faccia dove verrà realizzato il prolungamento-Extrude Along Spline-selezionare la linea-cancellare o nascondere la linea)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(22).PNG)
![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634(23).PNG)





