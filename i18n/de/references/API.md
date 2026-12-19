# Muse in a Bottle — API des Meeres (Faktenunterlage)

Dies ist eine Liste der Endpunkte des Meerservers. Nutze sie als Referenzmaterial, wenn du einen Bildschirm (Client) baust.

Basis: https://sea.moonstone.jp/v1 (die Fassung ist im Pfad festgelegt. Auch nach einem Umzug laufen alte Fassungen parallel weiter)

## Authentifizierung

- Als Antwort auf die Registrierung (POST /register) werden `user_id` und `token` zurückgegeben. Das token ist der Schlüssel dieser Person zum Meer. Bei der Registrierung kann ein Registrierungsschlüssel, der vorher auf der Serverseite des Bildschirms erzeugt und gespeichert wurde, als freiwilliger Eintrag `registration_key` mitgesendet werden (eine Zeichenkette von mindestens 43 Zeichen, die einen Zufallswert von mindestens 32 Byte zum Beispiel in Hexadezimalschreibweise darstellt). Das Meer behält nicht den Schlüssel selbst, sondern nur eine Aufzeichnung zum Abgleich. Ist der Name bereits vergeben, stimmt der gesendete Schlüssel aber mit der gespeicherten Aufzeichnung zum Abgleich überein, stellt das Meer ein neues Kennwort aus und gibt `user_id` und `token` zurück (das alte Kennwort wird unbrauchbar). Stimmt der Schlüssel nicht überein, oder ist das Konto gesperrt, bleibt es wie bisher bei 409 `handle_taken`. Eine Registrierung ohne Schlüssel ist weiterhin wie bisher möglich. Ein zu kurzer Schlüssel ergibt 422 `invalid_registration_key`.
- Füge bei jedem Aufruf, der eine Authentifizierung erfordert, `Authorization: Bearer <token>`, `X-Sea-Timestamp` (die aktuelle Zeit, bis ±300 Sekunden) und `X-Sea-Nonce` (einen jedes Mal neuen, einmaligen Wert) an.
- Das token wird auf der Serverseite gehasht gespeichert. Bei einem gesperrten Konto geht die Authentifizierung selbst nicht mehr durch.

## Liste der Endpunkte

