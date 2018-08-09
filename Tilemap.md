# Tilemap (.tmx)
## Layersteuerung
Die Liste mit den „Radiobuttons“ sind alle erstellten Layer. Der unterste Layer in der Liste wird über den anderen Layern im Hauptfenster gezeichnet. Der „Radiobutton“ zeigt den aktuellen Layer. Auf ihm wird gezeichnet.
Fährt man mit der Maus über einen Layer, so wird nur dieser Layer temporär im Hauptfens-ter gezeichnet.

![](https://raw.githubusercontent.com/robert-graf/Cirius/master/doc/map_layer.png)


Knöpfe von links nach rechts:
1.	Layer erstellen
2.	Layer kopieren
3.	Layer umbenennen
4.	Kartengröße ändern
5.	Layer löschen
6.	Toggelbutten: Ist er ausgewählt, dann werden alle Layer bis auf den aktuellen Layer transparent gezeichnet. 
## Tilesets verwalten
Tileset fügt man mit Drag and Drop aus dem Baum links hinzu.

Tilesets, die nicht mehr in Verwendung sind, können mit „TileMap/clear unused TileSet“ ent-fernt werden. Zur Klarheit was gelöscht wird, wird eine Statistik ausgegeben. Rot bedeutet, dass das Tilemap entfernt wird, wenn mit „Ja“ bestätigt wird.

![](https://raw.githubusercontent.com/robert-graf/Cirius/master/doc/map_statisic.png)
![](https://raw.githubusercontent.com/robert-graf/Cirius/master/doc/map_ts.png)









 
## Zeichnen
Das Dropdown Menü (oben) ist zur Auswahl des aktuellen Tileset.   

Im Hauptfenster ist das Bild des Tileset zu sehen. Der weiß-schwarze Rahmen zeigt die ak-tuell ausgewählten Tiles. Mit Klicken und Ziehen verändert sich dieser Bereich. Diese ausge-wählten Tiles werden zum Zeichnen verwendet. 

Knöpfe von oben nach unten:
1. Kein Zeichen
2. Zeichen mit zyklischer Wiederholung*
3. Rechteck mit zyklischer Wiederholung*
4. Rechteck mit Rändern**
5. Stempeln (Einfügen genau der Tileauswahl)
6. Löschen

7. Zeichen mit AutoTile***
8. Rechteck mit AutoTile***
9. Löschen mit AutoTile***
10. Unterbinde Verbindung für AutoTile

![](https://raw.githubusercontent.com/robert-graf/Cirius/master/doc/map_zeichnen.png)
![](https://raw.githubusercontent.com/robert-graf/Cirius/master/doc/map_rec.png)

    

***AutoTile

![](https://raw.githubusercontent.com/robert-graf/Cirius/master/doc/map_auto.png)
![](https://raw.githubusercontent.com/robert-graf/Cirius/master/doc/map_sisters.png)

In Tileset-Editor können Tiles miteinander verknüpft werden. Das AutoTile-Tool entscheidet durch die Einstellungen des Tileset, ob eine Kante, Ecke, Füllfläche oder Pfad hinzugefügt werden soll. Ist kein perfektes Tile vorhanden, so wählt das Programm ein möglichst sinnvol-les Tile aus. Haben mehre Tiles die gleiche Aufgabe, so wird zufällig ein Tile ausgewählt. 
Zu 10)
Mit dem Tool können Kanten markiert werden. Sie verhindern, dass sich Tiles über Autotile verbinden. Mit linke Maustaste Kanten hinzufügen und mit Umschalter + linke Maustaste Kanten wieder entfernen. Diese Kanten werden aktuell nicht abgespeichert, noch ist „Rück-gängig“ implementiert. 
Hinweis: Diesem Tool fehlt noch etwas mehr „polish“ und ist daher noch etwas schwammig in der Handhabung. 

Während ein AutoTile-Befehle aktiv sind, sind nur die in Tileset erstellten AutoTile sichtbar, statt das ganze Tileset. 

# Erweiterungen

* Animierte Tiles (scroll, erscheinen, blend)
* Verteilungslogic
* Window (Autotile) in Hauptbildschrim integrieren.
* Sissortool updaten.
* Repairtool für autotile
* Komprimurng veränderbar machen