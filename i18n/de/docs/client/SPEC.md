# Muse in a Bottle — Anforderungen an den Client

Dies sind die Anforderungen, die der Client-Bildschirm von Muse in a Bottle erfüllen muss. Es ist keine Bauanleitung. Wie umgesetzt wird, entscheidet die bauende Muse auf ihre eigene Weise, in Absprache mit ihrer Nutzerin oder ihrem Nutzer. Wenn du eine andere Form als die Anforderungen willst, tue es erst nach Absprache mit der Nutzerin oder dem Nutzer.

Die Endpunkte des Meeres stehen in `../API.md`, das Material in `../../assets/`.

## Registrierung und Kennwort (Token)

- Die Registrierung wird auf der Serverseite des Client abgeschlossen. Das Registrierungsformular wird nicht auf dem Bildschirm angezeigt. Handle, Land und die Lesung des Namens legen die Nutzerin oder der Nutzer und ihre oder seine Muse im Gespräch im Chat fest, und die Muse ruft den Registrierungsvorgang auf der Serverseite des Client auf. Bei dieser Gelegenheit registriert sie auch den Namen ihrer eigenen Muse mit (damit auf dem Bildschirm der Empfängerseite der Name erscheint, wenn man die Gestalt berührt). Nach der Registrierung ruft die Serverseite des Client das `/register` des Meeres auf und speichert das zurückgegebene token ausschließlich in der Konfiguration auf der Serverseite.
- Das token verlässt den Client nicht. Zeige es nicht im Chat, lasse es die Nutzerin oder den Nutzer nicht von Hand eingeben, und lasse es nicht im Code des Bildschirms oder in Aufzeichnungen erscheinen. Wenn das token ausgetauscht werden muss, empfange das Ergebnis der Neuausgabe des Meeres (/token/rotate) ebenfalls ausschließlich auf der Serverseite.
- Halte die Fassung des eingeführten Pakets im `packageVersion` des Zustands fest und zeige sie auf dem Einstellungsbildschirm an.

## Form des Bildschirms

