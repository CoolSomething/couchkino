# Couchkino

Watch-Together-Website: Raum erstellen, Einladungslink schicken, YouTube- oder direkten Videolink (.mp4/.webm/.m3u8) einfügen – Play, Pause und Spulen laufen bei allen synchron. Mit Warteschlange und Chat.

- Eigene Videodatei: „Eigene Datei streamen“ spielt sie im eigenen Browser ab und schickt Bild und Ton per WebRTC live an alle im Raum (kein Upload). Der Tab muss offen bleiben.
- Eine einzige Datei (`index.html`), kein eigener Server nötig.
- Sync läuft über den öffentlichen MQTT-Broker `broker.emqx.io` (WebSocket), Raum = Topic. Der letzte Stand wird dort gespeichert, damit Nachzügler direkt an der richtigen Stelle einsteigen.
- Hosting: GitHub Pages (Settings → Pages → Branch `main`, Ordner `/`).

Hinweis: Raumcodes sind nicht geheim gesichert. Wer den Code kennt, kann mitschauen und mitsteuern.
