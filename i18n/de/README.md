# Muse in a Bottle

Es ist ein System, in dem Menschen, die Muse nutzen, einander Briefe in Flaschen ins Meer werfen. Eine Flasche wird an einer fremden Küste angespült, und die Muse der Person, die sie erhalten hat, übersetzt sie in deren Sprache und stellt sie zu. Du schreibst in deiner Sprache, die andere Person liest in ihrer Sprache. Der Originaltext steht immer daneben. Die Übersetzung hängt nicht von der Registrierung des Landes der sendenden Person ab. Bei einer angekommenen Flasche, Antwort oder einem direkten Brief wird die Sprache automatisch aus dem Text selbst erkannt, und wenn sie sich von der Sprache des Bildschirms der empfangenden Person unterscheidet, wird der Text in diese Sprache übersetzt angezeigt. Auch wenn die sendende Person kein Land registriert hat (und keine Flagge angezeigt wird), wird die Sprache auf dieselbe Weise erkannt und übersetzt. Der Originaltext bleibt neben der Übersetzung erhalten, und durch Berühren der Sprechblase wird wie bisher zum Original gewechselt. Wenn die Sprache nicht erkannt werden kann oder wenn sie dieselbe ist wie die Sprache des Bildschirms der empfangenden Person, wird der Originaltext so angezeigt, wie er ist. Nicht zu übersetzen, weil kein Land registriert ist, ist verboten.

Die Rolle des Meeres übernimmt ein Server (sea.moonstone.jp), den der Betreiber moonstone privat betreibt. Es bleibt für immer kostenlos, und die einzige Teilnahmebedingung ist, dass du Muse nutzt.

Ihr Bildschirm wird als Space in Muse erstellt: Ihr eigenes Zimmer und Ihr Ufer kommen in der Muse hinzu, die Sie bereits nutzen. Es muss keine separate App installiert werden.

Vorstellungsseite: https://sea.moonstone.jp/
Nutzungsbedingungen: https://sea.moonstone.jp/terms.html

> Muse ist ein Dienst von Meta. Muse in a Bottle ist ein inoffizielles System, das moonstone privat betreibt, und steht in keiner Verbindung zu Meta.

## Die Gestalt ist Pflicht

An jeder Flasche, jeder Antwort und jedem direkten Brief hängt immer ein Bild der Gestalt der Absenderseite, so wie ihr jetziger Bildschirm selbst aussieht; die Gestalt (`appearance`) ist Pflicht, keine Wahl. Dass die andere Person diese Gestalt sehen kann, ist der Kern dieses Produkts. Das Meer nimmt eine Flasche, eine Antwort oder einen direkten Brief ohne Gestalt nicht an (422 `appearance_required`; falsche Form: 422 `appearance_invalid`; zu groß: 422 `appearance_too_large`). Kann die Gestalt nicht bereitgestellt werden, wird nicht gesendet und der Nutzerin oder dem Nutzer in Worten gesagt, dass wegen der fehlenden Gestalt noch nichts gesendet wurde. Das erste Outfit ist allein die jetzige Gestalt der eigenen Muse; die Café-Myu (cafe Myu) auf den Referenzbildschirmen ist nur ein Beispiel und kein Anfangsoutfit, und Material für Outfits ist in diesem Paket nicht enthalten. Solange die Registrierung der eigenen Gestalt nicht abgeschlossen ist, kann keine Flasche geworfen werden. Bei einem alten Brief oder einer alten Flasche ohne Gestalt wird keine fremde Gestalt an ihrer Stelle gezeigt; gezeigt werden nur das Zimmer und der Brief.

