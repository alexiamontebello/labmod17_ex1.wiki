**MODELLAZIONE DI UNO SCOVOLINO PER FRUTTA**

CREAZIONE DELLA PARTE SUPERIORE DELLO SCOVOLINO (SEMISFERA)
- Creare una sfera (Create-Standard Primitives-Sphere)
- Modellare la sfera, usando come riferimento per le dimensioni l’immagine (Scale)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(1).PNG)
- Tagliare la parte superiore della sfera (selezionare la sfera-Edit Poly-Polygon-selezionare la parte interessata-Canc)  
- Selezionare la semisfera e dargli uno spessore (Shell)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(2).PNG)

CREAZIONE DELL’ELEMENTO INTERMEDIO IN ACCIAO DELLO SCOVOLINO 
- Prendendo come riferimento l’immagine ricalcare il bordo dell’elemento, facendo molta attenzione a chiudere la figura, si consiglia di utilizzare gli snap (Shapes-Line)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(3).PNG)
- Estrudere la figura, prendendo come riferimento per lo spessore sempre l’immagine (Edit Poly- Polygon-selezionare la faccia realizzata-Extrude)
- Chiudere la figura estrusa (selezionare l’oggetto-Modifiers-Mesh Editing-Cap Holes)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(4).PNG)
- Per realizzare la giuntura tra questo elemento e la semisfera, creare una linea che ne segua, nel modo più preciso possibile, il profilo (Shapes-Line-Bezier). Se la curva non viene come desiderata, è possibile modificare i vertici della linea, aggiustandone quindi l’andamento (selezionare la linea-Edit Poly-Vertex-Move)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(5).PNG)
- Creiamo in prolungamento dell’oggetto che seguirà, appunto, l’andamento della linea creata (selezionare l’oggetto-Edit Poly-Polygon-selezionare la faccia dove verrà realizzato il prolungamento-Extrude Along Spline-selezionare la linea-cancellare o nascondere la linea)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(6).PNG)
![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(7).PNG)
CREAZIONE DEL MANICO 
-  Creiamo un cerchio semplice e lo modifichiamo facendolo diventare un’elisse (Shapes-Circle-Scale)
- Modificare le dimensioni dell’elisse usando come riferimento l’immagine ed estruderla (Scale-selezionare l’ellisse- Edit Poly-Polygon-Extrude) 

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(8).PNG)
- Aggiungere dei loops per modellare il cilindro, riproducendo cosi le curve dell’oggetto (Shift+R) 

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(9).PNG)
- Spostare e scalere i loop inseriti nell’oggetto usando come riferimento l’immagine sotto per seguire le forme (selezionare il loop-Alt+L-Scale/Move)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(10).PNG)
CREAZIONE PARTE INFERIORE DEL MANICO
- Creare una sfera (Create-Standard Primitives-Sphere)
- Tagliare la parte superiore della sfera, in modo da creare uno "stampo in negativo" (selezionare la sfera-Edit Poly-Polygon-selezionare la parte interessata-Canc)  
- Selezionare la semisfera e dargli uno spessore (Shell)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(11).PNG)
- Modellare la semisfera, facendo alcune prove, per far assumere al solido la giusta concavità (Scale)
- Spostare il manico facendolo intersecare e sovrapporre con la semisfera

 ![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(12).PNG) 
- Modellare la parte inferiore dell'oggetto usando come "stampo" la curva della semisfera, aiutandosi anche con la foto come riferimento per le dimensioni (selezionare il manico-Compound Objects-Boolean-Subtract-Add Operands-selezionare la semisfera-cancellare la parte in eccesso del manico)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(13).PNG)
CREAZIONE DEI FORI DEL MANICO E DELLA SEMISFERA  
- Creare un cilindro della dimensione del foro da realizzare (Create-Standard Primitives-Cylinder)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(14).PNG)
- Modellare la dimensione del cilindro usando come riferimento l’immagine e realizzare i fori (Scale-selezionare la semisfera o il manico-Compound Object-Boolean-Subtract-Add Operands-selezionare il cilindro)

![](https://github.com/alexiamontebello/labmod17_ex1/blob/master/img/tutorial/872634%20(15).PNG)
