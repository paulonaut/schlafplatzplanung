# Schlafplatzplanung

Browser-Tool zur Verteilung von Schlafplätzen bei Wochenend-Events in einem Feriencamp (Hütten, Bauwagen, Zimmer, Zelte). Eine einzige HTML-Datei ohne Build-Schritt und ohne Server.

## Benutzung

`index.html` im Browser öffnen. Ohne eingebettete Daten startet das Tool mit Beispieldaten; unter **Daten → Zurücksetzen** lässt sich leer anfangen.

- **Lokal / Nextcloud:** Der Stand wird im `localStorage` des Browsers gespeichert. Zum Weitergeben unter **Daten → HTML-Datei mit Daten** eine Kopie mit eingebettetem Stand speichern.
- **Als Claude-Artefakt:** Mit den Capabilities `artifact` und `downloads` speichert die Seite sich selbst (Autosave nach ca. 2,5 s); alle Betrachter sehen denselben Stand.

## Funktionen

- **Mehrere Events** mit eigenem Zeitraum, Anmeldungen, Belegung und Raumverfügbarkeit; neues Event optional als Kopie eines bestehenden.
- **Grundeinstellungen (eventübergreifend):** Räume mit Betten je Typ, Raumtypen (Hütte, Wagen …), Betttypen mit Platzzahl (Einzelbett 1, Doppelbett 2, Etagenbett 2, Hochbett 1 …), Stammbelegschaft und Paten.
- **Paten** haben Vorrecht auf ihre Räume: Beim Anhaken der Anwesenheit werden sie dort eingesetzt, belegende Gruppen werden komplett umgesetzt.
- **Anmeldungen** einzeln oder als Gruppe, Kinder, Hund, Notiz, An-/Abreise je Gruppe oder Person; Import per Copy & Paste (Semikolon oder Tab).
- **Drag & Drop** von Personen und Gruppen; Ablegen auf einen belegten Platz tauscht. Plätze können nachtweise geteilt werden, Überschneidungen werden rot markiert. Touch-Alternative: antippen, dann Ziel antippen.
- **Click-to-match:** „Zuordnen“ je Anmeldung, „Alle zuordnen“ für den ganzen Pool (Paten ausgenommen). Hält Gruppen zusammen, beachtet Hundefreigabe, Nächte und Patenräume.
- **Versionen** je Event, automatisch vor „Alle zuordnen“ und vor Wiederherstellen.
- **Undo/Redo** (Strg+Z, Strg+Umschalt+Z / Strg+Y), übersteht das Neuladen im selben Tab.
- **Export:** JSON, CSV-Belegungsliste, Tabelle in die Zwischenablage, Druck/PDF (lokal).

## Datenmodell (v2)

```
{
  v: 2, updated,
  cfg: { roomTypes[], bedTypes[], rooms[], staff[] },
  events: [{ id, name, start, end, groups[], assign{personId: {roomId, bedId, slot}},
             staff{staffId: {on, arrive, depart, m{memberId: {own, arrive, depart}}}},
             off[roomId], versions[] }]
}
```

Der Stand steckt als JSON in `<script id="data" type="application/json">`. Daten im alten Format (v1, ein Event) werden beim Laden automatisch migriert.
