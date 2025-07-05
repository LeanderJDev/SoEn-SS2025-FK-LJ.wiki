Zur Simulation der analogen Charakteristika des Plattenspielers braucht es Audio-Zugriff auf der Sampelebene

Allerdings liefert MP3 das nicht, WAV schon. Allerdings liefert MP3 Coverbilder, Songtitel, Künstlername und Albumtitel, was WAV nicht kann

Der Plan ist also während der Animation zum Auflegen und Starten einer Schallplatte das zugehörige AudioFile von MP3 in ein WAV zu konvertieren  

Leider hat sich bei vorangegangenen Tests herausgestellt, dass die Samplerate von 44100Hz ein wenig zu grob ist wenn man analogen Sound nachstellen will. Da die Qualität der Audioausgabe allerdings kein primäres Projektziel ist müssen wir schauen ob wir daran bis zur Beendigung des Projekts etwas ändern können.

Außerdem ist die Synchronisation zwischen der Plattenspieler Simulation und der eigentlichen Tonausgabe eine wenig schwierig, da keine von beiden voreinander weglaufen darf. Eventuell müssen diese einfach kombiniert werden um nichts koppeln zu müssen

Für MP3 Metadaten bietet sich die TagLib Bibliothek an ([[Bibliotheken]])