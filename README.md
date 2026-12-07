# LifeOS

Mit LifeOS verwalte ich Dokumente, Aufgaben und Termine auf Windows und Android. Die Daten liegen als Dateien auf den Geräten. Für den Austausch zwischen Laptop und Handy habe ich einen verschlüsselten Abgleich im lokalen WLAN eingebaut.

## Einen Scan richtig ablegen

Eine eingescannte Rechnung kann mehrere Namen und Daten enthalten. Auf einer Laborrechnung stehen etwa der Absender, das Rechnungsdatum und das Datum einer früheren Untersuchung. Für die Ablage macht es einen Unterschied, welches Datum die App übernimmt.

Nach der Texterkennung schlägt LifeOS Absender, Datum und Kategorie vor. Ich prüfe diese Logik mit erfundenen Dokumenten. Ein Testfall enthält einen Versicherer, dessen Name nur im Text auftaucht. Ein weiterer prüft, dass ein Datum aus einer Tabelle nicht versehentlich als Briefdatum übernommen wird. Ein Treffer nur in der Fußzeile wird zur Prüfung markiert.

So lässt sich eine Änderung an der automatischen Ablage wiederholt an denselben Beispielen testen, ohne persönliche Unterlagen zu verwenden.
