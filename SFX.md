Die verwendeten Soundeffekte kommen fast vollständig von einem Chemnitzer Plattenspieler, von dem wir einige Aufnahmen bekommen konnten.

Die Rohaufnahmen sind im Development/ Ordner zu finden. Diese wurden dann mit Audacity in der Lautstärke normalisiert, das Rauschen wurde reduziert und dann wurden einzelne Soundeffekte herausgeschnitten.

Ablauf des Plattenspieler Startens (mit SFX Namen):
1. Hochheben des Tonarms
2. Wenn Tonarm weit genug gedreht startet der Motor (motorStart)
3. Beim Aufsetzen hört man ein Störgeräusch (recordInit)
4. Während des Abspielens hört man dauerhaft ein Rauschen (recordNoise)
5. Zum Stoppen wird eine Taste gedrückt (siehe 6.)
6. Ein Mechanismus wird in Gang gesetzt um den Tonarm zurückzusetzen (stopAndReturnStart)
7. Der Tonarm hebt sich von der Schallplatte (recordStop)
8. Ein Antrieb dreht den Tonarm auf seine Halterung (returnArmMove)
9. Der Tonarm kommt in der Halterung an (returnArmDone)
10. Nach kurzer Zeit stoppt der Mechanismus, der Motor auch (returnArmMove / returnArmStop)

Referenz für den Ablauf (nicht aus Chemnitz, aber gleiches Modell): [Youtube Video](https://www.youtube.com/watch?v=wokAsNVS9Ic)

Weitere SFX:
| SFX Name  | Beschreibung |
| --------  | ------------- |
| flip      | Das Umklappen einer Schallplatte im Stapel  |
| doubleFlip      | zweimal schnell aufeinanderfolgend Umblättern  |
| fastFlip      | schnelles Umblättern  |
| static    | elektrisches Knistern  |
| getRecord | Herausziehen einer Schallplatte aus dem Cover |
| viewCover | Papiergeräusch beim Ansehen eines Albumcovers |

Bisher gibt es den `static` Soundeffekt nicht

Hilfreiche Befehle:
`for f in *.wav; do ffmpeg -i "$f" -af loudnorm=I=-23:TP=-2:LRA=11 -ar 44100 -y "tmp_$f" && mv "tmp_$f" "$f"; done`