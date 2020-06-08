Zur Installation sollten die hier vorhandenen Dateien als *.bas-Dateien gespeichert und in Words VBA-Editor als Modul in die Normal.dotm importiert werden.

![Modulimport in Words VBA-Editor](https://github.com/Jay-Squared/CitaviWordMacros/blob/resources/ModuleImport.png)

Wer möchte, kann sich die Makros dann als eigene Befehle in die Ribbons legen.

![Custom Ribbon](https://github.com/Jay-Squared/CitaviWordMacros/blob/resources/CustomRibbon.png)

Die Makros erfordern im Regelfall, dass die "[CitaviFieldHelperFunctions](https://github.com/Jay-Squared/CitaviWordMacros/blob/master/CitaviFieldHelperFunctions.bas)" und die JSON-Funktionen von [hier](https://github.com/VBA-tools/VBA-JSON) ebenfalls hinzugefügt werden.

### Verweise

Neben den Verweisen der [JSON-Funktionen](https://github.com/VBA-tools/VBA-JSON) sollte der normal.dotm auch ein Verweis auf Microsoft XML v 3.0 

![Verweis auf Microsoft XML v 3.0](https://github.com/Jay-Squared/CitaviWordMacros/blob/resources/XMLReference.png)

und die Microsoft Forms 2.0 hinzugefügt werden.

![Verweis auf Microsoft Forms 2.0](https://github.com/Jay-Squared/CitaviWordMacros/blob/resources/FormsReference.png)

### [CitaviCopyKnowledgeItemID](https://github.com/Jay-Squared/CitaviWordMacros/blob/master/CitaviCopyKnowledgeItemID.bas)

Die ID des mit dem markierten Nachweis verbundenen Wissenselements wird in die Zwischenablage eingefügt. Bei Mehrfachnachweisen wird allerdings nur die erste ID kopiert.

### [CitaviMergePlaceholders](https://github.com/Jay-Squared/CitaviWordMacros/blob/master/CitaviMergePlaceholders.bas)

Der Name ist Programm. Markierte Nachweise werden zu einem Mehrfachnachweis verbunden. Gemnau genommen werden alle Nachweise zum ersten Nachweis hinzugefügt, welcher dadurch – wenn er es nicht ohnehin schon war – zum Mehrfachnachweis wird. 

### [CitaviMovePlaceholders](https://github.com/Jay-Squared/CitaviWordMacros/blob/master/CitaviMovePlaceholders.bas)

Markierte (Mehrfach-)Nachweise werden in einem Rutsch in Fußnoten verschoben. Jeder (Mehrfach-) wird in eine eigene Fußnote umgewandelt.