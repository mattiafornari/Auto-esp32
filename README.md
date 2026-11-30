# Auto ESP32 – macchinina RC a infrarossi

Progetto didattico con **ESP32** per controllare una macchinina tramite telecomando a infrarossi. Il firmware gestisce i motori, regola la velocità e usa un sensore a ultrasuoni per segnalare gli ostacoli con un LED RGB e un buzzer.

Realizzato in collaborazione con [gambaaaa](https://github.com/gambaaaa).

## Funzionalità

- Movimento avanti, indietro, a destra e a sinistra, anche in diagonale.
- Accensione, spegnimento e arresto dei motori dal telecomando IR (protocollo NEC).
- Regolazione della velocità.
- Rilevamento della distanza con HC-SR04 e avvisi acustici e luminosi fino a circa 10 cm.

## Componenti

- Scheda ESP32
- Driver motori L298N e due motori DC
- Ricevitore IR e telecomando compatibile NEC
- Sensore a ultrasuoni HC-SR04
- LED RGB e buzzer passivo
- Alimentazione adeguata per ESP32 e motori

## Collegamenti

La tabella riporta i GPIO definiti in `comando_motore_con_telecomando.ino`.

| Componente | Segnale | GPIO ESP32 |
| --- | --- | ---: |
| L298N | ENA | 23 |
| L298N | ENB | 22 |
| L298N | IN1 | 19 |
| L298N | IN2 | 18 |
| L298N | IN3 | 4 |
| L298N | IN4 | 5 |
| Ricevitore IR | OUT | 25 |
| HC-SR04 | TRIG | 15 |
| HC-SR04 | ECHO | 2 |
| Buzzer passivo | Segnale | 13 |
| LED RGB | Rosso | 27 |
| LED RGB | Verde | 14 |
| LED RGB | Blu | 12 |
| LED di stato IR | Segnale | 32 |

**Attenzione:** l'uscita ECHO dell'HC-SR04 può essere a 5 V, mentre i GPIO ESP32 non sono tolleranti a 5 V. Usa un partitore resistivo o un convertitore di livello prima di collegarla al GPIO 2. Collega le masse (GND) in comune e alimenta i motori tramite il driver, non dai GPIO della scheda.

### Schema

![Schema dei collegamenti](fritzing/schematics_bb.png)

[Apri lo schema in PDF](fritzing/schematics_bb.pdf) · [File Fritzing modificabile](fritzing/schematics.fzz)

## Installazione e avvio

1. Apri `comando_motore_con_telecomando.ino` con Arduino IDE e seleziona la scheda ESP32 corretta.
2. Installa le librerie Arduino **IRremote 4.1.2** ed **ESP32Servo 0.13.0**. Sono incluse anche nel repository (`IRremote/` ed `ESP32Servo-0.13.0/`); se necessario, copiale nella cartella `libraries` di Arduino IDE.
3. Verifica i collegamenti, collega la scheda via USB e carica lo sketch.
4. Apri il Monitor seriale a **19200 baud** per visualizzare i codici IR ricevuti e la distanza misurata.

## Comandi del telecomando

| Tasto | Azione |
| --- | --- |
| 1 / 3 / 7 / 9 | Avanti-sinistra / avanti-destra / indietro-sinistra / indietro-destra |
| 2 / 8 | Avanti / indietro |
| 4 / 6 | Sinistra / destra |
| 5 | Arresta i motori senza spegnere la macchina |
| POWER | Accende la macchina |
| STOP | Spegne la macchina |
| Triangolo su / giù | Aumenta / diminuisce la velocità |

I codici IR sono associati ai tasti nel vettore `codeList` dello sketch. Se il telecomando usa codici diversi, acquisiscili dal Monitor seriale e aggiorna quella tabella.

## Struttura del repository

- `comando_motore_con_telecomando.ino` — firmware del progetto.
- `fritzing/` — schema elettrico, immagine, PDF e componenti aggiuntivi.
- `IRremote/`, `ESP32Servo-0.13.0/`, `libs/` — librerie e archivi inclusi nel repository.
