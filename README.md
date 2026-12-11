# Notizbuch – Einrichtung

Die Web-App fotografiert deine Notizbuchseiten, lässt Claude sie transkribieren und übergibt den Text an einen Kurzbefehl. Der Kurzbefehl legt die Notiz in Apple Notizen im Ordner **Tagebuch** an. Die erste Zeile (das Datum) wird automatisch zum Titel.

Einmalig einzurichten, ca. 15 Minuten:

## 1. API-Key holen

1. Auf **console.anthropic.com** anmelden oder registrieren.
2. Unter *Billing* ein kleines Guthaben aufladen (5 € reichen für sehr viele Seiten).
3. Unter *API Keys* → *Create Key*, z. B. „Notizbuch“ nennen, Key kopieren (beginnt mit `sk-ant-`).
4. Tipp: Unter *Limits* ein monatliches Ausgabelimit setzen.

## 2. Auf GitHub Pages veröffentlichen

1. Auf **github.com** ein neues Repository anlegen, z. B. `notizbuch`. Es kann **öffentlich** sein: Der API-Key liegt nicht im Code, sondern nur auf deinem iPhone.
2. *Add file → Upload files*: alle Dateien aus diesem Ordner hochladen, inklusive Ordner `icons`. → *Commit changes*.
3. *Settings → Pages* → Source: *Deploy from a branch*, Branch: `main`, Ordner `/ (root)` → *Save*.
4. Nach ca. 1 Minute ist die App erreichbar unter `https://DEINNAME.github.io/notizbuch/`.

## 3. Ordner „Tagebuch“ in Notizen

Falls noch nicht vorhanden: In der Notizen-App einen Ordner **Tagebuch** anlegen (iCloud).

## 4. Kurzbefehl anlegen (iPhone, App „Kurzbefehle“)

1. **+** → neuer Kurzbefehl, oben als Name exakt **Tagebuch ablegen** eintragen.
2. Aktion hinzufügen: **Zwischenablage abrufen**
3. Aktion hinzufügen: **Rich Text aus Markdown erstellen** (Eingabe: *Zwischenablage*). Damit werden Aufzählungen und **Fett** in der Notiz richtig formatiert.
4. Aktion hinzufügen: **Notiz erstellen**, Inhalt: *Rich Text aus Markdown*, Ordner antippen → **Tagebuch** wählen.
5. Optional, damit du danach direkt in der Notiz landest: Aktion **Notiz anzeigen**.
6. Fertig. Beim ersten Durchlauf fragt iOS evtl., ob der Kurzbefehl auf Notizen zugreifen darf → *Immer erlauben*.

## 5. App installieren

1. Die GitHub-Pages-Adresse in **Safari** öffnen.
2. Teilen-Symbol → **Zum Home-Bildschirm**.
3. App öffnen → in den Einstellungen den API-Key einfügen → *Speichern*.

## So läuft's

1. 📷 eine oder mehrere Seiten fotografieren (◀ ▶ ändert die Reihenfolge).
2. *Transkribieren*.
3. Datum prüfen. Unklare Stellen werden nur angezeigt, wenn es welche gibt, mit Vorschlägen zum Antippen.
4. *In Notizen ablegen*. Der Kurzbefehl läuft, die Notiz ist da.

**Handschrift-Hinweise:** In den Einstellungen gibt es ein Feld mit Hinweisen zu deiner Schrift. Wenn ein Wort immer wieder falsch gelesen wird, trag es dort ein. Das gilt dann für jede künftige Seite.

**Falls etwas schiefgeht:** Die letzte Transkription bleibt gespeichert und lässt sich über „Erneut an Notizen senden“ nochmal übergeben.

**Modell:** Standard ist Claude Sonnet 5.5. Wenn die Erkennung mal hakt, kannst du in den Einstellungen auf Opus 5.5 umstellen (genauer, ca. 2–3× teurer).
