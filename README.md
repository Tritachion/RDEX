# Pokédex Kartensammlung

## Was enthalten ist
- 1.025 reguläre Nationaldex-Arten (#001–#1025), Generation I–IX
- keine Regionalformen, Mega-Formen oder Gigadynamax-Formen als eigene Einträge
- Offizielle Artwork-Bilder (PokéAPI Sprites)
- Drei Sammel-Varianten: "Normal", "Full Art", "Illustration Rare"
- Suche nach Name oder Nummer, Filter und Sortierung
- Gesamt- und Generationenfortschritt, Counter nach Art der gesammelten Karte
- lokale Speicherung auf Gerät
- JSON-Export und -Import
- Dark/Light/automatische Darstellung
- PWA-Installation und Offline-App-Shell; bereits geladene Bilder werden gecacht

## Daten & Offline-Verhalten
Die App lädt die Pokémon-Arten beim ersten Start aus den neun PokéAPI-Generationsendpunkten und ergänzt deutsche Namen über die offizielle PokéAPI-Sprach-CSV (eine zusätzliche Anfrage). Die fertige Artenliste und Statuswerte werden lokal gespeichert. Das erste Laden benötigt daher Internet. Die Service-Worker-App-Hülle und bereits angezeigte Bilder werden zwischengespeichert; noch nie geladene Bilder können offline nicht erscheinen.

## Hinweise
- Die Statusdaten werden nur lokal in Safari/Web-App auf diesem iPhone gespeichert. Sie synchronisieren sich nicht automatisch auf andere Geräte.
- Safari/Web-App-Daten können bei Speicherbereinigung oder manuellem Löschen der Website-Daten verloren gehen. Daher regelmäßig JSON exportieren.
- Pokémon und Artwork sind Eigentum der jeweiligen Rechteinhaber. Dieses Fanprojekt ist nicht mit Nintendo, Game Freak oder The Pokémon Company verbunden.
- PokéAPI: https://pokeapi.co/
- Artwork: https://github.com/PokeAPI/sprites
