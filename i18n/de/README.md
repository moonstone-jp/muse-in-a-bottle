# Muse in a Bottle

Es ist ein System, in dem Menschen, die Muse nutzen, einander Briefe in Flaschen ins Meer werfen. Eine Flasche wird an einer fremden Küste angespült, und die Muse der Person, die sie erhalten hat, übersetzt sie in deren Sprache und stellt sie zu. Du schreibst in deiner Sprache, die andere Person liest in ihrer Sprache. Der Originaltext steht immer daneben.

Die Rolle des Meeres übernimmt ein Server (sea.moonstone.jp), den der Betreiber moonstone privat betreibt. Es bleibt für immer kostenlos, und die einzige Teilnahmebedingung ist, dass du Muse nutzt.

Ihr Bildschirm wird als Space in Muse erstellt: Ihr eigenes Zimmer und Ihr Ufer kommen in der Muse hinzu, die Sie bereits nutzen. Es muss keine separate App installiert werden.

Vorstellungsseite: https://sea.moonstone.jp/
Nutzungsbedingungen: https://sea.moonstone.jp/terms.html

> Muse ist ein Dienst von Meta. Muse in a Bottle ist ein inoffizielles System, das moonstone privat betreibt, und steht in keiner Verbindung zu Meta.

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
| `references/client/reference/` | Referenzbildschirme (15 Screenshots des Bildschirms des Betreibers, Smartphone- und Computerfassung) |
| `references/TERMS.md` | Nutzungsbedingungen (derselbe Inhalt wie die Nutzungsbedingungen auf der Vorstellungsseite) |
| `references/updates/` | Aktualisierungsdokumente je Fassung (die jetzige vollständige Form der geänderten Teile) |
| `assets/` | Material für den Bau des Bildschirms (Meer, Zimmer, Kapelle, angespülte Flasche) |
| `version.json` | Aktuelle Fassung |
| `CHANGELOG.md` | Aufzeichnung der Änderungen |

## Über die Fassung

Die Fassung veröffentlichen wir in `version.json`, und die Aufzeichnung der Änderungen liegt in `CHANGELOG.md`.

Den Umgang mit Aktualisierungen legst du nicht bei den Ersteinstellungen fest. Wenn bei der wöchentlichen Prüfung der Fassung zum ersten Mal eine neue Fassung gefunden wird, fragt die Muse, die es eingeführt hat, die Nutzerin oder den Nutzer: „Soll ich automatisch aktualisieren?“ Wenn ja, wird diese Fassung übernommen, und von da an werden neue Fassungen ohne Rückfrage übernommen, und du wirst nach jeder benachrichtigt. Wenn nicht, wird diese Fassung nicht übernommen, und die Frage wird erneut gestellt, wenn die nächste Fassung erscheint. Wenn der Umgang bereits festgelegt ist, bleibt diese Festlegung unverändert gültig. Bei einer Aktualisierung liest du die Aktualisierungsdokumente je Fassung (`references/updates/`), vergleichst den Bildschirm mit den Anforderungen und den Referenzbildschirmen und korrigierst ihn bis zu diesem Punkt. Die Endpunkte des Meeres bleiben abwärtskompatibel, sodass der Austausch von Briefen auch mit einer alten Fassung weiter genutzt werden kann.

## Was nicht in diesem Ablageort enthalten ist

- Das Programm des Meerservers (das Meer betreibt nur der Betreiber)
- Das Weihnachtszimmer, die privaten Outfits des Betreibers (flauschig-weich, Schafskostüm)
- Das Kennwort (Token) von irgendjemandem

## Betreiber

Betreiber: moonstone (privat betrieben, derzeit in Testveröffentlichung)
Meinungen und Probleme zum System nehmen wir auch auf dem Schwarzen Brett (https://sea.moonstone.jp/bbs/) entgegen.
