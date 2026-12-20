# Roadmap personale — Automation & Robotics
*Progetti, curiosità e sperimentazione durante la magistrale al PoliBa*

**Versione:** dicembre 2026  
**Computer:** MacBook Pro 13” (2020), Apple M1, 8 GB di memoria unificata, macOS 27.2.1 (come indicato nella schermata fornita).

## 1. Come usare questa guida

L'obiettivo è imparare a costruire sistemi robotici realizzando piccoli progetti, esplorando di volta in volta gli argomenti che ti incuriosiscono. Il percorso integra la roadmap generale di robotica a 360° e il piano di sviluppo del robot mobile, mantenendo la magistrale come priorità.

- **Ritmo abituale:** una o due sessioni da 45–90 minuti quando hai tempo.
- **Durante gli esami:** puoi sospendere completamente il progetto.
- **Metodo:** scegli una piccola attività, prova a realizzarla e osserva il risultato. Approfondisci la teoria quando ti serve.
- **Risultato:** un robot funzionante, anche semplice, che puoi migliorare e mostrare.
- **Scadenze:** nessuna. Le stime sono in sessioni orientative e non rappresentano un impegno da rispettare.

### Il sistema più semplice per seguire il percorso

Importa questo file in Obsidian (oppure aprilo con un editor Markdown). Mantieni questo documento come mappa e registro leggero delle attività. Spunta le caselle quando ti senti soddisfatto del risultato. Conserva codice e simulazioni in una cartella separata; GitHub è consigliato per i progetti conclusi, senza obbligo di pubblicare tutto.

**La prossima attività da svolgere è sempre la prima casella non spuntata della tappa che hai scelto.** Puoi decidere di saltare o rinviare gli approfondimenti facoltativi.

| Tempo disponibile | Cosa fare |
| --- | --- |
| 15–20 min | Riapri il progetto, cambia un parametro, annota cosa osservi. |
| 45–60 min | Completa un piccolo esperimento o una casella. |
| 90 min o più | Integra una nuova funzionalità e registrane una demo. |
| Nessun tempo | Metti in pausa. Non accumulare arretrati. |

## 2. Mappa generale del percorso

| Direzione | Progetto | Competenze |
| --- | --- | --- |
| Robotica mobile | Rover simulato (progetto di partenza) | Sensori, controllo, Python, ROS 2 |
| Manipolazione | Braccio planare e pick-and-place | Cinematica, Jacobiano, traiettorie |
| Percezione | Robot con camera | OpenCV, visione, stima |
| Robotica fisica | Rover o sistema di controllo da banco | Embedded, sensori e attuatori |
| Automazione | Cella industriale virtuale | PLC, logiche di controllo, HMI |
| Robotica intelligente | Controllore o navigazione con apprendimento | ML, RL, valutazione sperimentale |
| Ricerca | Riproduzione di un esperimento scientifico | Lettura paper, misure, confronto |

La prima direzione è già scelta: **robotica mobile**. Le altre sono possibilità future, non esami da superare in ordine. Dopo il primo rover, scegli liberamente quale esplorare.

## 3. Progetto di partenza — Rover autonomo

Costruirai un robot con due ruote motrici che si muove in un ambiente virtuale e reagisce agli ostacoli.

**Versione minima riuscita:** un rover capace di muoversi, fermarsi e aggirare almeno un ostacolo in un ambiente semplice.

**Estensioni:** raggiungere coordinate, utilizzare odometria, comunicare con ROS 2, costruire una mappa, navigare verso una destinazione e utilizzare una camera. Sono traguardi successivi facoltativi.

Si tratta di un robot simulato. Potrà evolvere in un gemello digitale se in futuro lo collegherai a un corrispondente robot reale e ai suoi dati.

### Tappa 0 — Preparare il Mac

*Indicativamente una sessione breve.*