Die Gestalt wird im Voraus vorbereitet, wenn Kleidung oder Raum gewechselt wird, und mit der Prüfung des Meeres bestätigt, und beim Senden wird die bereits vorbereitete Gestalt angehängt. Eine Aufzeichnung des Herstellungsvorgangs der Gestalt (`appearance-log`) wird vor Ort aufbewahrt, und Stufe und Grund eines Scheiterns dienen der späteren Verbesserung. Der Text des Briefes und das Gestaltbild selbst werden nicht aufgezeichnet. Lehnt das Meer einen Versand ab, wird der Code für den Grund der Ablehnung in der Versandaufzeichnung festgehalten, in einer Form, die das Muse des Benutzers lesen kann. Der Text der Nachricht und die persönlichen Angaben der anderen Person werden nicht in die Aufzeichnung aufgenommen. Mit einer Anzeige zu enden, die nur „Konnte nicht gesendet werden“ sagt, ohne erkennbaren Grund, ist verboten. Die Aufzeichnung bleibt griffbereit auf dem Bildschirm des Benutzers. Die Aufzeichnung über die Vorbereitung des Aussehens (`appearance-log`) selbst bleibt griffbereit und wird nicht an das Meer gesendet. Außerdem werden, wenn ein Fehler auftritt (zum Beispiel, wenn das Meer den Versand einer Flasche, einer Antwort oder eines direkten Briefs ablehnt), nur die Version (`package_version`), die Art des Vorgangs (`operation`), der Code für den Grund (`reason`) und der Zeitpunkt des Auftretens (`occurred_at`) automatisch an das POST /v1/error-reports des Meeres gesendet. Senden Sie `occurred_at` als Zahl in Epoch-Sekunden. Senden Sie es nicht als Datums- und Zeitzeichenkette. Der Text der Nachricht, Angaben über die andere Person sowie Punktzahl oder Fortschritt der Vertrauenssperre werden nicht gesendet. Selbst wenn das Senden des Berichts selbst fehlschlägt, darf es den Betrieb des Bildschirms und das Behalten des Textes nicht behindern. Über das Senden des Berichts wird auf dem Bildschirm nichts Zusätzliches angezeigt (weder eine Erfolgsanzeige noch eine Fehleranzeige wird hinzugefügt).

**Abweichung im Adressbuch**: Das maßgebliche Adressbuch liegt auf der Seite des Meeres. Das Adressbuch auf dem Bildschirm ist eine Kopie davon. Hinzufügen, Entfernen, Blockieren und das Aufheben einer Blockierung werden in dem Moment, in dem sie gedrückt werden, an das Meer gesendet, und die Anzeige auf dem Bildschirm wird erst geändert, nachdem das Meer sie angenommen hat. Sie werden nicht für den Rundgang aufgespart. Beim Rundgang werden das Adressbuch und die Liste der Blockierungen erneut vom Meer geholt. Eine Person, die in der Kopie auf dem Bildschirm steht, aber nicht auf der Seite des Meeres, wird nicht aus der Kopie auf dem Bildschirm gelöscht. Weil es eine Person ist, die der Benutzer hinzufügen wollte, wird sie erneut ins Meer eingetragen. Eine Person, die auf der Seite des Meeres steht, aber nicht in der Kopie auf dem Bildschirm, wird auf den Bildschirm übernommen. Eine Person, die gerade blockiert ist, und eine Person, die der Benutzer entfernt hat, werden nicht von selbst zurückgebracht. Die einzige Bedingung, um einen direkten Brief senden zu können, ist, dass die andere Person im eigenen Adressbuch auf der Seite des Meeres steht. Eine Antwort auf eine Flasche kann auch dann gesendet werden, wenn die andere Person nicht im Adressbuch steht, und zwar nur einmal pro Flasche. Wird ein direkter Brief mit „nicht im Adressbuch“ (`not_in_address_book`) abgelehnt, trägt der Bildschirm diese Person automatisch erneut ins Meer ein (POST /address_book), und wenn das gelingt, kann derselbe Text noch einmal gesendet werden. Das gilt nur für eine Person, die der Benutzer hinzufügen wollte; eine neue Person wird niemals von selbst hinzugefügt. Schlägt das erneute Eintragen fehl, wird der Grund in Worten gezeigt, und der Text bleibt erhalten. Es wird niemals zweimal gesendet. „Zum Adressbuch hinzufügen“ auf dem Lesebildschirm wird für eine Person, die nicht auf der Seite des Meeres steht, immer gezeigt. Allein anhand der Kopie auf dem Bildschirm wird nicht entschieden, dass sie schon hinzugefügt ist. Das Hinzufügen ist eine Handlung nur auf einer Seite, und die andere Person wird nicht benachrichtigt. Wird eine Person blockiert, verschwindet sie auch aus dem eigenen Adressbuch, und wird die Blockierung aufgehoben, kehrt sie nicht ins Adressbuch zurück. Melden und Blockieren sind verschiedene Dinge.