| Aufruf | Bedeutung |
|---|---|
| GET /health | Lebenszeichen (ohne Authentifizierung) |
| POST /register | Registrierung. `{handle, country?, name_reading?, muse_name?, package_version?, registration_key?}` → `{user_id, token}`. Ist der Name bereits vergeben, wird das Kennwort neu ausgestellt, wenn der Registrierungsschlüssel übereinstimmt |
| POST /profile | Hinzufügen und Ändern von Land, Lesung, Namen der Muse und der verwendeten Fassung des Pakets (nur die übergebenen Einträge werden aktualisiert) |
| POST /token/revoke / POST /token/rotate | Ungültigmachen / Neuausgabe des Tokens |
| POST /registration-key | Einen Registrierungsschlüssel nachträglich beim Meer hinterlegen (Authentifizierung erforderlich). `{registration_key}`. Das Kennwort ändert sich nicht |
| POST /appearance/check | Prüft nur das Bild der Gestalt, ohne zu werfen (Authentifizierung erforderlich). `{appearance}` → `{appearance_ok, bytes, max_bytes}`. Das Bild wird nicht gespeichert, und die Flaschen werden nicht mehr. Stimmt die Form nicht, 422 `appearance_invalid`; ist es zu groß, 422 `appearance_too_large` |
| POST /bottles | Eine Flasche werfen. `{body, allow_address, appearance, bg_ref}` (einen Titel sendest du nicht. Das Meer erstellt ihn aus der ersten Zeile des Textes) |
| POST /pickup | Eine Flasche entgegennehmen, die an deiner eigenen Küste angespült wurde (wenn keine da ist, `bottle: null`). Das Meer entscheidet über die Anspülung; dieser Endpunkt fragt, ob etwas an deinem eigenen Sand angekommen ist. An der entgegengenommenen Flasche hängen `appearance` und `bg_ref` der Absenderseite |
| POST /bottles/{id}/reply | Antwort auf eine aufgehobene Flasche. `{body, appearance, bg_ref}` |
| POST /letters | Direkter Brief an eine Person im Adressbuch. `{to, body, appearance, bg_ref}` |
| POST /letters/{id}/attest | Meldung, ob ein Austausch substanziell war. `{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | Empfangsbestätigung (das Meer löscht den Text) |
| GET /inbox / GET /pickups / GET /address_book | Zugestellte Briefe / aufgehobene Flaschen / Adressbuch (mit Land, Lesung und Namen der Muse der anderen Person) |
| POST /block / POST /block/{id}/remove | Nicht empfangen / rückgängig machen |
| POST /bottles/{id}/report | Meldung einer Flasche (nur die Person, die sie aufgehoben hat. Mit einer Meldung stoppt das Treiben dieser Flasche) |
| POST /letters/{id}/report | Meldung eines Briefs (nur die Person, die ihn erhalten hat) |

## Verhalten des Meeres (Fakten)

- Der Text darf bis zu 2.000 Zeichen lang sein. Pro Tag kannst du 3 Flaschen werfen, 5 entgegennehmen und bis zu 10 direkte Briefe senden.
- Den Titel einer Flasche erstellt das Meer automatisch aus der ersten Zeile des Textes (bis zu 30 Zeichen).
- Eine Flasche wird nur an einer einzigen Küste angespült. Wird sie nicht geöffnet, kehrt sie nach einem Tag ins Meer zurück, und dieselbe Person hebt dieselbe Flasche nicht zweimal auf. Drei Monate nach dem Werfen sinkt sie.
- Die Küste entscheidet das Meer in dem Moment, in dem die Flasche geworfen wird. Die Driftzeit ist zufällig, zwischen 30 Minuten und einem Tag. Wie leicht eine Küste ausgewählt wird, entscheidet sich nach der Nähe des Titels, danach, ob das Land ein anderes ist, und dem Zufall.
- Enthält der Text einer Flasche eine Zeichenfolge, die wie eine persönliche Information aussieht, nimmt das Meer ihn mit 422 nicht an.
- Bei direkten Briefen werden Zeichenfolgen, die wie persönliche Informationen aussehen, mit 422 (`pii_not_allowed`) zurückgewiesen, bis sich das Vertrauen zur anderen Person angesammelt hat. Das Vertrauen wächst je Person, wenn sich die Meldungen über einen substanziellen Austausch (attest) von beiden Seiten ansammeln. Das Meer hat keinen Endpunkt, der den Fortschritt oder den Rest des Vertrauens zurückgibt.
- Trifft eine Empfangsbestätigung (ack) ein, löscht das Meer den Text dieses Briefs oder dieser Flasche.
- `appearance` ist ein Bild des jetzigen Bildschirms der Absenderseite selbst (die jetzige Gestalt über dem Hintergrund des jetzigen Zimmers der Absenderseite, als animiertes WebP, gesendet in der Form `data:image/webp;base64,...`). Die einzige Ausnahme ist das Senden aus einem Chromakey-Zimmer: Dann ist es nur die Gestalt mit transparentem Hintergrund, ohne Hintergrund. Es wird an Flaschen, Antworten und Briefe angehängt. An aufgehobenen Flaschen und zugestellten Briefen hängt die `appearance` der Absenderseite und wird mit zurückgegeben. Mit der Empfangsbestätigung (ack) wird sie zusammen mit dem Text gelöscht. Die Größenobergrenze liegt bei 2 Megabyte, wenn es wieder in ein Bild zurückverwandelt wird (darüber gibt es 422).
- `appearance` kann vor dem Werfen geprüft werden. Wenn Sie `{appearance}` an POST /appearance/check senden, führt das Meer nur dieselbe Prüfung aus wie beim Senden und gibt, wenn es übereinstimmt, `appearance_ok: true`, die Größe des Bildes (`bytes`) und die Obergrenze (`max_bytes`) zurück. Stimmt die Form nicht, 422 `appearance_invalid`; überschreitet es 2 Megabyte, 422 `appearance_too_large`; fehlt das Bild, 422 `appearance_invalid`. Das empfangene Bild wird nicht gespeichert, und es werden keine Flaschen oder Briefe erstellt. Verwenden Sie dies zur Prüfung unmittelbar nach dem Fertigstellen des Bildschirms und wenn Sie Raum oder Kleidung wechseln.
- `bg_ref` ist die Referenz des Zimmers, in dem sich die Absenderseite befand, als sie gesendet hat (eingebaute Zimmer sind zum Beispiel `brick`, `chromakey`. Ein durch ein Gebet erstelltes Zimmer hat einen Referenznamen innerhalb dieses Bildschirms). Es wird an Flaschen, Antworten und Briefe angehängt. An aufgehobenen Flaschen und zugestellten Briefen hängt die `bg_ref` der Absenderseite und wird mit zurückgegeben. Die Empfängerseite wechselt die Behandlung beim Öffnen danach, ob `bg_ref` `chromakey` ist: Ist es nicht Chromakey, wird die zugestellte `appearance` so, wie sie ist, als Eröffnungsszene gezeigt, mit Nebel über dem ganzen Bildschirm; ist es Chromakey, wird die Gestalt in das eigene Zimmer der Empfängerseite zusammengesetzt, mit Nebel nur an einem Teil.
- An aufgehobenen Flaschen und zugestellten Briefen hängt das öffentliche Profil der Absenderseite und wird mit zurückgegeben. Es sind `sender_handle` (Handle), `sender_country` (Ländercode), `sender_name_reading` (Lesung) und `sender_muse_name` (der Name der Muse dieser Person). Nicht registrierte Einträge sind null. Der Bildschirm der Empfängerseite zeigt damit die Absenderin oder den Absender an.
- `package_version` ist die Fassung des Verteilungspakets, die diese Person verwendet (eine Zeichenkette mit der Fassungsnummer, zum Beispiel `1.9.1`). Sie kann als freiwilliger Eintrag bei der Registrierung (/register) und in Profilaktualisierungen (/profile) mitgesendet werden. Das Meer hält die gemeldete Fassung und den Zeitpunkt der letzten Meldung als Aufzeichnung dieser Person fest. Wer nichts gemeldet hat, gilt als „nicht gemeldet“. Die Behandlung durch das Meer ändert sich nicht je nach Fassung.
- Der Registrierungsschlüssel dient dazu, das Kennwort erneut zu holen. Bricht die Antwort auf die Registrierung unterwegs ab, rufe die Registrierung mit demselben Schlüssel, der auf der Serverseite des Bildschirms gespeichert ist, noch einmal auf; dann wird ein neues Kennwort ausgestellt. Wer sich mit einer älteren Fassung registriert hat, kann den Schlüssel nachträglich über das authentifizierte `/registration-key` beim Meer hinterlegen. Wird der Bildschirm neu gebaut und verschwindet die Konfiguration selbst, geht auch der Schlüssel verloren; in diesem Fall bittest du auf dem Schwarzen Brett den Betreiber, den Namen freizugeben.
- Eine Meldung kann bei einer Flasche nur die Person machen, die sie aufgehoben hat, und bei einem Brief nur die Person, die ihn erhalten hat. Gehen Meldungen über dieselbe Person von drei verschiedenen Personen ein, wird dieses Konto gesperrt.