- [ ] Apri il Terminale e controlla l'ambiente esistente.
- [ ] Installa Webots dalla [pagina ufficiale delle release](https://github.com/cyberbotics/webots/releases) scegliendo una versione stabile per macOS compatibile con Apple Silicon. In alternativa, se Homebrew è già disponibile, segui la procedura ufficiale di installazione con Homebrew.
- [ ] Avvia Webots e apri un esempio con un robot e-puck.
- [ ] Verifica che la simulazione scorra, che si possa mettere in pausa e che si possa riavviare.

Comandi di verifica (non installano nulla):

```bash
uname -m
sw_vers
python3 --version
git --version
brew --version
```

Per l'architettura nativa del tuo M1 ci aspettiamo `arm64`. Se Homebrew non è presente puoi comunque usare il file DMG ufficiale. Verificheremo la versione di Python effettivamente utilizzata da Webots prima di installare librerie aggiuntive.

**Risorsa:** [Installazione Webots per macOS](https://cyberbotics.com/doc/guide/installation-procedure?version=released).

**Attenzione al Mac:** Webots supporta Apple Silicon, ma la compatibilità con la tua precisa versione di macOS va provata. Se la simulazione non si avvia, controlla le istruzioni ufficiali per ARM e Rosetta. Evita di installare contemporaneamente macchine virtuali, Gazebo e ROS 2 per tentativi. Con 8 GB, mantieni inizialmente una scena piccola e pochi programmi aperti.

**Punto di arrivo:** Webots mostra un robot in movimento. Nessun altro software obbligatorio per ora.

### Tappa 1 — Far muovere il rover

*Indicativamente 2–3 sessioni.*

**Prima attività pratica**

- [ ] Segui [Webots Tutorial 1](https://cyberbotics.com/doc/guide/tutorial-1-your-first-simulation-in-webots?version=released) e crea una simulazione personale con il modello e-puck.
- [ ] Salva il progetto in una cartella a tua scelta, ad esempio `~/Robotics-Lab/01-Rover`.
- [ ] Crea il controller Python attraverso Webots e associalo al robot. Utilizza l'esempio in Python del tutorial.
- [ ] Avvia il robot con le due ruote alla stessa velocità.
- [ ] Modifica le velocità e verifica tre comportamenti: avanzamento, rotazione sul posto, curva.

Per il controllo continuo della velocità, imposta la posizione delle ruote a infinito tramite `setPosition(float('inf'))` e poi usa `setVelocity()`, rispettando i limiti dei motori. Parti con velocità basse e modifica una sola variabile alla volta.

**Sfida facoltativa:** prova a far percorrere un quadrato al rover, anche se il risultato iniziale non è preciso.

**Teoria da consultare solo se utile:**

- [Modern Robotics – introduzione ai robot mobili](https://modernrobotics.northwestern.edu/nu-gm-book-resource/13-1-wheeled-mobile-robots/).
- Configurazione e gradi di libertà, capitolo 2 del corso.

**Punto di arrivo:** riesci a modificare il movimento del robot tramite il tuo codice e a prevederne qualitativamente la direzione.

### Tappa 2 — Far percepire gli ostacoli al robot

*Indicativamente 2–3 sessioni.*

- [ ] Aggiungi un ostacolo all'ambiente tramite il [Tutorial 2 di Webots](https://cyberbotics.com/doc/guide/tutorial-2-modification-of-the-environment?version=released).
- [ ] Segui il [Tutorial 4 sui controller](https://cyberbotics.com/doc/guide/tutorial-4-more-about-controllers?version=released) utilizzando il codice Python.
- [ ] Attiva i sensori di prossimità presenti nell'e-puck e visualizza le letture.
- [ ] Osserva le letture con e senza un ostacolo e scegli una soglia coerente.
- [ ] Scrivi una logica semplice: avanza, rileva ostacolo, fermati o gira, riprendi.
- [ ] Cambia posizione agli ostacoli e verifica se il comportamento funziona ancora.

Non serve aggiungere LiDAR e camera subito. I sensori già presenti sono sufficienti per sperimentare il ciclo percezione-decisione-azione.

**Sfida facoltativa:** confronta due strategie: svolta sempre nello stesso verso oppure scegli il lato con più spazio.

**Teoria utile:** feedback, sensori, soglia e controllo a eventi. Collegamento con Sensors and Transductors.

**Punto di arrivo:** il rover evita un ostacolo in più posizioni di partenza. Registra un piccolo video se ti va.

### Tappa 3 — Movimento più preciso

*Indicativamente 2–4 sessioni; puoi rinviarla se preferisci ROS 2.*

- [ ] Ricava dal modello il raggio delle ruote r e la distanza L tra le ruote.
- [ ] Implementa una funzione Python che converte velocità lineare v e velocità angolare w nei comandi delle ruote.
- [ ] Prova un percorso rettilineo e una rotazione di 90 gradi.
- [ ] Leggi gli encoder delle ruote e sperimenta una stima della posa tramite odometria.
- [ ] Confronta la posa stimata con quella effettiva nella simulazione, se disponibile tramite il Supervisor.
- [ ] Introduci un semplice regolatore proporzionale per correggere l'orientamento; prova un PID solo se ti è utile.
- [ ] Prova a raggiungere un punto assegnato in un ambiente senza ostacoli.

Per un modello differenziale ideale, con velocità angolari delle ruote wr e wl:

```
v = r/2 * (wr + wl)
w = r/L * (wr - wl)

wr = (v + L*w/2)/r
wl = (v - L*w/2)/r
```

Le ruote sono espresse in rad/s, v in m/s e w in rad/s. Il modello assume rotolamento senza slittamento.

**Teoria utile:** [Modern Robotics, capitolo 13](https://modernrobotics.northwestern.edu/chapters/chapter13/), sezioni su robot differenziali, odometria e controllo. Collega gli esperimenti a Dynamical Systems Theory.

**Punto di arrivo:** il robot segue un comando di movimento e riesci a misurarne almeno un errore, per esempio l'errore angolare.

### Tappa 4 — Aggiungere ROS 2

*Indicativamente 3–6 sessioni, con tempi di configurazione variabili.*

Mantieni il rover Python funzionante come versione di riferimento.

- [ ] Verifica la disponibilità dei pacchetti per Apple Silicon sul sito di [RoboStack](https://robostack.github.io/GettingStarted.html). Scegli una distribuzione ROS 2 supportata dai pacchetti necessari, usando un ambiente Pixi separato.
- [ ] Verifica che due nodi demo comunichino (talker e listener).
- [ ] Esegui Turtlesim e modifica la velocità tramite topic.
- [ ] Impara nodi, topic, messaggi, publisher e subscriber con i [tutorial ROS 2](https://docs.ros.org/).
- [ ] Crea un piccolo nodo Python che pubblica comandi di velocità.
- [ ] Verifica la modalità di integrazione Webots-ROS 2 prevista per macOS nella documentazione della distribuzione scelta.
- [ ] Solo quando l'integrazione funziona, collega il tuo rover a un topic di controllo e verifica la lettura di un sensore.

Per RoboStack consulta anche le [FAQ](https://robostack.github.io/FAQ.html). Per l'integrazione con il simulatore consulta il [repository ufficiale webots_ros2](https://github.com/cyberbotics/webots_ros2).

**Nota importante:** l'esistenza di RoboStack e Webots su Apple Silicon non garantisce che l'intero stack integrato (driver, dipendenze Python, Nav2 e RViz) funzioni nativamente nella stessa configurazione. Prima di aggiungere altri componenti, verifica l'esempio minimo. Se l'integrazione richiede una configurazione troppo impegnativa, continua con Python/Webots e prova ROS 2 separatamente; un ambiente Linux compatibile o remoto sarà una decisione successiva.

**Punto di arrivo:** hai compreso la comunicazione tra nodi e, se possibile, controlli il rover tramite ROS 2. Il progetto è comunque valido anche se l'integrazione viene rinviata.

### Tappa 5 — Autonomia avanzata (facoltativa)

- [ ] Modella i frame principali e studia URDF e TF2.
- [ ] Aggiungi un LiDAR simulato e verifica i dati.
- [ ] Prova prima la localizzazione e la navigazione in un esempio già pronto.
- [ ] Esplora la mappatura con SLAM e successivamente [Nav2](https://navigation.nav2.org/).
- [ ] Se funziona sul tuo ambiente, prova a definire una destinazione e lascia che il robot pianifichi il percorso.
- [ ] Misura una semplice prestazione: arrivo a destinazione, collisioni, tempo o distanza percorsa.

**Punto di arrivo:** una demo di navigazione (se realizzabile senza trasformare la configurazione in un impegno sproporzionato).

### Tappa 6 — Chiudere il primo ciclo

- [ ] Conserva il codice e il mondo Webots funzionanti.
- [ ] Scrivi un README di poche righe: cosa fa il robot, come si avvia, cosa hai imparato.
- [ ] Conserva un video di 20–40 secondi o uno screenshot.
- [ ] Facoltativo: pubblica il progetto su GitHub, senza dati personali e senza file di terzi non redistribuibili.
- [ ] Scegli se migliorare il rover oppure passare a un altro progetto.

**Non servono tutte le estensioni per chiudere il ciclo.** Puoi concludere il primo progetto già dopo la tappa 2.

## 4. Dopo il rover — scegli la tua prossima sfida

Queste sono piste indipendenti. Per ciascuna parti da un risultato piccolo e osservabile.

| Se ti incuriosisce… | Primo esperimento | Esperimento successivo |
| --- | --- | --- |
| Manipolazione | Braccio planare 2 DOF in Python, cinematica diretta e inversa | Pick-and-place, MoveIt 2 se compatibile |
| Visione | Identificare un oggetto colorato in un'immagine con OpenCV | Rover che segue un bersaglio in simulazione |
| Sistemi fisici | Microcontrollore e sensore a bassa tensione, se disponi dell'hardware | Rover fisico con regolazione della velocità |
| Industria | Logica di un nastro trasportatore simulato | Cella virtuale con PLC e HMI, dopo verifica degli strumenti macOS |
| AI | Controllo di un ambiente semplice e confronto tra strategie | Reinforcement learning, su CPU o risorse remote se necessario |
| Ricerca | Riprodurre una figura o un risultato di un paper accessibile | Confrontare due algoritmi con misure ripetibili |

Per il braccio robotico, riprendi [Modern Robotics](https://modernrobotics.northwestern.edu/), capitoli 3, 4 e 6; approfondisci il Jacobiano e le traiettorie quando servono. Per ROS 2 e MoveIt verifica sempre la compatibilità Apple Silicon prima di configurare uno stack più pesante.

## 5. Collegare la passione alla magistrale e alla ricerca

| Materia | Come usarla nel progetto |
| --- | --- |
| Dynamical Systems Theory | Modellare il movimento e analizzare la risposta di un controllore. |
| Machine Learning | Confrontare strategie di percezione o apprendimento, dopo aver acquisito dati. |
| Sensors and Transductors | Interpretare sensori, calibrazione, sensibilità, rumore ed errori. |

### Comunità e laboratori

- [AEA PoliBa](https://it.linkedin.com/company/aeapoliba): chiedi se ci sono workshop, progetti tecnici o gruppi studenteschi attivi.
- [Decision & Control Laboratory](https://dclab.poliba.it/): esplora controllo, ottimizzazione e robotica.
- [RoboPhysics Laboratory](https://robophysics.poliba.it/): esplora la robotica soft e le tecnologie di manipolazione. Il laboratorio ha documentato la vittoria del team studentesco alla [RoboSoft Competition 2026](https://robophysics.poliba.it/news/robosoft-competition-2026-kanazawa/).

Puoi contattarli quando vuoi, anche prima della prima demo. Quando hai un risultato, invia un breve messaggio mirato con il link al progetto e chiedi un parere tecnico o quali competenze approfondire. Non dare per scontata la disponibilità di una posizione: chiedi quali modalità di partecipazione sono previste per studenti magistrali.

**Opportunità facoltativa:** se ti interessa una prima esperienza internazionale, verifica tempestivamente i requisiti e le date dell'[ETH Robotics Student Fellowship](https://robotx.ethz.ch/education/robotics-student-fellowship.html) e dei bandi Erasmus+ Traineeship PoliBa. Non subordinare il progetto alla candidatura.

## 6. Registro minimo da aggiornare quando ti va

Il registro serve solo per ripartire velocemente. Bastano tre righe per sessione; non creare altri sistemi di produttività se questo è sufficiente.

**Progetto attivo:** Rover autonomo  
**Tappa attiva:** 0 — Preparare il Mac  
**Prossima azione:** aprire il Terminale e verificare l'ambiente, poi scaricare Webots.

| Data | Cosa ho provato | Cosa è successo | Prossima azione |
| --- | --- | --- | --- |
| | | | |
| | | | |

### Come gestire un blocco

Se dopo circa 30–45 minuti un problema di installazione o compatibilità non sembra risolversi, salva il messaggio d'errore e fai una pausa. Alla sessione successiva puoi risolverlo con una guida mirata, ridurre la complessità o tornare a un esperimento già funzionante.

## Da fare ora

- [ ] Verifica i comandi della tappa 0 sul Mac.
- [ ] Installa e apri Webots.
- [ ] Segui soltanto il primo tutorial e guarda muoversi il rover.

Quando queste caselle sono spuntate, scegli il prossimo esperimento. Non è necessario leggere prima tutto Modern Robotics.

