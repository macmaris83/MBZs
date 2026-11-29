# Moodle-Kurssicherungen für BFS dual

Die vier Kurssicherungen übernehmen die Kursstruktur aus dem dreiteiligen Upload „LF06-Moodle-Sicherung-1553“. Die kursbezogenen Lernmaterialien stammen aus den unten verlinkten GitHub-Ständen.

| Datei | Enthaltene Lernsituationen |
| --- | --- |
| LF01-BFSdual.mbz | 1.1 bis 1.3 |
| LF02-BFSdual.mbz | 2.1 bis 2.5, 2.6a Excel, 2.6b SAP, 2.7 |
| LF03-BFSdual.mbz | 3.1 bis 3.3 |
| LF06-Buero.mbz | 6.1 Büro mit Zukunft, 6.2 Termine und Besprechungen, 6.3 Postbearbeitung |

Die Kurse enthalten Kacheln, Banner, Intro-Grafiken, Lernpakete und Lernpfadübungen als SCORM 1.2, Ablageboxen, Feedback, Outros und die verfügbaren Lehrmaterialien. In der Organisation liegen Kurshandbuch, drei Terminbuchungen, zwei Bewertungsboxen und ausgeblendete Klassenarbeitsvorlagen. Die Freischaltungen verweisen auf die Aktivitäten der jeweiligen Lernsituation.

Alle vier MBZ-Dateien wurden in einer lokalen Moodle-5.1.9+-Testinstallation mit Tiles, Organizer und Publication wiederhergestellt. Die Prüfsummen der Dateien stehen in `SHA256SUMS`.

## Wiederherstellen

1. In Moodle 5.1 **Kurs wiederherstellen** öffnen und die gewünschte MBZ auswählen.
2. Als neuen Kurs wiederherstellen. Die Zielinstallation benötigt das Kursformat **Tiles** und die Plugins **Organizer** und **Publication**.
3. Buchungstermine und Bewertungen vor dem Unterricht festlegen. Intros und Outros sind wie in der Blaupause zunächst ausgeblendet und lassen sich bei Bedarf für die Lernenden freigeben. Lehrmaterialien bleiben im ausgeblendeten Bereich.
4. Manche Lernpakete verweisen im Inhalt auf Moodle-Aktivitäten. Kursabhängige Links können nach der Wiederherstellung im jeweiligen Lernpaket hinterlegt werden.

## Quellen und offene Unterrichtsmaterialien

- Die LF-1-Intros und -Outros stammen aus den GitHub-Quellen. Für LF 2, LF 3 und LF 6 Büro enthalten die Outros einen Kurzpitch und Rückblick zum jeweiligen Handlungsprodukt. Mehrere Original-Outros für LF 2 liegen in geschützten Lehrkraftarchiven.
- Wo ein eigenes Bannermotiv fehlte, nutzt der Kurs eine Illustration aus der entsprechenden Lernsituation.
- Die Karte 1.4 enthält laut Quellenübersicht bisher nur die Nummer. Der Kurs umfasst die drei ausgearbeiteten Lernsituationen.
- LS 6.1 „Büro mit Zukunft“ wird in älteren Originalmaterialien als LS 6.9 bezeichnet. Der Kurs folgt der aktuellen Nummerierung der Lernpfadübungen.
- Das SCORM-Paket für „Termine und Besprechungen“ enthält die verfügbaren Erklärtexte und Erklärbilder. Für die vollständige Fassung fehlen die separaten Aufgaben- und Materialdateien aus dem Moodle-Board. Die Postbearbeitung verwendet das veröffentlichte Originalmaterial als SCORM und bietet das Original-ZIP im Lehrmaterial an.
- Die separaten Moodle-Wissens-Checks sind offen. Einige Original-Exporte für LF 1 und LF 2 sind in den AES-geschützten Lehrkraftarchiven inventarisiert. Die in LF 3 und LF 6 Büro verfügbaren Wissensaufgaben und die Lernpfadübungen bleiben in den jeweiligen SCORM-Paketen. Für vollständig befüllte Klassenarbeiten werden die Aufgaben benötigt.

Für die Ergänzung genügen die betreffenden Moodle-XML-Exporte oder eine MBZ mit den Originaltests. Das Quellenverzeichnis nennt die Archive `Lehrkraft_und_Originalquellen_AES256.zip`, `Lehrkraftmaterial_Board_1402_AES256.zip` und `Lehrkraftmaterial_LS2_6_AES256.zip`. Für LF 6 Büro fehlt außerdem der exportierte Inhalt der Karte „Termine“ aus dem Moodle-Board „Arbeitspakete (2. Halbjahr)“.

[Intro-Grafiken und Dokumentation](https://github.com/macmaris83/MBZs/tree/ec4d3327f94d41870a54924012c0c84aef3a5067/Fachbereiche/BFSdual/Intros)

[Lernpakete und Materialquellen](https://github.com/macmaris83/Lernsituationen/tree/218351b873d019223769fd40ad8dd178e3f14cf8/Fachbereiche/BFSdual)

[Lernpfadübungen](https://github.com/macmaris83/Lernpfad-bungen/tree/9789b66bf067025a0dc15e1d4e427a9c2f8c24f7/Downloads)
