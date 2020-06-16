Zur Installation sollten die hier vorhandenen Dateien als *.bas-Dateien gespeichert und in Words VBA-Editor als Modul in die Normal.dotm importiert werden.

![Modulimport in Words VBA-Editor](https://github.com/Jay-Squared/CitaviWordMacros/blob/resources/ModuleImport.png)

Wer möchte, kann sich die Makros dann als eigene Befehle in die Ribbons legen.

![Custom Ribbon](https://github.com/Jay-Squared/CitaviWordMacros/blob/resources/CustomRibbon.png)

Die Makros erfordern im Regelfall, dass die "[CitaviFieldHelperFunctions](https://github.com/Jay-Squared/CitaviWordMacros/blob/master/CitaviFieldHelperFunctions.bas)" und die JSON-Funktionen von [hier](https://github.com/VBA-tools/VBA-JSON) ebenfalls hinzugefügt werden.

### Verweise

Die Verwendung der Makros erfordert, dass der normal.dotm [Verweise hinzugefügt](https://docs.microsoft.com/de-de/office/vba/language/how-to/check-or-add-an-object-library-reference) werden. 

Für die [Json-Funktion](https://github.com/VBA-tools/VBA-JSON) sind die folgenden Verweise erforderlich:

* Microsoft-Scripting Runtime. 

* Import der [VBA-Dictionary-Klasse](https://github.com/VBA-tools/VBA-Dictionary) 

Des Weiteren erfordern die hier verlinkten Makros selber die folgenden Verweise:

* Microsoft XML v 3.0

![Verweis auf Microsoft XML v 3.0](https://github.com/Jay-Squared/CitaviWordMacros/blob/resources/XMLReference.png)

* Microsoft Forms 2.0

![Verweis auf Microsoft Forms 2.0](https://github.com/Jay-Squared/CitaviWordMacros/blob/resources/FormsReference.png)

* Microsoft VBSCripts Regular Expressions 5.5

![Verweis auf Microsoft Forms 2.0](https://github.com/Jay-Squared/CitaviWordMacros/blob/resources/ReferencesRegExp.png)

### [CitaviCopyKnowledgeItemID](https://github.com/Jay-Squared/CitaviWordMacros/blob/master/CitaviCopyKnowledgeItemID.bas)

Die ID des mit dem markierten (Mehrfach-)Nachweis verbundenen Wissenselements wird in die Zwischenablage eingefügt. Es reicht auch aus, wenn sich der Cursor nur innerhalb eines Nachweisfeldes befindet, es muss nicht das gesamte Feld markiert werden. Wird ein Mehrfachnachweis markiert oder steht der Cursor in einem Mehrfachnachweisfeld werden ggf. soweit vorhanden die IDs aller Nachweise innerhalb des Mehrfachnachweises kopiert, selbst wenn der Cursor oder die Markierung nur einen Einzelnachweis innerhalb eines Mehrfachnachweises erfasst. Wenn mehrere (Mehrfach-)Nachweise markiert sind, werden die IDs aller erfassten Mehrfachnachweise kopiert. Anhand der IDs kann innerhalb der Wissensorganisation in Citavi mithilfe des [AddOns QuotationsToolbox](https://github.com/Jay-Squared/QuotationsToolbox/wiki/Beschreibung#6-phase-die-arbeit-an-der-publikation-in-word) ein Filter erstellt werden, welcher so nur die Wissenselemente anzeigt, welche mit den markierten Nachweisen verbunden sind.

### [CitaviMergePlaceholders](https://github.com/Jay-Squared/CitaviWordMacros/blob/master/CitaviMergePlaceholders.bas)

Markierte Nachweise werden zu einem Mehrfachnachweis verbunden. Genau genommen werden alle Nachweise zum ersten Nachweis hinzugefügt, welcher dadurch – wenn er es nicht ohnehin schon war – zum Mehrfachnachweis wird. 

### [CitaviMovePlaceholders](https://github.com/Jay-Squared/CitaviWordMacros/blob/master/CitaviMovePlaceholders.bas)

Markierte (Mehrfach-)Nachweise werden in einem Rutsch in Fußnoten verschoben. Jeder (Mehrfach-)Nachweis wird in eine eigene Fußnote umgewandelt.