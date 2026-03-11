## Übung — Hintergrundeigenschaften

**Ziel:** Übe die verschiedenen `background-*`-Eigenschaften.

**Anweisungen:**

Suche dir ein frei nutzbares Bild online (z. B. von [unsplash.com](https://unsplash.com) oder [picsum.photos](https://picsum.photos)) und verwende es als Hintergrundbild auf einem hohen `<section>`-Element (mindestens `height: 100vh`).

```
# URLs, die ich verwendet habe:
"https://picsum.photos/seed/coffee/1600/900"
"https://picsum.photos/seed/nature/1600/900"
```

Wende die folgenden Anforderungen einzeln an und beobachte jeweils den Effekt jeder Änderung, bevor du zur nächsten weitergehst:

1. Setze das Bild mit `background-image`.
2. Verhindere die Wiederholung mit `background-repeat: no-repeat`.
3. Lass es den gesamten Bereich ausfüllen mit `background-size: cover`.
4. Zentriere es mit `background-position: center`.
5. Setze jetzt `background-attachment: fixed` — scrolle die Seite und beobachte den Parallax-Effekt.
6. Füge eine halbtransparente dunkle Überlagerung hinzu mit `background-color: rgba(0, 0, 0, 0.4)` — aber warte, pro Element kann nur ein `background` gesetzt werden ... wie löst du das? (Hinweis: Recherchiere `multiple backgrounds` in CSS.)

7. Wiederhole dieselben Hintergrundeigenschaften auf einem weiteren Abschnitt, damit du zwischen zwei Abschnitten mit demselben Hintergrundbild scrollen und den Parallax-Effekt deutlicher sehen kannst.

- Nutze die folgende Seite als Referenz: [Background Parallax Effect](https://ndimoforaretas.github.io/background-image/index.html)

**Bonus:** Schreibe alle deine Hintergrundeigenschaften als eine einzige `background`-Kurzschreibzeile um.
