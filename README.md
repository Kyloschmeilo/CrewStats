# CrewStats – Among-Us-Mod für den Among Us Manager

Eine kleine Mod (BepInEx) für **Among Us auf Steam oder Epic Games**, die mit unserem Discord-Bot zusammenarbeitet:

- 📊 **Rundenstatistik** – nach jeder Runde bekommt der Bot automatisch Sieger, Kills, Meetings und
  Votes (XP, `/stats`, Wetten werden ausgewertet). Aufgezeichnet wird nur, wenn du **Host** bist.
- 🔇 **Discord-Auto-Mute** – während der Runde sind die Lebenden stumm + taub und die Toten reden,
  im Meeting reden die Lebenden. An/aus im Spiel unter **ESC → Allgemein → Auto-Mute**.
- ⚙️ **`/rundensettings`** – der Bot zeigt die Lobby-Einstellungen der letzten Runde.
- 🎮 **Lobby-Ankündigung** – als Host erscheint deine Lobby automatisch im Discord (Code, Map,
  Spielerzahl live), während der Runde ist das Wettbüro gesperrt. Abschalten: `Announce = false`
  im Abschnitt `[Lobby]` der Config.
- 🎧 **Proximity-Voice im Browser** (nur als Host, ab 1.10.0) – die Mod meldet der Stats-Website, wo alle stehen, wer tot
  ist, wer im Vent sitzt und ob ein Meeting läuft. Im Live-Tab der Website können dann alle aus der Lobby miteinander
  reden: nah = laut, weit weg = leise, im Meeting hören sich alle Lebenden, Geister hören alles. Die Positionen bekommt
  kein anderer Spieler. Braucht die Website-URL in `[AutoJoin] Url`; abschalten: `Enabled = false` unter `[Voice]`.
- 👥 **Bis zu 24 Spieler** (ab 1.13.0) – mit The Other Roles auf Modded NA gehen Lobbys mit mehr als 15 Spielern
  (beim Erstellen 16–24 wählen oder als Host `/size 24` in den Lobby-Chat). CrewStats zeichnet alle auf, die Website
  zeigt alle in der Lobby-Liste, Proximity-Voice geht bis 24. Ohne The Other Roles bleibt es beim Limit von 15
  (die offiziellen Server lassen nicht mehr zu).
- 🚫 **Kein Skip bei Notfall** (Hausregel, nur als Host) – bei Meetings über den Notfall-Knopf
  wird „Überspringen“ abgelehnt, man muss jemanden wählen. An/aus unter **ESC → Allgemein**.
- 🎭 **Rollenwünsche** (nur als Host) – im Discord kann sich jeder mit `/rollenwunsch` für 20 XP
  (2× pro Spieleabend) eine Rolle für die nächste Runde wünschen, Admins legen mit `/rolle-zuweisen`
  Rollen fest. Drückt der Host auf Start, holt die Mod die Wünsche der Spieler in der Lobby ab und
  berücksichtigt sie bei der Rollenvergabe. Anzahl Impostor und Spezialrollen bleiben wie eingestellt;
  was nicht klappt, gibt die XP zurück. Abschalten: `Enabled = false` im Abschnitt
  `[Rollenwuensche]` der Config.
- 🎲 **Rollen selbst gewürfelt** (nur als Host) – die Mod verteilt mit echtem Zufall, wer welche Rolle bekommt;
  jeder hat in jeder Runde dieselbe Chance. Welche Rollen es gibt, bestimmen die Lobby-Einstellungen.
  Abschalten: `SelbstWuerfeln = false` im Abschnitt `[Rollen]` der Config.
- 🎭 **The Other Roles** – spielt ihr mit der Rollen-Mod The Other Roles (GMIA), schickt die Mod auch die
  TOR-Rollen, die echten Gewinner (Jester, Jackal, Liebespaar …) und Guesser-/Jailor-/Sheriff-Abschüsse an den Bot.
  Beim Auto-Mute bleiben Erpresste (Blackmailer) und Eingesperrte (Jailor) im Meeting auch im Discord stumm.
- 🤡 **Jester-Modus** (nur als Host, normales Among Us ohne The Other Roles, Standard aus) – nur der Host braucht die
  Mod. Ein zufälliger Crewmate (nie der Judge), der mit Discord verknüpft ist, wird heimlich Jester und bekommt vom Bot eine DM.
  Wird er rausgewählt, endet das Spiel und nur er gewinnt (auch im Spiel der anderen ohne Mod). Auch der Host sieht
  nicht, wer Jester ist. Einschalten mit **F7** → „Jester-Modus“ oder `[Jester] Enabled = true`, `Chance` = wie oft
  es einen gibt (Prozent). Braucht den neuen Bot.