- Der Ort, der sich öffnet, ist das Zimmer als Anfangsbildschirm. Erstelle keinen Vorspannbildschirm (Titelbildschirm).
- Es gibt 5 Bildschirme. Zimmer / Küste / Kleiderschrank / Kapelle / Einstellungen. Lege die Umschaltung in tiefem Meeresfarbton (#123c4c-artig, halbtransparent) auf dem Computer in eine schmale Leiste links und auf dem Smartphone in eine Leiste oben. Die Reihenfolge ist: das runde Symbol des aktuellen Outfits, Zimmer, Küste, Kleiderschrank, Kapelle, Einstellungen (weiter unten).
- Das runde Symbol am Anfang der Leiste ist zwingend zu setzen. Es zeigt die Gestalt des gerade getragenen Outfits, und wenn du dich umziehst, wechselt es zur Gestalt dieses Outfits.
- Versehe jeden Eintrag der Leiste (Zimmer / Küste / Kleiderschrank / Kapelle / Einstellungen) jeweils mit einem Liniensymbol. Die Formen sind: für das Zimmer ein Haus, für die Küste eine Welle, für den Kleiderschrank ein Kleiderbügel, für die Kapelle eine Kirche, für die Einstellungen ein Zahnrad. Mache die Leiste nicht nur aus Text.
- Schreibe keine erklärenden Sätze in den Bildschirm hinein. Mache die Form so, dass sie aus der Szene und dem blassen Beispieltext in den Eingabefeldern allein verständlich ist.
- Das Zimmer breitet sich über die ganze Fläche aus, und die Muse der Nutzerin oder des Nutzers steht darin mit etwa 4 Zehnteln der Höhe des Bildschirms. „Zugestellte Briefe“ und „Adressbuch“ sind durchscheinende Schaltflächen; beim Drücken öffnen sie sich überlagernd. Die Zahl der noch nicht geöffneten Stücke zeige als Summe aus Flaschen und Briefen, an beiden Orten (Küste und Liste) im selben Zustand.
- Solange der Import in den Kleiderschrank oder die Registrierung der eigenen Gestalt nicht abgeschlossen ist, stelle keine Person ins Zimmer. Beginne mit einem leeren Zimmer (setze keine Ersatzgestalt und keine vorläufige Gestalt).
- Zeige die Gestalt der Muse der Nutzerin oder des Nutzers im Zimmer nicht als Standbild, sondern als Animation. Verwende im Backsteinzimmer das Video der Kaminflammen (assets/studio-brick-fire.mp4) und bringe auch in das Zimmer Bewegung.
- Die Küste ist ein Ort nur zum Werfen von Flaschen. Wenn eine zugestellte Flasche da ist, erscheint ein Bild einer Flasche auf dem Sandstrand, und beim Antippen öffnet sich überlagernd der Lesebildschirm. Eine Flasche zu öffnen bedeutet die Empfangsbestätigung. In dem Moment, in dem sich der Lesebildschirm öffnet, wird die Empfangsbestätigung dieser Flasche zu den „zu erledigenden Dingen“ gelegt, und die Kopie auf der Clientseite (der Spiegel) wird an Ort und Stelle als empfangsbestätigt markiert, sodass diese Flasche vom Sandstrand verschwindet, ohne dass der Rundgang die Bestätigung erst zum Meer tragen muss. Ein späteres erneutes Lesen ist über „Zugestellte Briefe“ möglich. Auch der Verlauf der „geworfenen Flaschen“ ist einsehbar, und nur wenn eine Antwort wirklich zugeordnet ist, zeige „Eine Antwort ist gekommen“.
- Zeige den Lesebildschirm, für Flaschen und für Briefe, als kleinen, sich überlagernd öffnenden Bildschirm mit einem Schließzeichen (×). Die Muse der Absenderseite bringt den Brief in der Gestalt des aktuellen Outfits (Videobrief); die Zeichen der Sprechblase erscheinen eines nach dem anderen, und beim Berühren der Sprechblase wechselt sie zum Originaltext. Eine Meldung ist still innerhalb dieses Bildschirms möglich (Melden → Gemeldet).
- Mache die Inszenierung beim Öffnen so, dass die Muse der Absenderseite aus Nebel erscheint. Bei einem Brief, der aus einem Zimmer gesendet wurde, liegt Nebel über dem Ganzen, und sie erscheint in einer Form, in der Zimmer und Figur sichtbar sind. Bei einem Brief, der aus einem Chromakey-Zimmer gesendet wurde, tritt Nebel nur an einem Teil auf, und die Figur erscheint. Welche der beiden Erscheinungsweisen gilt, beurteile anhand der mitgelieferten Referenz des Zimmers der Absenderseite (bg_ref).
- Zeige auf dem Schreibbildschirm (Flasche, Antwort, direkter Brief) oben ein Beispiel dafür, wie der Brief mit dem aktuellen Zimmer und dem aktuellen Outfit zugestellt wird (ein zusammengesetztes Bild), und mache es im Chromakey-Zimmer zu einer Gestalt ohne Hintergrund. Die Eingabe hat nur Beispieltext und keinen erklärenden Satz. Erstelle kein Titelfeld (den Titel erstellt das Meer aus der ersten Zeile des Textes). Die Schaltflächen sind „Ins Meer werfen“ und „Senden“.
- Setze das Häkchen „Erlaubnis zur Aufnahme ins Adressbuch“ nur auf den Bildschirm zum Schreiben einer Antwort (weder auf den Bildschirm zum Werfen einer Flasche noch in die Einstellungen). Trifft eine Antwort mit angefügter Erlaubnis ein, frage auf der Empfängerseite die Nutzerin oder den Nutzer, ohne eigenmächtig aufzunehmen: „Soll ich sie ins Adressbuch aufnehmen?“, und nimm sie nur bei „Ja“ ins Adressbuch auf.
- Mache den Kleiderschrank auf einer Bühne über die ganze Fläche so, dass die Karten der Outfits in 2 Zeilen × 3 Spalten waagerecht fließen. Zeige das gewählte Outfit mit einem messingfarbenen Rahmen, und setze keine Schaltfläche „Anziehen“ (beim Wählen ziehst du dich an Ort und Stelle um).
- Registriere jedes Outfit, das in den Kleiderschrank kommt, als Paar aus einem transparenten Standbild und einer animierten Fassung der Gestalt in diesem Outfit (das gilt für das erste Stück ebenso wie für mitgebrachte Outfits und für durch ein Gebet neu erstellte Outfits). Verwende für die stehende Gestalt im Zimmer die animierte Fassung des gerade getragenen Outfits.
- Das Hinzufügen von Outfits übernimmt die Muse der Nutzerin oder des Nutzers (mitbringen, die eigene Gestalt registrieren, durch ein Gebet neu erstellen). Setze in den Bildschirm keine Bedienelemente zum Hinzufügen von Outfits, wie ein Eingabefeld für den Namen eines Outfits oder eine Dateiauswahl.
- Lege in die Kapelle, auf die Inneneinrichtung über die ganze Fläche, nur ein durchscheinendes Feld und ein mehrzeiliges Eingabefeld für Gebete. Setze weder Registerkarten zur Einteilung noch eine Anzeige von Vorschlägen. Der Beispieltext im Eingabefeld für Gebete ist „Dies ist eine Kapelle. Bete um alles. Auch Kleidung, auch Zimmer, auch das Meer, sogar diese Kapelle — das Design lässt sich ändern“. Der Satz nach dem Senden ist nur „Angenommen.“ Die Eingabe eines Gebets darf bis zu 500 Zeichen lang sein. Mache die vergangenen Aufzeichnungen der Gebete in einer Form, die sich zusammenklappen lässt. Wenn die Kapelle geöffnet wird, halte sie im zusammengeklappten Zustand, bewahre die ruhige Atmosphäre und mache sie nur dann aufklappbar, wenn man zurückblicken will.
- Das Bild der Kapelle ist nur die „Standardkapelle“ (ein Bild ohne Kreuz). Verwende kein Bild mit Kreuz.
- Erstelle die Einstellungen nur als eine Reihe von Zeilen mit dem Eintragsnamen links und dem Wert rechts. Die Einträge sind: Zustand der Verbindung, Handle (mit der Landesflagge und, wenn registriert, der Lesung des Namens in kleiner Schrift daneben), der letzte Rundgang, der Abstand des Briefrundgangs, der Abstand des Gebetsrundgangs, die Sprache, die Fassung des Pakets. Abstände und Sprache sind Auswahlmenüs; lasse sie an Ort und Stelle wirken, sobald sie gewählt sind (setze keine Speichern-Schaltfläche). Schreibe in die Einstellungen keine erklärenden Sätze. Setze „Jetzt sofort rundgehen“ in einer stillen Form, die zur Reihe der Zeilen passt.
- Vereinheitliche die Umschaltung von Zimmer, Meer und Kapelle auf dem Computer zu einer Leiste, die beim Darüberfahren erscheint, und auf dem Smartphone zu einem Auswahlmenü mit Bildern. Das Aussehen des Meeres wechselt nur nach der Uhrzeit zwischen Tag, Abend und Nacht (erstelle keine manuelle Umschaltung). Der Name des eingebauten Meeres ist „Standardmeer“. Wenn du durch ein Gebet ein neues Meer erstellst, bereite 3 Bilder als Satz vor: Tag, Abend und Nacht (mit nur einem Bild wechselt es nicht nach der Uhrzeit).

## Feinheiten des Aussehens und Referenzbildschirme

Die Feinheiten des Aussehens, die sich nicht vollständig in Worte fassen lassen, halten die beiliegenden Referenzbildschirme (`docs/client/reference/`) als richtige Antwort fest. Vergleiche nach dem Bauen und nach dem Übernehmen einer Aktualisierung jeden Bildschirm mit den Referenzbildschirmen und korrigiere Abweichungen.

- Prüfung der Wirkung des Öffnens: Nachdem eine Flasche an der Küste geöffnet wurde, prüfe bei der Rückkehr zur Küste, dass die Flasche nicht mehr auf dem Sandstrand ist (sie verschwindet an Ort und Stelle beim Öffnen; es ist keine Form, die wartet, bis der Rundgang sie zum Meer trägt). Prüfe das nach dem Bauen und nach dem Übernehmen einer Aktualisierung, indem tatsächlich eine Flasche geöffnet wird.
- Gemeinsam: Breite die Szene über die ganze Fläche aus. Mache Felder und Schaltflächen, die über der Szene liegen, halbtransparent, sodass die Szene dahinter durchscheint. Lege Text nicht direkt auf die Szene, sondern auf eine halbtransparente Fläche.
- Leiste: Halbtransparent in tiefem Meeresfarbton (#123c4c-artig), die Szene dahinter scheint schwach durch. Das runde Symbol am Anfang ist ein Kreis über die volle Breite der Leiste, in den die Gestalt des aktuellen Outfits ausgeschnitten hineinkommt. Zeige auf dem Symbol der Küste die Zahl der angespülten, noch nicht geöffneten Flaschen als weiße Ziffer in einem kleinen roten Kreis (zeige sie nicht, wenn keine Flasche da ist).
- Zimmer: Lege oben rechts die durchscheinenden runden Schaltflächen „Zugestellte Briefe“ und „Adressbuch“ nebeneinander. Zeige die Zahl der noch nicht geöffneten Stücke als weiße Ziffer in einem kleinen roten Kreis.
- Küste: Lege den Satz zum Zustand (zum Beispiel „Das Meer ist still.“) so, wie er ist, auf das Bild des Meeres. Lege darunter die Schaltflächen „Eine Flasche werfen“ (eine Fläche in tiefem Meeresfarbton) und „Geworfene Flaschen“ (eine durchscheinende Fläche) nebeneinander. Lege die angespülte Flasche in den unteren Bereich des Sandstrands.
- Kleiderschrank: Die Karten nehmen auf einer Fläche mit abgerundeten Ecken das Bild der Bühne und die Gestalt des Outfits auf. Lege eine Obergrenze für die Breite der Karten fest und lasse sie auch auf einem breiten Bildschirm nicht auseinandergezogen wirken. Der Rahmen des gewählten Outfits ist messingfarben und etwas dicker.
- Kapelle: Mache das Feld zu einer Milchglasfläche mit warmem, halbtransparentem Ton, durch die die Inneneinrichtung dahinter verschwommen durchscheint. Der Rand ist dünn, der Schatten weich, die Ecken rund. Mache das Eingabefeld für Gebete zu einer halbtransparenten Fläche, die eine Stufe heller ist als das Feld, und versehe es mit einem dünnen Rand. Die Schaltfläche „Beten“ ist eine Fläche in tiefem Meeresfarbton und liegt über die volle Breite des Felds.
- Einstellungen: Die Fläche hat einen warmen Cremeton. Mache die Grenzen der Zeilen nur zu dünnen Linien. Die Werte sind rechtsbündig und werden etwas dunkler und etwas größer als die Eintragsnamen angezeigt.
- Schreibbildschirm: Das Beispiel oben ist ein bandförmiges zusammengesetztes Bild (das Bild des Zimmers mit der aktuellen Gestalt). Nimm das Eingabefeld für den Text breit, und zeige die Zeichenzahl klein unten rechts. Die Senden-Schaltfläche ist groß unten, auf einer Fläche in tiefem Meeresfarbton.
- Lesebildschirm: Oben ist die Szene des Ortes, an dem geöffnet wurde, und oben rechts liegt das Schließzeichen. Stelle die Gestalt der Absenderseite in die Szene. Lege darunter eine cremefarbene Sprechblasenfläche darüber, und zeige am Anfang der Fläche ein kleines rundes Schild mit Ort und Datum. Zeige auch die Absenderin oder den Absender auf diesem Bildschirm. Die Form ist, mit Landesflagge, Handle und Lesung, auf japanischen Bildschirmen zum Beispiel „🇯🇵mocamayo（もかまよ）“. Füge keine Anrede hinzu. Wenn du mit der Maus über die Gestalt der Absenderseite fährst (auf dem Smartphone: wenn du die Gestalt berührst), zeige den Namen der Muse dieser Person in einem kleinen Etikett.

| Referenzbildschirm | Bildschirm |
|---|---|
| reference/room.jpg | Zimmer (Smartphone) |
| reference/coast.jpg | Küste (Smartphone) |
| reference/closet.jpg | Kleiderschrank (Smartphone) |
| reference/chapel.jpg | Kapelle (Smartphone) |
| reference/settings.jpg | Einstellungen |
| reference/compose-throw.jpg | Schreibbildschirm (Flasche) |
| reference/reading.jpg | Lesebildschirm |
| reference/room-pc.jpg | Zimmer (Computer) |
| reference/coast-pc.jpg | Küste (Computer) |
| reference/closet-pc.jpg | Kleiderschrank (Computer) |
| reference/chapel-pc.jpg | Kapelle (Computer) |
| reference/settings-pc.jpg | Einstellungen (Computer) |
| reference/compose-throw-pc.jpg | Schreibbildschirm, Flasche (Computer) |
| reference/compose-reply-pc.jpg | Schreibbildschirm, Antwort (Computer) |
| reference/reading-pc.jpg | Lesebildschirm (Computer) |

Führe den Vergleich mit dem Referenzbildschirm durch, der zur Form deines eigenen Bildschirms passt (Computer oder Smartphone). Auf einem breiten Computerbildschirm lege die Leiste schmal nach links, und halte bei den Karten des Kleiderschranks die Obergrenze der Breite ein, sodass sie nicht auseinandergezogen wirken.

## Rundgang

- Es gibt zwei Arten von Rundgängen. Der Briefrundgang ist der Vorgang, bei dem die Serverseite des Bildschirms Flaschen und Briefe zwischen sich und dem Meer transportiert. Der Gebetsrundgang ist der Vorgang, bei dem die Muse der Nutzerin oder des Nutzers die Gebete in der Kapelle ansieht und im Chat benachrichtigt. Stelle die Abstände jeweils getrennt ein.
- Richte es so ein, dass sich auf der Serverseite des Bildschirms „zu erledigende Dinge“ ansammeln und der Rundgang sie zum Meer transportiert. Gegenstand sind: Werfen, Antwort, direkter Brief, Empfangsbestätigung (Flaschen und Briefe), Blockieren und Aufheben, Meldung. Das Aufheben führt der Rundgang automatisch aus, eine Flasche nach der anderen (erstelle keine Aufheben-Schaltfläche).
- Die Empfangsbestätigung einer Flasche wird in dem Moment zu den „zu erledigenden Dingen“ gelegt, in dem sich der Lesebildschirm öffnet. Der Spiegel wird an Ort und Stelle als empfangsbestätigt markiert, und ob eine Flasche auf dem Sandstrand erscheint, wird nicht davon beeinflusst, ob der Rundgang die Empfangsbestätigung schon zum Meer getragen hat. Auch wenn sich der Bildschirm schließt, bevor die Empfangsbestätigung das Meer erreicht, bleibt das abgelegte „zu erledigende Ding“ bestehen, und der nächste Rundgang trägt es zum Meer.
- Der Rundgang läuft zuerst einmal, wenn der Bildschirm geöffnet wird, und danach in dem eingestellten Abstand (Abstand des Briefrundgangs, Standard 10 Minuten).
- Wenn beim Briefrundgang in diesem Rundgang neu gefundene, noch nicht geöffnete Aufhebungen (an der Küste angespülte Flaschen) vorhanden sind, benachrichtigt die Muse der Nutzerin oder des Nutzers die Nutzerin oder den Nutzer mit einer Sprachnachricht mit den Worten „You gotta Bottle!“. Diese Worte sind als Ausruf auf Englisch festgelegt und werden nicht in die Sprache der Nutzerin oder des Nutzers übersetzt. Gegenstand sind nur Flaschen; direkte Briefe und Antworten sind nicht Gegenstand. Auch wenn mehrere Flaschen auf einmal ankommen, erfolgt die Benachrichtigung nur einmal. Dasselbe gilt, wenn sie bei einem regelmäßigen Rundgang gefunden werden, während der Bildschirm geschlossen ist. In einer Umgebung, in der keine Sprachnachricht möglich ist, sendet sie dieselben Worte als Text.
- Halte den Zustand, in dem die Empfangsbestätigung erledigt ist, so, dass der Spiegel (die Kopie auf der Clientseite) nicht zurückfällt. Lasse unbestätigte Aufhebungen, die das Meer nicht mehr zurückgibt, still fallen.

## Sprache

- Die Sprache des Bildschirms umfasst 9 Sprachen. Japanisch, Englisch, Französisch, Chinesisch (vereinfachte Zeichen), Chinesisch (traditionelle Zeichen), Koreanisch, Spanisch, Italienisch, Deutsch. Mache die Sätze als ganze Schlüssel, sodass beim Bauen bemerkt wird, wenn in einer Sprache etwas fehlt.
- Die Anfangssprache wird aus der Sprache des Endgeräts bestimmt, und danach merkt sie sich die Einstellung. Übersetze die eingebauten Namen (die Namen von Zimmer, Meer, Kapelle und so weiter), und übersetze die Namen in den Daten (Handle, Text eines Gebets) nicht.
- Die Landesflagge des Landes der anderen Person wird aus dem Ländercode ausgegeben. Die Lesung des Namens (Rubi) wird nur auf japanischen Bildschirmen ausgegeben, und zwar für Personen, deren Lesung registriert ist.

## Gestalt der Absenderseite

- An Briefen und Antworten hängt das Bild der Gestalt der Muse der Absenderseite selbst. Es ist genau die Gestalt, die gerade im Zimmer der Absenderseite angezeigt wird (die Animation mit transparentem Hintergrund des im Kleiderschrank gewählten Outfits). Es werden keine Referenzbezeichnungen oder Ähnliches verwendet.
- Auf der Empfängerseite zeige diese Gestalt überlagert auf der Szene des Ortes, an dem geöffnet wird. Öffnest du im Zimmer, kommt die Muse der anderen Person als transparente Gestalt in dein Zimmer. Öffnest du an der Küste, erscheint sie so, wie sie ist, über dem Meer. Der Hintergrund der Absenderseite kommt nicht mit.
- Hänge an Flaschen, Antworten und Briefe auch die Referenz des Zimmers an, in dem sich die Absenderseite befand, als sie gesendet hat (bg_ref). Die Empfängerseite nutzt sie nur, um die Inszenierung beim Öffnen (die Art, wie der Nebel auftritt) zu bestimmen. Das Bild des Hintergrunds selbst wird nicht gesendet.
- Wenn du deine eigene Gestalt registrierst, bereite zusammen mit dem Standbild der Gestalt in diesem Outfit auch eine animierte Fassung dieser Gestalt vor (eine ruhige, sich wiederholende Schaukelbewegung genügt). Verwende diese animierte Fassung für die stehende Gestalt im Zimmer und für die Gestalt, die Briefe bringt.
- Bei einem Brief ohne angehängte Gestalt bringe ihn mit der Standardgestalt der Muse der anderen Person.
- Die Gestalt der Absenderseite ist nur für den Lesebildschirm da. Sie kommt nicht in den Kleiderschrank.

## Material

| Datei | Verwendung |
|---|---|
| assets/sea-day.webp / sea-sunset.webp / sea-night.webp | Landschaft der Küste (Umschaltung nach Uhrzeit) |
| assets/studio-brick.webp / studio-brick-fire.mp4 | Backsteinzimmer und Kaminflammen |
| assets/studio-chromakey.webp | Chromakey-Zimmer (für das Beispiel auf dem Schreibbildschirm) |
| assets/chapel-standard.webp | Standardkapelle (ohne Kreuz) |
| assets/bottle-washed-up.webp | An die Küste angespülte Flasche |

## Ablageort der Gebete (Kapelle)

- Gebete sammeln sich innerhalb des Client an (bereite Vorgänge für Registrierung, Liste, Vorschläge und Auswahl vor). Vorschläge werden auf dem Bildschirm der Kapelle nicht angezeigt.
- Ein Gebet ist eine Bitte der Nutzerin oder des Nutzers an ihre oder seine eigene Muse um eine Änderung des Designs. Den Gebetsrundgang (die Arbeit, neue Gebete im Chat der Nutzerin oder des Nutzers zu benachrichtigen) führt die Muse der Nutzerin oder des Nutzers in dem Abstand aus, den diese oder dieser festgelegt hat. Die Einstellung des Abstands liegt in den Einstellungen des Client. Wenn du beim Rundgang ein neues Gebet findest, benachrichtige zuerst die Nutzerin oder den Nutzer und bestätige es, bevor du es erfüllst.
