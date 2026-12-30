# Beginning C++ Game Programming - Second Edition

[English](README.md) | **Italiano**

## Informazioni su questo repository

<img src="images/book-cover.jpg" width="180" align="right" alt="Copertina del libro Beginning C++ Game Programming, Second Edition, di John Horton, Packt">

Questo repository è un fork di [PacktPublishing/Beginning-Cpp-Game-Programming-Second-Edition](https://github.com/PacktPublishing/Beginning-Cpp-Game-Programming-Second-Edition), il codice che accompagna il libro *Beginning C++ Game Programming - Second Edition* di John Horton, pubblicato da Packt nel 2019 (ISBN 978-1-83864-857-2). Il codice è distribuito con licenza MIT (file `LICENSE`, copyright 2019 Packt). A parte la correzione descritta più sotto, il fork non modifica il codice: aggiunge questa sezione, la pagina in italiano `README.it.md` e le immagini in `images`.

Il libro costruisce cinque giochi in C++ con la libreria SFML e il repository lo segue capitolo per capitolo: ogni cartella contiene il gioco com'è alla fine di quel capitolo, con le immagini, i font e i suoni che carica. Le cartelle dei capitoli contengono in tutto 164 file `.cpp` e 116 file `.h`.

<br clear="right">

| Cartelle | Gioco | Contenuto |
| --- | --- | --- |
| `Chapter01` – `Chapter05` | Timber | Un solo sorgente, `Timber.cpp`, in due varianti: `code` (1920×1080, a schermo intero) e `low res` (finestra 960×540). Risorse in `fonts`, `graphics` e `sound`. |
| `Chapter06` – `Chapter07` | Pong | `Pong.cpp` con la classe `Bat` (capitolo 6) e la classe `Ball` (capitolo 7). Solo sorgenti. |
| `Chapter08` – `Chapter13` | Zombie Arena | Da 3 a 14 sorgenti: `Player`, `CreateBackground`, `TextureHolder`, `Zombie`, `CreateHorde`, `Bullet`, `Pickup`. Risorse in `graphics` e `sound`. |
| `Chapter14` – `Chapter18` | Thomas Was Late | Una classe `Engine` divisa tra `Input.cpp`, `Update.cpp` e `Draw.cpp`, poi `Thomas`, `Bob`, `LevelManager`, `HUD`, `SoundManager` e `ParticleSystem`. Quattro file di livello in `levels`, un vertex shader e un fragment shader in `shaders`. |
| `Chapter19`, `Chapter20-22` | Space Invaders ++ | 36 sorgenti nel capitolo 19 (schermate, pannelli dell'interfaccia, gestori dell'input, `SoundEngine`) e 76 nei capitoli 20-22, che aggiungono `GameObject` con i suoi componenti (trasformazione, grafica, aggiornamento, collisione), `LevelManager`, `PlayModeObjectLoader` e `PhysicsEnginePlayMode`. Il livello è in `world/level1`. |

<table>
<tr>
<td align="center"><img src="images/timber-start.png" width="420" alt="Schermata iniziale di Timber: l'albero, il taglialegna, una lapide e la scritta Press Enter to start"><br>Timber (<code>Chapter05/low res</code>): schermata iniziale</td>
<td align="center"><img src="images/timber-gameplay.png" width="420" alt="Timber durante una partita: rami sull'albero, punteggio 4 e la barra rossa del tempo"><br>Timber: una partita in corso</td>
</tr>
<tr>
<td align="center"><img src="images/pong-gameplay.png" width="420" alt="Pong: schermo nero con la racchetta in basso, la pallina, punteggio e vite"><br>Pong (<code>Chapter07</code>)</td>
<td align="center"><img src="images/zombie-arena-start.png" width="420" alt="Schermata iniziale di Zombie Arena con la scritta Press Enter to play"><br>Zombie Arena (<code>Chapter13</code>): schermata iniziale</td>
</tr>
<tr>
<td align="center"><img src="images/zombie-arena-gameplay.png" width="420" alt="Zombie Arena: l'arena murata vista dall'alto con il giocatore, gli zombie, le munizioni, la barra della salute e i contatori di ondata e zombie"><br>Zombie Arena: la prima ondata</td>
<td align="center"><img src="images/thomas-was-late-gameplay.jpg" width="420" alt="Thomas Was Late: un personaggio su una piattaforma, numero del livello e tempo rimasto"><br>Thomas Was Late (<code>Chapter18</code>): livello 1</td>
</tr>
<tr>
<td align="center"><img src="images/space-invaders-select-screen.png" width="420" alt="Schermata di selezione di Space Invaders ++ con i pulsanti Play e Quit"><br>Space Invaders ++ (<code>Chapter20-22</code>): schermata di selezione</td>
<td></td>
</tr>
</table>

*Schermate riprese il 30 dicembre 2026 dalle finestre dei programmi compilati da questo repository; i dettagli sono nella prova di esecuzione più sotto.*

`Runnable Games` contiene gli eseguibili per Windows dei cinque giochi, 20 file `.exe` in tutto, con accanto le DLL di SFML e le risorse. Timber, Zombie Arena e Thomas Was Late hanno un eseguibile per capitolo (per gli ultimi due i numeri di capitolo nei nomi dei file non corrispondono alle cartelle dei capitoli di questo repository); Timber e Zombie Arena hanno anche una "Enhanced Version". Le cartelle di Pong e Space Invaders contengono anche file prodotti dalla compilazione (`.obj`, `.pdb`, `.ilk`).

Il repository non ha file di soluzione o di progetto di Visual Studio, solo sorgenti e risorse. Il README originale elenca il software richiesto: Visual Studio Community 2019 e SFML.

**Modifica in questo fork, 29 dicembre 2026.** `Chapter11/code/TextureHolder.h` nel repository originale era un file vuoto, quindi quel capitolo non poteva compilare. Ora è una copia dell'header del capitolo 12, il cui `TextureHolder.cpp` è identico a quello del capitolo 11.

**Prova di compilazione, 29 dicembre 2026.** Le 25 cartelle che contengono un programma (`code` e `low res` nei capitoli da 1 a 5, poi una per capitolo fino a `Chapter20-22`) sono state compilate in una copia del repository, ciascuna con tutti i suoi file `.cpp`, usando il compilatore da riga di comando di Visual Studio 2026 (MSVC 14.52, x64, `/std:c++17 /EHsc /MD /W3`) e il pacchetto ufficiale di SFML 2.5.1 per Visual C++ 15 (64 bit), collegando `sfml-graphics`, `sfml-window`, `sfml-system`, `sfml-audio` e `sfml-network`. Tutte e 25 si compilano e si collegano senza errori, compreso il capitolo 11, con 519 avvisi in tutto, quasi tutti conversioni tra tipi numerici. Due avvisi indicano probabili difetti del codice originale, lasciati come sono: `populateEmitters` nei capitoli 17 e 18 chiama `vSoundEmitters.empty()` dove il commento dice che il vettore va svuotato, e `GameObject::getEncompassingRectCollider` in `Chapter20-22` non restituisce un valore quando l'oggetto non ha un collider.

**Prova di esecuzione, 30 dicembre 2026.** Cinque dei programmi compilati il giorno prima sono stati avviati, uno per gioco: `Chapter05/low res` (Timber), `Chapter07` (Pong), `Chapter13` (Zombie Arena), `Chapter18` (Thomas Was Late) e `Chapter20-22` (Space Invaders ++). Ciascuno è stato eseguito da una cartella con l'eseguibile, le DLL di SFML 2.5.1 e le cartelle delle risorse del suo capitolo. In tre di questi capitoli manca un file che il codice carica: `Chapter07` e `Chapter13` non hanno la cartella `fonts`, anche se il loro codice carica `fonts/DS-DIGI.ttf` e `fonts/zombiecontrol.ttf` (`Chapter13` legge anche `gamedata/scores.txt`), e la cartella `fonts` di `Chapter18` contiene solo un `README.txt`, mentre il codice carica `fonts/Roboto-Light.ttf`. Per questa prova i tre font sono stati copiati dalle cartelle corrispondenti di `Runnable Games`.

- Timber mostra "Press Enter to start!"; Invio avvia la partita e le frecce sinistra e destra tagliano l'albero (il punteggio sale).
- Pong mostra la racchetta, la pallina in movimento, il punteggio e le vite.
- Zombie Arena mostra la schermata iniziale; Invio porta all'elenco dei potenziamenti e il tasto 1 all'arena, con la prima ondata di zombie.
- Thomas Was Late mostra "Press Enter when ready!"; Invio avvia il livello 1 e il tempo comincia a scendere.
- Space Invaders ++ mostra la schermata di selezione con i pulsanti Play e Quit, che non sono stati premuti.

L'audio non è stato verificato (i programmi sono stati eseguiti con l'uscita audio disattivata). Gli altri 20 programmi compilati il 29 dicembre e gli eseguibili in `Runnable Games` non sono stati avviati.

Il README originale, in inglese, è in [README.md](README.md).
