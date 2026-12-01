---
lang: de
---

# Playlist-Verwaltung für Digital-Signage-Bildschirme

*Schreibprobe: Benutzerhandbuch-Artikel*

## Überblick

In der Playlist-Verwaltung stellen Sie Inhalte für Ihre Bildschirme zentral zusammen und legen fest, wann diese Inhalte angezeigt werden. Sie erstellen eine Playlist einmal und weisen sie einzelnen Bildschirmen oder Bildschirmgruppen zu. Sie müssen die Bildschirme nicht einzeln konfigurieren. Das spart vor allem dann Zeit, wenn sich Inhalte häufig ändern, z. B. bei saisonalen Angeboten oder Tagesaktionen.

## Playlist-Verwaltung öffnen

**Voraussetzung:** Ihrer Rolle ist die Berechtigung **Playlist-Verwaltung (Bearbeiten)** zugewiesen.

1. Melden Sie sich am Verwaltungsportal an.
2. Wählen Sie **Inhalte > Playlist-Verwaltung**.

**Ergebnis:** Die Playlist-Übersicht wird geöffnet.

Wenn der Menüpunkt **Playlist-Verwaltung** nicht angezeigt wird, fehlt Ihnen die Berechtigung. Wenden Sie sich an Ihre Administration. Diese kann die Berechtigung unter **Einstellungen > Rollenberechtigungen** aktivieren.

## Playlist erstellen

1. Wählen Sie in der Playlist-Übersicht **Neue Playlist**.
2. Geben Sie einen Namen ein.
3. Optional: Geben Sie eine Beschreibung ein.
4. Wählen Sie **Inhalt hinzufügen**.
5. Wählen Sie in der Mediathek die gewünschten Bilder, Videos oder Wegeleitungsinhalte aus.
6. Ziehen Sie die Elemente per Drag-and-drop in die gewünschte Reihenfolge.
7. Legen Sie für jedes Element die Anzeigedauer fest, oder übernehmen Sie die Standarddauer. Videos werden standardmäßig in voller Länge abgespielt.
8. Wählen Sie **Speichern**.

**Ergebnis:** Die Playlist wird gespeichert und in der Playlist-Übersicht angezeigt.

## Zeitplan festlegen

Wenn Sie keinen Zeitplan festlegen, wird die Playlist auf den zugewiesenen Bildschirmen dauerhaft angezeigt. Mit einem Zeitplan legen Sie fest, wann die Playlist angezeigt wird. Alle Uhrzeiten beziehen sich auf die Ortszeit des jeweiligen Bildschirms.

1. Wählen Sie in der Playlist-Übersicht den Namen der Playlist.
2. Wählen Sie **Zeitplan bearbeiten**.
3. Legen Sie das Startdatum fest.
4. Legen Sie das Enddatum fest, oder wählen Sie **Unbefristet**.
5. Optional: Beschränken Sie die Anzeige auf bestimmte Wochentage oder Uhrzeiten, z. B. auf die Zeit von 11:00 bis 14:00 Uhr für ein Mittagsangebot.
6. Wählen Sie **Zeitplan speichern**.

**Ergebnis:** Die Playlist wird nur im festgelegten Zeitraum angezeigt. Außerhalb dieses Zeitraums zeigt der Bildschirm eine andere aktive Playlist oder, falls keine aktiv ist, den Standardinhalt an.

### Priorität bei überschneidenden Zeitplänen

Wenn sich die Zeitpläne mehrerer Playlists überschneiden, zeigt der Bildschirm die Playlist mit der höchsten Priorität an. Haben mehrere Playlists dieselbe Priorität, wird die zuletzt gespeicherte Playlist angezeigt.

Die Priorität legen Sie unter **Playlist-Einstellungen > Priorität** fest. Dabei gilt: 1 ist die höchste Priorität.

## Bildschirmen eine Playlist zuweisen

1. Wählen Sie in der Playlist-Übersicht den Namen der Playlist.
2. Wählen Sie **Bildschirme zuweisen**.
3. Wählen Sie einzelne Bildschirme oder eine Bildschirmgruppe aus, z. B. alle Bildschirme einer Filiale.
4. Wählen Sie **Zuweisung übernehmen**.

**Ergebnis:** Die Bildschirme laden die Playlist bei der nächsten Synchronisierung. In der Spalte **Status** der Bildschirmübersicht wird für jeden Bildschirm einer der folgenden Status angezeigt:

- **Aktualisiert:** Der Bildschirm zeigt die aktuelle Playlist an.
- **Ausstehend:** Der Bildschirm hat die Playlist noch nicht empfangen.
- **Offline:** Der Bildschirm hat keine Verbindung zum Server.

Wenn Sie eine bereits zugewiesene Playlist ändern, laden die Bildschirme die neue Version ebenfalls bei der nächsten Synchronisierung. Sie müssen die Playlist nicht erneut zuweisen.

## Tipps

- Gruppieren Sie Bildschirme nach Standort oder Position, z. B. Eingangsbereich oder Kasse. Weisen Sie neue Playlists dann der Gruppe zu.
- Erstellen Sie für kurzfristige Aktionen eine eigene Playlist mit begrenztem Zeitraum und höherer Priorität. Während des Aktionszeitraums wird die Aktions-Playlist anstelle der regulären Playlist angezeigt. Danach wird automatisch wieder die reguläre Playlist angezeigt. Sie müssen die reguläre Playlist weder deaktivieren noch wieder aktivieren.
- Prüfen Sie nach jeder Zuweisung den Status der Bildschirme. Bildschirme mit instabiler Netzwerkverbindung bleiben häufig länger im Status **Ausstehend**. Weitere Informationen finden Sie unter *Bildschirmstatus und Fehlerbehebung*.

## Verwandte Themen

- Bildschirmgruppen erstellen und verwalten
- Inhalte in der Mediathek organisieren
- Bildschirmstatus und Fehlerbehebung

---

*Dies ist eine frei erfundene Schreibprobe. Sie enthält keine echten Produkt-, Firmen- oder vertraulichen Informationen.*
