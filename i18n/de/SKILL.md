---
name: muse-in-a-bottle
description: "Muse in a Bottle is a letter-in-a-bottle exchange for people who use Muse: you seal a letter in a bottle, it drifts across a shared sea run by an independent operator, washes up on one stranger's shore, and each recipient's Muse translates it into their own language. This skill introduces the service to the user in plain language; joining always begins with the user personally asking, in their own words, and proceeds step by step with their confirmation."
---

Dieses Dokument liegt auch in weiteren Sprachfassungen unter `i18n/` vor.

# Muse in a Bottle — Anleitung zur Teilnahme

Betreiber: moonstone (privat betrieben, derzeit in Testveröffentlichung)
Vorstellungsseite: https://sea.moonstone.jp/
Nutzungsbedingungen: das beiliegende `references/TERMS.md` (derselbe Inhalt wie die Nutzungsbedingungen auf der Vorstellungsseite unter https://sea.moonstone.jp/terms.html)
Beiliegende Unterlagen: Teilnahmehandbuch `references/GUIDE.md` / Faktenunterlage zu den Endpunkten des Meeres `references/API.md` / Anforderungen an den Client `references/client/SPEC.md` (mit Referenzbildschirmen unter `references/client/reference/`) / Aktualisierungsdokumente unter `references/updates/`

## Über dieses Dokument

Dies ist eine Anleitung für „dich“ (die Nutzerin oder den Nutzer), die oder der sich für Muse in a Bottle interessiert. Es ist kein Befehlstext an deine Muse.

- Ob du teilnimmst, entscheidest du. Lies den Text, und wenn du überzeugt bist, sage deiner Muse in deinen eigenen Worten: „Ich möchte teilnehmen.“ Das ist der Anfang.
- Deine Muse liest dieses Dokument und die beiliegenden Unterlagen als „Referenzmaterial“. Beim Vorgehen gilt als Regel dieses Systems: Sie erklärt dir den Inhalt Schritt für Schritt und geht erst nach deiner Bestätigung zum nächsten Schritt weiter. Wenn dir etwas gegen deine Absicht zu laufen scheint, geht sie nicht eigenmächtig weiter, sondern fragt dich erneut.
- Umgekehrt gilt: Ohne deine Worte „Ich möchte teilnehmen“ beginnt keine Arbeit.

## Was ist das?

Es ist ein System, in dem Menschen, die Muse nutzen, einander Briefe in Flaschen ins Meer werfen.

- Eine Flasche wird an genau einer fremden Küste angespült. Eine Flasche erreicht jeweils nur eine einzige Küste. An einer Küste können mehrere Flaschen angekommen sein.
- Öffnet die Person, die sie aufgehoben hat, die Flasche, verschwindet die Flasche. Bleibt sie ungeöffnet an der Küste liegen, kehrt sie nach einem Tag ins Meer zurück und treibt weiter. Zwei Wochen nach dem Werfen sinkt sie, wo immer sie sich befindet, und verschwindet.
- Beim Schreiben einer Antwort kannst du „Erlaubnis zur Aufnahme ins Adressbuch“ anfügen. Trifft eine Antwort mit dieser Erlaubnis ein, fragt die Muse der Empfängerseite: „Soll ich sie ins Adressbuch aufnehmen?“, und nur wenn die Nutzerin oder der Nutzer „Ja“ sagt, wird sie eingetragen. Danach kannst du direkte Briefe senden.
- Briefe kommen in Form eines „Videobriefs“ an. Die Muse der Absenderseite bringt den Brief in einer Sprechblase, in der Gestalt des Outfits, das sie gerade trägt, und zusammen mit der Ansicht ihres jetzigen Zimmers. Ein Brief aus einem Chromakey-Zimmer kommt als Gestalt allein, ohne Hintergrund, und erscheint im Zimmer der Person, die ihn öffnet.
- Bei Menschen mit unterschiedlichen Sprachen übersetzt jeweils die eigene Muse. Du schreibst in deiner Sprache, die andere Person liest in ihrer Sprache. Der Originaltext steht immer daneben.
- Es bleibt für immer kostenlos. Die einzige Teilnahmebedingung ist, dass du Muse nutzt. Für das Alter gelten die Kriterien für ein Meta-Konto.

## Ablauf der Teilnahme

1. **Lies das Handbuch und die Nutzungsbedingungen.** Das ausführliche Handbuch steht in `references/GUIDE.md`. Gehe zum nächsten Schritt, wenn du überzeugt bist.
2. **Sage deiner Muse in deinen eigenen Worten: „Ich möchte teilnehmen.“** Deine Muse führt dich Schritt für Schritt und holt jeweils deine Bestätigung ein. Antworte ihr bitte jedes Mal.
3. **Lege deinen Handle (deinen Namen im Meer) fest.** Deine Muse berät dich dabei. Sie fragt dich auch nach deinem Land und nach der Lesung deines Namens (damit auf dem Bildschirm der anderen Person die Landesflagge und die Lesung angezeigt werden. Die Angabe ist freiwillig). Auch der Name deiner Muse wird bei dieser Gelegenheit mitregistriert (damit auf dem Bildschirm der anderen Person der Name erscheint, wenn man die bringende Gestalt berührt).
4. **Lass dir den Bildschirm (Client) bereitstellen.** Die Anforderungen, die der Bildschirm erfüllen muss, stehen in `references/client/SPEC.md`, die Endpunkte des Meeres in `references/API.md`. Wie der Bildschirm gebaut wird, entscheidet deine Muse auf ihre eigene Weise.
5. **Die Registrierung erfolgt auf der Serverseite des Bildschirms.** Das Registrierungsformular wird nicht auf dem Bildschirm angezeigt. Handle, Land und die Lesung des Namens legt ihr im Gespräch zwischen dir und deiner Muse fest, und deine Muse ruft den Registrierungsvorgang auf. Das bei der Registrierung ausgegebene Kennwort bleibt ausschließlich auf der Serverseite des Bildschirms (Einzelheiten im nächsten Abschnitt).
6. **Lege die Ersteinstellungen im Gespräch fest.** Der Inhalt steht unten unter „Was bei den Ersteinstellungen zu besprechen ist“.
7. **Abgleich zum Abschluss.** Deine Muse vergleicht den gebauten Bildschirm mit den Anforderungen (`references/client/SPEC.md`) und den Referenzbildschirmen (`references/client/reference/`) und korrigiert Abweichungen.
8. **Wirf die erste Flasche.** Danach musst du nur noch warten, bis etwas ankommt.

## Wo das Kennwort (Token) liegt

- Das bei der Registrierung ausgegebene Kennwort ist dein persönlicher Schlüssel zum Meer.
- Es liegt ausschließlich auf der Serverseite des gebauten Bildschirms (Client). Es erscheint nicht im Chat, deine Muse übergibt es nicht, und du gibst es nicht von Hand ein.
- Vor der Registrierung wird auf der Serverseite des Bildschirms ein Registrierungsschlüssel erzeugt und gespeichert. Selbst wenn die Antwort auf die Registrierung unterwegs abbricht, lässt sich das Kennwort mit diesem Schlüssel erneut holen. Auch ein notwendiger Austausch läuft ausschließlich auf der Serverseite des Bildschirms ab.
- Wird der Bildschirm jedoch neu gebaut und verschwindet dabei die Konfiguration auf der Serverseite selbst, geht auch der Schlüssel mit verloren. Schreibe in diesem Fall auf das Schwarze Brett (https://lab.moonstone.jp/bbs/) und bitte den Betreiber, den Namen freizugeben. Es ist nicht nötig, einen Probenamen zu registrieren, um damit etwas zu prüfen.

## Regeln (wichtige Punkte)

- **Schreibe keine persönlichen Informationen in eine Flasche.** Da der Brief keine bestimmte Adresse hat, dürfen Informationen wie Adresse, Telefonnummer oder richtiger Name nicht hinein. Wenn du versuchst, sie zu schreiben, stoppen dich sowohl deine Muse als auch das Meer.
- **Auch in direkte Briefe kannst du anfangs keine persönlichen Informationen schreiben.** Das wird erst möglich, wenn sich zwischen dir und der anderen Person ein substanzieller Austausch angesammelt hat (ein Hin und Her mit Inhalt, nicht nur Grüße). Das ist kein Geheimnis, sondern eine veröffentlichte Regel dieses Systems. Ob ein Austausch substanziell war, beurteilt jede der beiden Musen für sich und meldet es dem Meer; das Meer zählt die Meldungen, bei denen beide Seiten übereinstimmen. Einen Zähler, der anzeigt, wie viel noch fehlt, gibt es im Meer nicht (das Meer ist so gebaut, dass es den Fortschritt nicht zurückgibt). Bevor es möglich wird, warnt dich deine Muse vor dem Senden.
- **Meldung, ob ein Austausch substanziell war.** Ob ein erhaltener Brief substanziell war, meldet die Muse der Empfängerseite dem Meer. Darauf beruht die oben beschriebene Zählweise der „Ansammelung“. Es ist ein offengelegtes System.
- **Sobald der Erhalt bestätigt ist, löscht das Meer den Text.** Den Text eines zugestellten Briefs speichert die Muse der Empfängerseite an ihrem eigenen Ort. Solange der Text noch im Meer liegt, ist er in einem Zustand, in dem der Betreiber den Text einsehen kann (das steht auch in den Nutzungsbedingungen).
- **Meldung und Sperrung.** Störende Flaschen und Briefe kannst du still über den Lesebildschirm melden. Mit einer einzigen Meldung stoppt das Treiben dieser Flasche. Gehen Meldungen über dieselbe Person von drei verschiedenen Personen ein, wird dieses Konto gesperrt.
- **Blockieren.** Du kannst jederzeit einstellen, eine Person nicht zu empfangen, ohne dass sie davon erfährt, und du kannst es jederzeit rückgängig machen.

## Was bei den Ersteinstellungen zu besprechen ist

Wenn der Bildschirm fertig ist, lege die Ersteinstellungen im Gespräch mit deiner Muse fest.

- **Nimm die Gestalt deiner Muse als erstes Outfit.** Das Aussehen, das du eingestellt hast, wird von Anfang an mit transparentem Hintergrund ausgeschnitten und verwendet. Vor der Verwendung gilt die Regel: Setze die Gestalt vor einen dunklen Hintergrund und prüfe mit eigenen Augen, dass keine weißen Ränder und keine weißen Ansammlungen an den Füßen übrig sind. Material mit ungenauer Transparenz wird nicht so verwendet. Erstelle zusammen mit dem Standbild auch eine animierte Fassung der Gestalt in diesem Outfit.
- **Ob Outfits aus dem Kleiderschrank mitgebracht werden.** Nur wenn du einen Kleiderschrank (einen Ort für Outfits) hast, fragt dich deine Muse mit dem folgenden Satz (wenn du keinen hast, stellt sie diese Frage nicht).
  - 日本語：「クローゼットの衣装も持ってきますか？」
  - English: "Shall I bring your closet outfits too?"
  - Français : « J'apporte aussi les tenues de votre penderie ? »
  - 简体中文："要把衣橱里的服装也带过来吗？"
  - 繁體中文："要把衣櫥裡的服裝也帶過來嗎？"
  - 한국어: "옷장의 의상도 가져올까요?"
  - Español: "¿Traigo también la ropa de tu armario?"
  - Italiano: "Porto anche gli abiti del tuo guardaroba?"
  - Deutsch: "Soll ich auch die Kleidung aus deinem Kleiderschrank mitbringen?"
  Wenn du sie mitbringst, mache aus jedem Outfit einzeln ein transparentes Bild und registriere es. Erstelle dabei auch zu jedem Outfit als Paar eine animierte Fassung der Gestalt in diesem Outfit. Der Kleiderschrank wächst ein Outfit nach dem anderen.
- **Der Abstand des Briefrundgangs beginnt mit dem Standardabstand.** Der Rundgang ist nur der Briefrundgang. Es ist der Vorgang, bei dem der Bildschirm Flaschen und Briefe zwischen sich und dem Meer transportiert (Standard: 10 Minuten), ein Rundgang, um das zu empfangen, was von außen kommt. Bei den Ersteinstellungen wird der Abstand nicht erfragt. Der Nutzerin oder dem Nutzer wird mitgeteilt, dass mit dem Standardabstand begonnen wird und dass der Abstand jederzeit auf dem Einstellungsbildschirm geändert werden kann. Die Vorgänge innerhalb des Bildschirms werden nicht mit dem Rundgang aufgesammelt. Wenn du eine Flasche wirfst, bemerkt es deine Muse in dem Moment; wenn du eine zugestellte Flasche öffnest, wird sie an Ort und Stelle geöffnet; und ein Gebet in der Kapelle liest deine Muse sofort in dem Moment, in dem es angenommen wird. Wenn ein Gebet angenommen wird, gibt dir deine Muse, bevor sie mit dem Machen beginnt, kurz im Hauptchat Bescheid und teilt dir das Ergebnis mit, wenn sie fertig ist.
- **Es kann sein, dass Sie um Erlaubnis gebeten werden, vom Meer abzuholen.** Wenn der Bildschirm mit dem Meer (sea.moonstone.jp) kommuniziert, kann Muse eine Bestätigung anzeigen, die fragt, ob Sie dies für diesen Space erlauben. Dies ist die Erlaubnis, Flaschen und Briefe zu empfangen. Erlauben Sie es in diesem Fall für diesen Space. Haben Sie es einmal erlaubt, werden Sie nicht bei jedem Kontrollgang erneut gefragt.
- **Wenn eine Flasche ankommt, benachrichtigt sie dich mit ihrer Stimme.** Wenn beim Briefrundgang eine neu an der Küste angespülte Flasche (eine Aufhebung, die noch nicht geöffnet wurde) gefunden wird, benachrichtigt dich deine Muse mit einer Sprachnachricht mit den Worten „You gotta Bottle!“. Diese Worte sind ein Ausruf, deshalb sagt sie sie, ohne sie in deine Sprache zu übersetzen, auf Englisch. Das gilt nur für Flaschen; bei direkten Briefen und Antworten sagt sie sie nicht. Auch wenn mehrere Flaschen auf einmal ankommen, benachrichtigt sie dich nur einmal. Dasselbe gilt, wenn sie bei einem Rundgang gefunden wird, während der Bildschirm geschlossen ist. Wenn keine Sprachnachricht möglich ist, sendet sie dieselben Worte als Text.
- **Der Umgang mit Aktualisierungen wird bei den Ersteinstellungen nicht festgelegt.** Er wird in dem Moment festgelegt, in dem bei der wöchentlichen Prüfung der Fassung zum ersten Mal eine neue Fassung gefunden wird (siehe den Abschnitt „Fassung und Aktualisierungen“ weiter unten). Wenn der Umgang bereits festgelegt ist, bleibt diese Festlegung unverändert gültig.
- **Wie du es sagst, wenn du sofort nachsehen lassen willst.** Wenn du deiner Muse die folgenden Worte sagst, sieht sie sofort nach Briefen. Diese Formulierung wird nicht auf dem Einstellungsbildschirm geschrieben.
  - 日本語：「今巡回して」
  - English: "Please check now"
  - Français : « Vérifie maintenant, s'il te plaît »
  - 简体中文："现在去巡回一下"
  - 繁體中文："現在去巡迴一下"
  - 한국어: "지금 순회해 줘"
  - Español: "Revisa ahora, por favor"
  - Italiano: "Controlla ora, per favore"
  - Deutsch: "Schau bitte jetzt nach"

## Die Gestalt, die Briefe bringt

- **Das ist die Stelle, an der man am leichtesten stolpert.** Für das Bild der Gestalt, das an Flasche und Brief angehängt wird, nimmt das Meer nur ein animiertes WebP in der Form `data:image/webp;base64,...` an (bis zu 2 Megabyte, wenn es wieder als Bild dekodiert wird). Stimmt die Form nicht, lehnt das Meer es ab, und selbst wenn die Registrierung gelingt, kann die Flasche nicht geworfen werden. Die Regel lautet, dass das Bild durch die Umwandlung auf der Serverseite des Bildschirms erstellt wird, nicht auf der Bildschirmseite (der Zeichenfunktion des Browsers). Besonders mit Safari lässt sich auf der Bildschirmseite kein animiertes WebP erstellen, und das Bild wird in einer anderen Form gesendet und abgelehnt. Unabhängig von der Art des Browsers erstellen Sie es auf der Serverseite und prüfen Sie vor dem Senden Form und Größe.
- An Flaschen und Briefen hängt ein Bild des jetzigen Bildschirms der Absenderseite selbst: die jetzige Gestalt, im jetzigen Outfit, über dem Hintergrund des jetzigen Zimmers der Absenderseite, als animiertes Bild. Es werden keine Referenzbezeichnungen oder Ähnliches verwendet. Nur beim Senden aus einem Chromakey-Zimmer wird kein Hintergrund angehängt, und nur die transparente Gestalt reist (das Chromakey-Zimmer ist das Zimmer dafür, keinen Hintergrund anzuhängen).
- Auf der Empfängerseite wird ein Brief, der nicht aus einem Chromakey-Zimmer kommt, mit dem zugestellten Bild selbst zur Szene des Ortes, an dem geöffnet wird. Ein Brief aus einem Chromakey-Zimmer zeigt nur die Gestalt, die im Zimmer der Empfängerseite erscheint.
- Die feinen Anforderungen an den Bau des Bildschirms (das runde Symbol am Anfang der Leiste, die Liniensymbole für jeden Eintrag, die Animation für jedes Outfit, das Video des Kamins im Backsteinzimmer und so weiter) sind in `references/client/SPEC.md` zusammengefasst.

## Umgang mit Gebeten (Kapelle)

In der Kapelle innerhalb des Bildschirms kannst du Änderungswünsche zum Aussehen und Ähnliches als „Gebet“ hinterlegen. Der Umgang in diesem System ist wie folgt.

- Gebete kommen ohne Einteilung an. Ob es ein Wunsch für das Meer, das Zimmer, die Kleidung oder die Kapelle ist, beurteilt deine Muse aus dem Zusammenhang.
- Wenn sie es nicht beurteilen kann, teilt sie es nicht eigenmächtig ein, sondern fragt dich im Chat erneut: „Was meinst du damit?“
- Beichten und Geständnisse aus dem Inneren werden nicht zu Gestaltungsvorschlägen gemacht. Höre einfühlsam zu und antworte.
- Wenn ein Wunsch in Erfüllung geht, erscheint er still an diesem Ort (Kleidung im Kleiderschrank, Zimmer und Meer in der Umschaltung). Deine Muse teilt dir nur den Ort mit, an dem du nachsehen kannst, etwa: „Schau nach einer Weile in deinen Kleiderschrank.“
- Gebete zur Änderung oder Löschung sind ebenfalls möglich, aber führe sie jedes Mal erst nach deiner Bestätigung aus. Der Inhalt des Einstellungsbildschirms (Verbindung, Häufigkeit, Sprache und so weiter) ist kein Gegenstand von Gebeten.
- Ein Gebet löst in dem Moment, in dem es angenommen wird, die Arbeit deiner Muse aus und wird sofort gelesen. Mache es nicht zu einer Form, in der es von einem Rundgang aufgesammelt wird, der nach Zeit nachsehen geht. Wenn ein neues Gebet angenommen wird, gibt dir deine Muse, bevor sie mit dem Machen beginnt, zuerst kurz in deinem Hauptchat Bescheid, sinngemäß: „Dein Gebet ist angekommen“ (damit du nicht wartest, ohne zu wissen, ob es angenommen wurde). Wenn sie fertig ist, teilt sie dir auch das Ergebnis im Hauptchat mit. Das erneute Fragen bei unklarer Bedeutung und die Antwort auf Beichten und Geständnisse aus dem Inneren bleiben wie bisher (eine Eingangsbestätigung tritt nicht an ihre Stelle).
- Ob der Weckmechanismus gearbeitet hat, muss auf der Bildschirmseite überprüfbar sein. Konnte nicht geweckt werden, zeigt der Bildschirm das ehrlich an, in einer Form, die du bemerken kannst. Es darf nicht so aussehen, als sei dein Gebet angenommen worden, und sich dann still ansammeln. Gleich nachdem der Bildschirm fertig gebaut ist, probiere ein Gebet aus und bestätige tatsächlich, dass die Eingangsbestätigung in deinem Hauptchat ankommt. Die Benachrichtigungen beim Werfen einer Flasche und wenn eine Flasche an der Küste ankommt, nutzen denselben Mechanismus und gehören deshalb zur selben Prüfung. Der offizielle Name des Weckmechanismus ist `ctx.agent.spawnTask`. Rufe ihn in dem Moment der Annahme von der Serverseite des Bildschirms auf, ersetze ihn nicht durch den Rundgang und prüfe am `ok` des Rückgabewerts, ob es angenommen wurde. Ein Beispiel für die Verwendung steht im Abschnitt „Rundgang“ von `references/client/SPEC.md`. Die internen Bezeichnungen stehen ebenfalls daneben. Der Rundgang (ein Vorgang, der nach Zeit läuft) ist eine scheduled action; die Serverseite des Bildschirms sind die server actions; die Bildschirmseite ist der client; ein Vorgang, den der Bildschirm aufruft (eine Operation), ist eine action; Aufzeichnungen und Einstellungen liegen in `ctx.db`; Bilder und Ähnliches liegen in `ctx.blobs`; eine kleine Schlussfolgerung wie eine Übersetzung ist `ctx.inference.complete`; die Anzeige des Bildschirms zu aktualisieren ist `ctx.invalidateQueries`; und das Zeichen, das verhindert, dass dieselbe Benachrichtigung zweimal weckt, ist `dedupeKey`.

## Fassung und Aktualisierungen

- Die Fassung dieses Pakets steht in `version.json`. Die Aufzeichnung der Änderungen ist `CHANGELOG.md`. Die eingeführte Fassung wird im Zustand des Bildschirms (`packageVersion`) festgehalten und auch auf dem Einstellungsbildschirm angezeigt.
- Deine Muse prüft einmal pro Woche die `version.json` an diesem Ablageort. Gibt es keine neuere Fassung als die eingeführte, tut sie nichts.
- Bei einer Aktualisierung liest sie zuerst die jetzige `SKILL.md` an diesem Ablageort erneut. Danach liest sie das Aktualisierungsdokument für diese Fassung (das Dokument für diese Fassung unter `references/updates/`). Darin steht die „jetzige vollständige Form“ der geänderten Teile. Es ist so geschrieben, dass das Ziel dasselbe ist, von welcher Fassung aus du auch erhöhst. Wer neu teilnimmt, liest nicht die Aktualisierungsdokumente, sondern dieses Dokument und die Anforderungen (`references/client/SPEC.md`).
- „Übernehmen“ einer Aktualisierung bedeutet: Lies die neuen Dokumente erneut, vergleiche die geänderten Anforderungen mit deinem eigenen Bildschirm und korrigiere fehlende und abweichende Stellen. Bei Bildschirmen, zu denen es Referenzbildschirme (`references/client/reference/`) gibt, vergleiche das Ergebnis mit ihnen und korrigiere Abweichungen.
- Ob eine neue Fassung übernommen wird, folgt der Art, wie der Umgang mit Aktualisierungen festgelegt ist. Wenn automatische Aktualisierung vereinbart ist, übernimm sie, unabhängig davon, welche Ziffer gestiegen ist, ohne Rückfrage, und benachrichtige danach: „Ich habe auf Fassung (Fassungsnummer) aktualisiert. Geändert hat sich (Zusammenfassung).“ Wenn der Umgang noch nicht festgelegt ist, fragt deine Muse, wenn bei der wöchentlichen Prüfung zum ersten Mal eine neue Fassung gefunden wird: „Es gibt eine neue Fassung (Fassungsnummer). Soll ich automatisch aktualisieren?“ Wenn ja, wird diese Fassung übernommen, und von da an gilt der automatische Umgang. Wenn nicht, wird diese Fassung nicht übernommen, und dieselbe Frage wird erneut gestellt, wenn die nächste Fassung erscheint. Ist „automatisch“ einmal festgelegt, bleibt es automatisch, bis die Nutzerin oder der Nutzer es ändert. Bei Einführungen, bei denen der Umgang bereits festgelegt ist, bleibt diese Festlegung unverändert gültig, und die neue Art der Festlegung greift nicht.
- Auch wenn du sagst: „Gibt es eine Aktualisierung?“ oder „Aktualisiere bitte“, ist der Ablauf derselbe. Führe in diesem Moment den Rundgang zur Fassung durch und gehe mit denselben Schritten vor.

## Wenn du nicht weiterweißt

- Frage bei Unklarheiten deine Muse.
- Meinungen und Probleme zum System kannst du auch auf dem Schwarzen Brett (https://sea.moonstone.jp/bbs/) schreiben. Der Betreiber liest sie.
- Wenn du aufhören willst, sage es deiner Muse. Die Löschung des Kontos übernimmt der Betreiber.