- 🚪 **Auto-Join** – im Hauptmenü tritt Among Us automatisch der neuesten Lobby bei, die der Bot im Discord
  ankündigt (jede Lobby nur einmal; **F5** = sofort beitreten, **F6** = automatisch an/aus, Status unter der
  Versionsnummer). Dafür die Auto-Join-URL aus `/autojoin` im Installer eintragen – sie ist nicht die geheime
  Webhook-URL und funktioniert für alle Spieler, nicht nur Hosts. Ab 1.8.0 ist das meist eine Adresse der
  Stats-Website (`…/api/mod/…`): die antwortet direkt, schneller als über einen Discord-Webhook.
  Ab 1.9.0 zeigt die Website alle offenen Lobbys live mit ihren Spielern; dort auf **Beitreten** klicken, und das
  eigene Among Us tritt im Hauptmenü genau dieser Lobby bei (auch mit ausgeschaltetem automatischem Auto-Join).
- 🗂️ **Ausführliche Rundendaten** – Zeitleiste (Kills mit Ort, Stimmen mit Zeitpunkt, Aufgaben, Sabotagen, Vents …),
  Laufwege, Kosmetik und Einstellungen jeder Runde, als Grundlage für eine Stats-Website. Format:
  [`docs/rundenformat.md`](docs/rundenformat.md). Alles wird erst nach dem Spielende verschickt.
- 🏅 Aus den Runden berechnet der Bot außerdem **Highlights**, **Erfolge** (`/erfolge`),
  **Rivalen** (`/stats`) und einen **Spieleabend-Recap** (`/recap`).

Die Mod schreibt **keine Nachrichten** ins Spiel und verschafft keinen heimlichen Vorteil – Rollenwünsche
kann jeder im Discord nutzen.

## Installieren

1. Unter [**Releases**](../../releases/latest) die Datei **`CrewStats-Installer.bat`** herunterladen.
2. Doppelklicken. Windows warnt evtl. vor einer unbekannten Datei → **Weitere Informationen → Trotzdem ausführen**.
3. Enter drücken – der Installer findet Among Us (Steam oder Epic Games), installiert BepInEx (64-Bit) und die Mod.
   Findet er es nicht, Ordner einfügen oder mit Enter im Auswahlfenster wählen. Liegt Among Us unter
   „Programme“ (bei Epic üblich), fragt Windows nach Administratorrechten.
4. Die **Webhook-URL** brauchst du nur, wenn du hostest – du bekommst sie vom Server-Admin.
   Sie ist geheim, bitte nicht weitergeben.
5. Optional die **Auto-Join-URL** (Discord: `/autojoin`) – dann trittst du der neuesten Lobby automatisch bei.
6. Im Discord einmal deinen Friendcode verknüpfen: `/verknuepfen`

Der erste Spielstart dauert 1–2 Minuten. Danach **aktualisiert sich die Mod selbst**: Gibt es eine
neue Version, wird sie beim Spielstart geladen und ist ab dem nächsten Start aktiv (Hinweis im Hauptmenü).

## Deinstallieren

Installer nochmal starten → **[2] Deinstallieren**. Danach startet Among Us wieder ganz normal.

## Hinweise

- Unterstützt: Among Us auf **Steam** und **Epic Games** (ab Version 2026.9.29, 64-Bit). Die Epic-Version ist
  noch nicht im echten Spiel getestet.
- Auto-Update abschalten: in `Among Us\BepInEx\config\de.amongusmanager.crewstats.cfg`
  `AutoUpdate = false` setzen.
- Probleme? `Among Us\BepInEx\LogOutput.log` an den Server-Admin schicken.

## Für Entwickler

Quellcode in `CrewStats/`, Installer in `installer/`, Rundenformat in `docs/`, Tests der Rundenregeln und Kennzahlen in `Tests/` (`dotnet test Tests`,
laufen ohne Among Us; GitHub baut die Mod bei jedem Push, Workflow „Build“). Neue Version veröffentlichen:
Version in `CrewStats/CrewStats.csproj` erhöhen, dann `.\release.ps1 "Was ist neu"`.
