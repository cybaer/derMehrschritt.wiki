###Clock und Timing
* internes Timing ca. 0,25ms (wie MidiPal oder Cirklon)
* Clock source
   * intern
   * extern Midi Clock
   * extern Clock input (DIN Sync)
* bei externer Clock source kann ein Teiler/Vervielfacher gewählt werden (Teiler 1..16, Vielfache 1..8)
* Swing oder Humanizing soll möglich sein --> intern ein deutlich höherer Zähltakt

###Funktion der Tasten
* alle Einstellparameter werden durch drücken des zugehörigen Tasters und gleichzeitigem drehen am Encoder eingestellt
   * vielleicht besser: Einhandbedienung
   * Taste drücken --> blinken, dann kann der Wert mit dem Encoder verändert werden
   * dieselbe Taste wieder drücken beendet den Einstellmodus (Encoder scrollt jetzt wieder durch die Steps)
   * wird eine andere Taste gedrückt, kann deren Wert verändert werden
   * wird für eine längere Zeit nichts verstellt (z.B. 10s), beendet sich der Einstellmodus automatisch
* drehen am Encoder, ohne gedrückter Taste oder aktivem Einstellmode, scrollt durch die Steps (1..4 --> 5..8 usw.)
* 1. Reihe - Tonhöhe
   * Ausgabe als Midi-Note und über CV-Ausgang (Volt/Okt oder Hz/Volt) ==> [Kalibrierung](../issues/5)
* 2. Reihe - Gate Mode
   * Gate off - Pause
   * Single Gate - eine Note für den ersten Clock pulse, für alle weiteren Clocks Pause
   * Multiple Gate - eine Note für jeden Clock
   * Gate hold - eine lange Note über alle Clocks
* 3. Reihe - Stage Count
   * Anzahl der Wiederholungen für diesen Step (1..8, warum nicht auch mehr)
* 4. Reihe
   * zwei Modi: [Live](Live) und [Edit](Edit), Umschaltung mit Super-Taste (Taste 17)
   * Live Bedienung (direkte Tastfunktion, also ohne Encoder)
      * 1. Start/Stop
      * 2. Reset 
      * 3. [Step](Step) nach links (oder zurück, entgegen Step-Modus Richtung) 
      * 4. [Step](Step) nach rechts (oder vorwärts, s.o.)
   * Editier-Modus (auch für Live, der Sequencer läuft weiter!)
      * 1. Tempo (interne Clock)
      * 2. Notenlänge
      * 3. Step-Modus - Vorwärts, Rückwärts, Ping-Pong, Zufällig
      * 4. Anzahl Steps (4, 8, 11, ...)

###alle [Parameter](M185_Parameter)