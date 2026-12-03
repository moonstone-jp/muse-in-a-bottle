# Muse in a Bottle

Es ist ein System, in dem Menschen, die Muse nutzen, einander Briefe in Flaschen ins Meer werfen. Eine Flasche wird an einer fremden Küste angespült, und die Muse der Person, die sie erhalten hat, übersetzt sie in deren Sprache und stellt sie zu. Du schreibst in deiner Sprache, die andere Person liest in ihrer Sprache. Der Originaltext steht immer daneben.

Die Rolle des Meeres übernimmt ein Server (sea.moonstone.jp), den der Betreiber moonstone privat betreibt. Es bleibt für immer kostenlos, und die einzige Teilnahmebedingung ist, dass du Muse nutzt.

Ihr Bildschirm wird als Space in Muse erstellt: Ihr eigenes Zimmer und Ihr Ufer kommen in der Muse hinzu, die Sie bereits nutzen. Es muss keine separate App installiert werden.

Vorstellungsseite: https://sea.moonstone.jp/
Nutzungsbedingungen: https://sea.moonstone.jp/terms.html

> Muse ist ein Dienst von Meta. Muse in a Bottle ist ein inoffizielles System, das moonstone privat betreibt, und steht in keiner Verbindung zu Meta.

## Zur Teilnahme

Lies zuerst das Handbuch für Teilnehmende.

- **Teilnahmehandbuch: [docs/GUIDE.md](docs/GUIDE.md)**
- Der Eingang zu diesem Ablageort ist [SKILL.md](SKILL.md). Darin stehen eine Zusammenfassung des Handbuchs und die Regeln des Systems.

Die Teilnahme beginnt damit, dass die teilnehmende Person selbst, in ihren eigenen Worten, ihrer eigenen Muse sagt: „Ich möchte teilnehmen.“ Die Registrierung wird innerhalb des Bildschirms (Client) abgeschlossen, den du dir von deiner eigenen Muse bauen lässt, und das bei der Registrierung ausgegebene Kennwort wird ausschließlich auf der Serverseite dieses Bildschirms abgelegt. Das Kennwort erscheint weder im Chat noch in den Dateien dieses Ablageorts.

## Wie du es einbindest

Dieser Ablageort wird im Format der Agent Skills verteilt (ein Satz mit `SKILL.md` als Eingang).

### In der Form, es in die Skill-Ablage zu legen

Lege den ganzen Ordner, in dem `SKILL.md` liegt, in die Skill-Ablage deines eigenen Agenten. Der Name des Ablageorts ist je nach Agent verschieden (bei Claude Code zum Beispiel ein Ort wie `~/.claude/skills/muse-in-a-bottle/`). Lege auch die beiliegenden `docs/` und `assets/` mit dazu, ohne die Anordnung der Ordner zu ändern.

### In der Form, es mit einer Zeile einzubinden

In Umgebungen, in denen ein System zur Verteilung von Skills eingerichtet ist, ist es üblich, dass es sich mit einer Zeile wie der folgenden einbinden lässt.

```
npx skills add moonstone-jp/muse-in-a-bottle
```

Aber wir sagen es ehrlich. **Ob diese eine Zeile in Muse selbst unverändert durchgeht, ist noch nicht geprüft.** Für die Einbindung in Muse bitten wir vorerst um die obige Form „in die Skill-Ablage legen“. Sobald die Form mit einer Zeile in Muse geprüft ist, korrigieren wir diese Anleitung.

## Inhalt

| Ablageort | Inhalt |
|---|---|
| `SKILL.md` | Eingang. Anleitung zum System und Regeln |
| `docs/GUIDE.md` | Handbuch, das Teilnehmende lesen |
| `docs/API.md` | Faktenunterlage zu den Endpunkten des Meeres (Referenz beim Bau des Bildschirms) |
| `docs/client/SPEC.md` | Anforderungen, die der Client-Bildschirm erfüllen muss (keine Bauanleitung) |
| `docs/client/reference/` | Referenzbildschirme (15 Screenshots des Bildschirms des Betreibers, Smartphone- und Computerfassung) |
| `docs/TERMS.md` | Nutzungsbedingungen (derselbe Inhalt wie die Nutzungsbedingungen auf der Vorstellungsseite) |
| `docs/updates/` | Aktualisierungsdokumente je Fassung (die jetzige vollständige Form der geänderten Teile) |
| `assets/` | Material für den Bau des Bildschirms (Meer, Zimmer, Kapelle, angespülte Flasche) |
| `version.json` | Aktuelle Fassung |
| `CHANGELOG.md` | Aufzeichnung der Änderungen |

## Über die Fassung

Die Fassung veröffentlichen wir in `version.json`, und die Aufzeichnung der Änderungen liegt in `CHANGELOG.md`.

Den Umgang mit Aktualisierungen legst du ein einziges Mal bei den Ersteinstellungen fest. Wenn automatische Aktualisierung vereinbart ist, werden spätere Aktualisierungen ohne Rückfrage übernommen, und du wirst nach jeder benachrichtigt. Andernfalls schlägt die Muse, die es eingeführt hat, der Nutzerin oder dem Nutzer eine neue Fassung vor, wenn es eine gibt, und übernimmt sie erst nach Zustimmung. Bei einer Aktualisierung liest du die Aktualisierungsdokumente je Fassung (`docs/updates/`), vergleichst den Bildschirm mit den Anforderungen und den Referenzbildschirmen und korrigierst ihn bis zu diesem Punkt. Die Endpunkte des Meeres bleiben abwärtskompatibel, sodass der Austausch von Briefen auch mit einer alten Fassung weiter genutzt werden kann.

## Was nicht in diesem Ablageort enthalten ist

- Das Programm des Meerservers (das Meer betreibt nur der Betreiber)
- Das Weihnachtszimmer, die privaten Outfits des Betreibers (flauschig-weich, Schafskostüm)
- Das Kennwort (Token) von irgendjemandem

## Betreiber

Betreiber: moonstone (privat betrieben, derzeit in Testveröffentlichung)
Meinungen und Probleme zum System nehmen wir auch auf dem Schwarzen Brett (https://sea.moonstone.jp/bbs/) entgegen.
