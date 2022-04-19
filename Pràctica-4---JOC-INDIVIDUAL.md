OPCIONS FUNCIONIN AMB EL JOC DE PHASER.IO:
Igual que en les pràctiques anteriors, per obtenir les opcions utilitzem el mètode del localStorage getItem, i gràcies a això ja podem obtenir el nombre de cartes i dificultat. Cal destacar que inicialment el joc només estava pensat per quatre cartes. És per aquest motiu, que tant per afegir les imatges, com per crear les cartes, he utilitzat dos for que depenent de les opcions, creïn mes o menys cartes.

Per la dificultat (mostrar les cartes uns segons + menys clics per perdre) he utilitzat:
- this.time.addEvent()
Aquest mètode permet cridar una funció quan passen uns quants segons (delay). Així que he mostrat les cartes fent el disableBody i al cap de uns segons determinates les he tornat a amagar amb el enableBody.

El sistema de puntuació és igual que en la pràctica anterior, com més dificultat mes punts resta cada fallo.


CARTES ALEATORIES:
Gràcies a un for, he afegit més o menys cartes (depenent de les opcions) a una nova array. I per fer que siguin aleatories simplement he utilitzat el mètode array.sort().


CARTES MOSTRANT-SE 1 SEGON:
Igual que per mostrar les cartes un temps deteminat el principi, he fet el mateix quan el jugador realitza un fallo. Tot i això, totes les accions que venien després de la funció que es crida el cap d'uns segons (com que es el segon temportitzador hi ha una nova funció), les he hagut de posar dins del pròpi mètode per poder amagar i mostrar les cartes correctament.


SEGON MODE DE JOC (DIFICULTAT AUGMENTADA):
Per Organització he creat un nou butó al menu per accedir el nou mode de joc. He copiat els scripts i els htmls del primer joc de phaser.io. Coses que he canviat: quan el jugador guanya el joc, es torna a cridar el mètode create, pero aquest cop amb dificultat diferent i cartes diferents. Això significa, que aquest tipus de joc no depèn de les opcions, sinó del nivell en el què estàs. Quan ja no queden més cartes a afegir ni més dificultat a augmentar s'acaba el joc.

TENIR RÀNQUING:
Igual que el load game, he creat un html on per cada partida perduda del mode de joc 2 es guardi una partida amb (numero de partida, nivell assolit i dificultat assolida). Per fer-ho he reutilitzat part del codi de game cotrolles (l'apartat de local_save: function()) per guardar partides però només amb els atributs ja comentats. Seguidament, des del propi fitxer html es fa un for cridant el vue (v-for) i mostrant un text <p> per partida amb els seus atributs.

Eloi Andreu Serra
Moltíssimes gràcies.