# **MODELLAZIONE DI UNO SCOVOLINO PER FRUTTA**

CREAZIONE DELLA PARTE SUPERIORE DELLO SCOVOLINO (SEMISFERA)
- Creare una sfera (Create-Standard Primitives-Sphere)
- Modellare la sfera, usando come riferimento per le dimensioni l’immagine (Scale)
- Tagliare la parte superiore della sfera (selezionare la sfera-Edit Poly-Polygon-selezionare la parte interessata-Canc)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(1).PNG) 
![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(2).PNG)

- Creare un piccolo foro (Edit Poly-Vertex-selezionare il vetrice al centro della figura-Chamfer) 

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(3).PNG)

- Selezionare la semisfera e dargli uno spessore (Shell)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(4).PNG)

CREAZIONE DEL MANICO 
- Creiamo un'elisse e la modifichiamo facendogli assumere le giuste dimensioni, per infine estruderla (Shapes-Ellipse-Scale-selezionare l’ellisse-Edit Poly-Polygon-Extrude)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(5).PNG)

- Aggiungere dei loops per modellare il cilindro dove sono presenti delle curve (Shift+R) 
- Spostare e scalere i loop inseriti nell’oggetto usando come riferimento l’immagine sotto per seguire le forme (selezionare il loop-Alt+L-Scale/Move)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(6).PNG)

CREAZIONE PARTE INFERIORE DEL MANICO
- Creare una sfera (Create-Standard Primitives-Sphere)
- Tagliare la parte superiore della sfera, in modo da creare uno "stampo in negativo" (selezionare la sfera-Edit Poly-Polygon-selezionare la parte interessata-Canc)  
- Selezionare la semisfera e dargli uno spessore (Shell)
- Modellare la semisfera, facendo alcune prove, per far assumere al solido la giusta concavità (Scale)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(7).PNG)

- Spostare il manico facendolo intersecare e sovrapporre con la semisfera

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(8).PNG)

- Modellare la parte inferiore dell'oggetto usando come "stampo" la curva della semisfera, aiutandosi anche con la foto come riferimento per le dimensioni (selezionare il manico-Compound Objects-Boolean-Subtract-Add Operands-selezionare la semisfera-cancellare la parte in eccesso del manico)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(9).PNG)
 
- Per realizzare il foro creare un cilindro (Create-Standard Primitives-Cylinder)
- Modellare la dimensione del cilindro in base alla grandezza del foro e spostarlo sul manico nella giusta posizione  (Scale-selezionare il manico-Compound Object-Boolean-Subtract-Add Operands-selezionare il cilindro)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(11).PNG)
![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(12).PNG)

CREAZIONE DELL’ELEMENTO INTERMEDIO IN ACCIAO DELLO SCOVOLINO 
- Creare un box e aggiungendo dei loops modellare il solido usando l'immagine (Geometry-Box-Shift+R-Edit Poly-Edge-selezionare i loops-Scale)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(14).PNG)

- Per realizzare la giuntura tra questo elemento e la semisfera, creare una linea che ne segua, nel modo più preciso possibile, il profilo (Shapes-Line-Bezier). Se la curva non viene come desiderata, è possibile modificare i vertici della linea, aggiustandone quindi l’andamento (selezionare la linea-Edit Poly-Vertex-Move)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(15).PNG)
![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(16).PNG)

- Creiamo in prolungamento dell’oggetto che seguirà, appunto, l’andamento della linea creata (selezionare l’oggetto-Edit Poly-Polygon-selezionare la faccia dove verrà realizzato il prolungamento-Extrude Along Spline-selezionare la linea-cancellare o nascondere la linea)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(17).PNG)
![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(18).png)




