# lukaswyss.github.io

Die Website hinter Militio. Zwei Aufgaben:

1. **Universal Links.** `.well-known/apple-app-site-association` sagt iOS, dass
   Adressen unter `/g/*` zur App gehören. Ist Militio installiert, öffnet ein
   Einladungslink direkt die Gruppe statt den Browser.
2. **Datenschutzerklärung** unter einer öffentlich erreichbaren Adresse — das
   verlangt Apple beim Veröffentlichen.

`404.html` fängt die Einladungslinks ab, wenn die App *nicht* installiert ist,
und zeigt den Gruppencode zum Abtippen. GitHub Pages ist statisch und kennt
`/g/ABC-123` nicht als Datei; die 404-Seite liest den Code aus der Adresse.

`.nojekyll` ist zwingend: sonst lässt GitHub Pages alles mit führendem Punkt
weg, also auch `.well-known`.

Nach jeder Änderung an `apple-app-site-association` prüfen, ob Apples CDN sie
übernommen hat:

    curl https://app-site-association.cdn-apple.com/a/v1/lukaswyss.github.io
