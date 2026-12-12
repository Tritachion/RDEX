# Pokédex 1025 – iPhone PWA

## Was enthalten ist
- 1.025 reguläre Nationaldex-Arten (#001–#1025), Generation I–IX
- keine Regionalformen, Mega-Formen oder Gigadynamax-Formen als eigene Einträge
- Offizielle Artwork-Bilder (PokéAPI Sprites)
- Status-Zyklus: Ungeprüft → Habe ich → Brauche ich → Ungeprüft
- Suche nach Name oder Nummer, Filter und Sortierung
- Gesamt- und Generationenfortschritt
- lokale Speicherung auf diesem Gerät
- JSON-Export und -Import
- Dark/Light/automatische Darstellung
- PWA-Installation und Offline-App-Shell; bereits geladene Bilder werden gecacht

## Auf dem iPhone installieren
1. Den ZIP-Inhalt auf einen Webhost mit HTTPS hochladen (z. B. GitHub Pages).
2. Die veröffentlichte URL in **Safari** auf dem iPhone öffnen.
3. Teilen → „Zum Home-Bildschirm“ → „Als Web-App öffnen“ aktivieren → Hinzufügen.
4. Beim ersten Öffnen Internetverbindung erlauben, damit die Pokémon-Liste und deutschen Namen geladen werden.
5. Die Seite einmal vollständig laden lassen. Danach werden die App-Hülle und bereits geladene Artwork-Bilder offline verfügbar.

## Kostenlos über GitHub Pages veröffentlichen
1. Bei GitHub anmelden und ein neues öffentliches Repository erstellen, z. B. `pokedex-1025`.
2. Alle Dateien dieses Ordners direkt in den Repository-Hauptordner hochladen.
3. Repository → Settings → Pages → „Deploy from a branch“ → `main` und `/ (root)` auswählen → Save.
4. Nach Veröffentlichung die angezeigte `https://...github.io/.../` URL in iPhone-Safari öffnen.

## Daten & Offline-Verhalten
Die App lädt die Pokémon-Arten beim ersten Start aus den neun PokéAPI-Generationsendpunkten und ergänzt deutsche Namen über die offizielle PokéAPI-Sprach-CSV (eine zusätzliche Anfrage). Die fertige Artenliste und Statuswerte werden lokal gespeichert. Das erste Laden benötigt daher Internet. Die Service-Worker-App-Hülle und bereits angezeigte Bilder werden zwischengespeichert; noch nie geladene Bilder können offline nicht erscheinen.

## Hinweise
- Die Statusdaten werden nur lokal in Safari/Web-App auf diesem iPhone gespeichert. Sie synchronisieren sich nicht automatisch auf andere Geräte.
- Safari/Web-App-Daten können bei Speicherbereinigung oder manuellem Löschen der Website-Daten verloren gehen. Daher regelmäßig JSON exportieren.
- Pokémon und Artwork sind Eigentum der jeweiligen Rechteinhaber. Dieses Fanprojekt ist nicht mit Nintendo, Game Freak oder The Pokémon Company verbunden.
- PokéAPI: https://pokeapi.co/
- Artwork: https://github.com/PokeAPI/sprites
