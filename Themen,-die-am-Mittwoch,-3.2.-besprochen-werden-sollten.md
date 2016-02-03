### Frag Markus
- CDash (Experten, gute Quelle, hilfreiches Beispiel, ...)
  - Auf dem Pi ein kleines Skript, was die Daten manuell jede Nacht erzeugt und hochlaedt, oder kriegt CDash irgendwie Zugriff auf den Pi?
- Samstag: jeder will auf Icarus testen
  - jeder ein Board/ alle auf dem Gateway?
  - alle mit Benutzer mpiu?
- Einfache/ schlaue Moeglichkeit auf dem Laptop/ PC zu programmieren und dann auf Icarus ausfuehren? (inkl Dateien rueberkopieren, zur Not skripten?)
- Gibt es einen "oeffentlichen" Zugang auf Icarus ueber das Internet? geplant?
- Genuegend Steckdosen/ Verteiler fuer Samstag?
- Error Checking inkl Runtime Checking? Auch Falscheingaben testen und auf Error warten?

### Ordnerstruktur/ cmake-Aufbau
- Wollen wir aus den Klassen fuer Vektoren/ Matrizen u.a. eine/ mehrere Bibliotheken machen?
- CMakeLists.txt in jedem Ordner? (src, tests, programs<evtl in jedem Unterordner>, documentation)
- Haupt-CMakeLists.txt? Direkt unter project oder unter src
- moegliche Ordnerstruktur
  - project
    - build
    - src
      - include
    - tests
      - (data_needed_for_tests - s.u. "Weitere Fragen")
    - programs
      - own_dir_for_every_prog
    - documentation
  - Blender
  - theorie
  - stuff
    - Code
    - Beispiele

### Programming Skills
- Wer kann wie viel programmieren?
- Bis Samstag wenigstens C++-Programmierkurs-Kenntnisse
- Wer kann CUDA/ liest sich bis Samstag noch ein?

### Plan fuer Samstag
- Sollten uns konkretes vornehmen, damit wir nicht rumsitzen und nichts zu tun haben
  - Wird schon mehr Theorie benoetigt, oder ist noch genug zu tun?
  - Kommentieren bis Samstag, am Samstag oder irgendwann?
- Wie viel Zeit wollen wir uns ungefaehr nehmen?
- Vor Ort Essen bestellen? Getraenke auch oder mitnehmen? Seife auf der Toilette? o.O
  - Wenn wir vor Ort einkaufen/ bestellen/ ..., dann sollte dafuer nicht viel Zeit drauf gehen - vorher kurz planen.

### Weitere Fragen
- Nur Assertions? Wofuer ist die Logger Klasse?
- Braucht jede Testfkt eine main?
- Error Checking in Form von "Result Checking": Daten in extra Textdatei oder hardcoden?