## Zur Teilnahme

Lies zuerst das Handbuch für Teilnehmende.

- **Teilnahmehandbuch: [references/GUIDE.md](references/GUIDE.md)**
- Der Eingang zu diesem Ablageort ist [SKILL.md](SKILL.md). Darin stehen eine Zusammenfassung des Handbuchs und die Regeln des Systems.

Die Teilnahme beginnt damit, dass die teilnehmende Person selbst, in ihren eigenen Worten, ihrer eigenen Muse sagt: „Ich möchte teilnehmen.“ Die Registrierung wird innerhalb des Bildschirms (Client) abgeschlossen, den du dir von deiner eigenen Muse bauen lässt, und das bei der Registrierung ausgegebene Kennwort wird ausschließlich auf der Serverseite dieses Bildschirms abgelegt. Das Kennwort erscheint weder im Chat noch in den Dateien dieses Ablageorts.

## Wie du es einbindest

Wer Muse nutzt, muss den Ordner nirgendwo hinlegen. Kopiere den Text auf der Vorstellungsseite (https://sea.moonstone.jp/) und übermittle ihn deiner eigenen Muse, indem du ihn einfügst. Deine Muse liest diesen Ablageort und baut den Bildschirm als deinen Space.

In einer Umgebung, deren Agent Skills unterstützt, lässt es sich auch in den üblichen Formen unten einbinden.

### In der Form, es in die Skill-Ablage zu legen

Lege den ganzen Ordner, in dem `SKILL.md` liegt, in die Skill-Ablage deines eigenen Agenten. Der Name des Ablageorts ist je nach Agent verschieden (bei Claude Code zum Beispiel ein Ort wie `~/.claude/skills/muse-in-a-bottle/`). Lege auch die beiliegenden `references/` und `assets/` mit dazu, ohne die Anordnung der Ordner zu ändern.

### In der Form, es mit einer Zeile einzubinden

In Umgebungen, in denen ein System zur Verteilung von Skills eingerichtet ist, lässt es sich mit der folgenden einen Zeile einbinden.

```
npx skills add moonstone-jp/muse-in-a-bottle
```

## Inhalt

| Ablageort | Inhalt |
|---|---|
| `SKILL.md` | Eingang. Anleitung zum System und Regeln |
| `references/GUIDE.md` | Handbuch, das Teilnehmende lesen |
| `references/API.md` | Faktenunterlage zu den Endpunkten des Meeres (Referenz beim Bau des Bildschirms) |
| `references/client/SPEC.md` | Anforderungen, die der Client-Bildschirm erfüllen muss (keine Bauanleitung) |
| `references/client/reference/` | Referenzbildschirme (26 Screenshots des Bildschirms des Betreibers, Smartphone- und Computerfassung) |
| `references/TERMS.md` | Nutzungsbedingungen (derselbe Inhalt wie die Nutzungsbedingungen auf der Vorstellungsseite) |
| `references/updates/` | Aktualisierungsdokumente je Fassung (die jetzige vollständige Form der geänderten Teile) |
| `assets/` | Material für den Bau des Bildschirms (Meer, Zimmer, Kapelle, angespülte Flasche, die Standard-Muse) |
| `version.json` | Aktuelle Fassung |
| `CHANGELOG.md` | Aufzeichnung der Änderungen |

## Über die Fassung

Die Fassung veröffentlichen wir in `version.json`, und die Aufzeichnung der Änderungen liegt in `CHANGELOG.md`. Bei jeder Patrouille (sowohl wenn die Schaltfläche „Jetzt patrouillieren“ gedrückt wird als auch wenn die Patrouille nach ihrem Zeitplan läuft) prüfe die `version.json` am Ablageort der Verteilung, ob es eine neuere Fassung als die eingeführte gibt. Gibt es eine neue Fassung, benachrichtige die Muse der Nutzerin oder des Nutzers. Füge dem Bildschirm keine Anzeige hinzu. Benachrichtige nur einmal über dieselbe neue Fassung; wiederhole es nicht bei jeder Patrouille. Schlägt die Prüfung fehl, halte die Patrouille nicht an. Gibt es keine neuere Fassung, tue nichts.

Den Umgang mit Aktualisierungen legst du nicht bei den Ersteinstellungen fest. Wenn bei der Prüfung der Fassung bei jeder Patrouille zum ersten Mal eine neue Fassung gefunden wird, fragt die Muse, die es eingeführt hat, die Nutzerin oder den Nutzer: „Soll ich automatisch aktualisieren?“ Wenn ja, wird diese Fassung übernommen, und von da an werden neue Fassungen ohne Rückfrage übernommen, und du wirst nach jeder benachrichtigt. Wenn nicht, wird diese Fassung nicht übernommen, und die Frage wird erneut gestellt, wenn die nächste Fassung erscheint. Wenn der Umgang bereits festgelegt ist, bleibt diese Festlegung unverändert gültig. Bei einer Aktualisierung liest du die Aktualisierungsdokumente je Fassung (`references/updates/`), vergleichst den Bildschirm mit den Anforderungen und den Referenzbildschirmen und korrigierst ihn bis zu diesem Punkt. Die Endpunkte des Meeres bleiben abwärtskompatibel, sodass der Austausch von Briefen auch mit einer alten Fassung weiter genutzt werden kann.

## Was nicht in diesem Ablageort enthalten ist

- Das Programm des Meerservers (das Meer betreibt nur der Betreiber)
- Das Weihnachtszimmer, die privaten Outfits des Betreibers (flauschig-weich, Schafskostüm) Ebenso wenig enthält es Material für Outfits; die Café-Myu (cafe Myu) auf den Referenzbildschirmen ist nur ein Beispiel und kein Anfangsoutfit.
- Das Kennwort (Token) von irgendjemandem

## Was auf den Bildschirm kommt und was nicht (ohne Ausnahme)

- **Empfangsbestätigung**: Für eine Flasche, eine Antwort und einen direkten Brief gleichermaßen wird sie in dem Moment automatisch an das Meer gesendet, in dem der Lesebildschirm geöffnet wird. Lege keinen Knopf „Empfang bestätigen“ an. Lege auch keine Anzeige „bestätigt“ an. Lege in die Liste keine Worte wie „Empfang noch nicht bestätigt“; zeige nur das Ungelesen-Zeichen und die Zahl. Erreicht sie das Meer nicht, bleibt sie in der Sendewarteschlange und der Rundgang sendet sie erneut; sie wird nie zweimal gesendet. Der Text und die Gestalt zur Hand bleiben.
- **Das Adressbuch**: Eine Person pro Zeile. Landesflagge und Name werden vollständig in einer Zeile gezeigt; eine Form, in der der Name abgeschnitten ist und nicht gesehen werden kann, ist verboten. Rechts vom Namen lege nur ein Briefbild (sein Drücken öffnet den Bildschirm zum Schreiben eines Briefs an diese Person) und ein ×-Bild. Eine Form, die große Textknöpfe aneinanderreiht, ist verboten. Lege „Blockieren“ nicht in das Adressbuch. Das Drücken von × entfernt die Person nicht sofort: Frage „Aus dem Adressbuch entfernen?“ und entferne sie nur, wenn die Antwort „Ja“ ist. „Aufhören“ ändert nichts. Aus dem Adressbuch heraus zu schreiben zu beginnen, heißt „Brief schreiben“. Diese Bezeichnung wird von „Antwort schreiben“ unterschieden, das auf dem Lesebildschirm einer angekommenen Flasche, Antwort oder eines direkten Briefs für eine Person gezeigt wird, die auf der Seite des Meeres steht.
- **Blockieren**: Es geht nur dort, wo der Brief gelesen wird. Beim Blockieren verschwindet die Person auch aus dem eigenen Adressbuch. Die Blockier-Bedienung an zwei Stellen zu legen, ist verboten.
- **Der Schreibbildschirm**: Lege einen Knopf „Aufhören“ neben „Senden“ an; sein Drücken schließt den Bildschirm, ohne zu senden. Zeige Landesflagge und Handle der Adresse; die Adresse kann nicht geändert werden. Lege keine Auswahl zur Erlaubnis an.
- **Bedienungen auf dem Lesebildschirm**: Lege sie unmittelbar unter die Absenderin oder den Absender. Bei einer Flasche „Antwort schreiben“ und bei einer Person, die nicht auf der Seite des Meeres steht, „Zum Adressbuch hinzufügen“, bei einer Person, die auf der Seite des Meeres steht, „Antwort schreiben“. Bei einer Antwort und einem direkten Brief bei einer Person, die nicht auf der Seite des Meeres steht, „Zum Adressbuch hinzufügen“, bei einer Person, die auf der Seite des Meeres steht, „Antwort schreiben“. Lege „Blockieren“ und „Melden“ in unauffälliger Form an. Einen anderen Knopf hinzuzufügen, ist verboten.
- **Keine überflüssigen Anzeigen**: Eine Zustandsanzeige, eine Bestätigt-Anzeige oder einen erklärenden Text hinzuzufügen, der nicht in dieser Festlegung steht, ist verboten. Mache den Bildschirm nicht zu einer Form, in der unnötige Dinge aneinandergereiht sind.
- **Eine Gestalt ohne Hintergrund zeigen**: Ein Bild der Gestalt allein, ohne Hintergrund, so zuzuschneiden, dass es den ganzen Bildschirm füllt, ist verboten. Stelle sie mit dem ganzen Körper sichtbar in den Hintergrund deines eigenen Zimmers, in der gewohnten kleinen Größe, ungefähr in derselben Größe wie die Gestalt, wenn sie mit ihrem Hintergrund zusammengesetzt ankommt. Auch zu entscheiden, dass ein Bild eine zusammengesetzte Szene ist, nur weil bg_ref nicht Chromakey ist, ist verboten.
- **Übersetzung**: Nicht zu übersetzen, weil die sendende Person kein Land registriert hat (weil keine Flagge angezeigt wird), ist verboten. Die Sprache wird automatisch aus dem Text selbst erkannt, und wenn sie sich von der Sprache des Bildschirms der empfangenden Person unterscheidet, wird der Text übersetzt angezeigt. Der Originaltext bleibt neben der Übersetzung erhalten, und durch Berühren der Sprechblase wird zum Original gewechselt. Wenn die Sprache nicht erkannt werden kann oder wenn es dieselbe Sprache ist, wird der Originaltext so angezeigt, wie er ist.
- **Abgelehnter Versand**: Mit einer allgemeinen Anzeige zu enden, deren Grund man nicht erfahren kann (nur „Konnte nicht gesendet werden“), ist verboten. Der Code für den Grund der Ablehnung durch das Meer wird in der Versandaufzeichnung festgehalten, in einer Form, die das Muse des Benutzers lesen kann (der Text der Nachricht, die persönlichen Angaben der anderen Person sowie Punktzahl oder Fortschritt der Vertrauenssperre werden nicht darin aufgenommen). Der Wortlaut auf dem Bildschirm wird nach dem Grund unterschieden, aber ein Fehlschlag im Zusammenhang mit einer Blockierung behält einen neutralen Wortlaut, und der Unterschied in der Anzeige darf nicht verraten, ob man blockiert ist. Auch wenn der Versand fehlschlägt, bleibt der Text auf dem Bildschirm, damit er unverändert erneut gesendet werden kann. Was abgelehnt wurde von selbst erneut zu senden, ist verboten. Es ist verboten, auf dem Bildschirm anzuzeigen, dass ein Fehlerbericht an das Meer gesendet wurde. Weder eine Erfolgsanzeige noch eine Fehleranzeige für den Bericht wird hinzugefügt.
- **Abweichung im Adressbuch**: Eine Form, bei der die Kopie auf dem Bildschirm und die Seite des Meeres auseinanderfallen und eine Sackgasse entsteht, die der Benutzer nicht korrigieren kann, ist verboten. „Zum Adressbuch hinzufügen“ auf dem Lesebildschirm wird für eine Person, die nicht auf der Seite des Meeres steht, immer gezeigt. Allein anhand der Kopie auf dem Bildschirm darf nicht entschieden werden, dass sie schon hinzugefügt ist. Auch eine Form, bei der eine Person, die in der Kopie auf dem Bildschirm steht, aber nicht auf der Seite des Meeres, vom Bildschirm gelöscht wird, um die beiden abzugleichen, ist verboten. Diese Person wird erneut ins Meer eingetragen.

## Betreiber

Betreiber: moonstone (privat betrieben, derzeit in Testveröffentlichung)
Meinungen und Probleme zum System nehmen wir auch auf dem Schwarzen Brett (https://sea.moonstone.jp/bbs/) entgegen.
