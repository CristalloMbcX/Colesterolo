# Colesterolo e sgarri

App web installabile (PWA) per registrare la dieta settimanale, segnare gli sgarri giorno per giorno e stimare l'effetto sul colesterolo LDL e totale.

- **Dieta base**: settimana tipo, pasto per pasto.
- **Settimana e sgarri**: modifica i singoli giorni (cene fuori, dolci) e vedi quanto spostano la media settimanale dell'LDL.
- **Profilo ed esami**: dati fisici, esami di riferimento e calibrazione sulla tua risposta personale.
- **Margine sgarri**: quanto puoi ancora "spendere" in una settimana senza superare la soglia.
- **Import della dieta della nutrizionista**: carichi il PDF (giorno per giorno, con le alternative affiancate) e diventa la dieta base. Le alternative (frutta, verdura, pasta o farro…) diventano gruppi "uno a scelta", calcolati come media o sull'opzione che scegli. Si può anche incollare il testo.
- **Prodotti confezionati**: cerca per nome e marca o per codice a barre (fotocamera dove supportata) su [Open Food Facts](https://world.openfoodfacts.org/), oppure inserisci i valori dall'etichetta; poi scegli la porzione come frazione della confezione (1/4, 1/3, metà…) o in grammi.
- **Scrivi cosa hai mangiato**: un campo di testo libero che capisce frasi come "mezzo pacco di patatine, un piatto di amatriciana e 2 birre medie": riconosce alimento, quantità (mezzo, 1/3, due, uno e mezzo), unità (piatto, fetta, pacco, bicchiere, cucchiaio, etto, grammi) e pasto (a cena, a pranzo). Mostra i grammi stimati e l'impatto prima di aggiungere, e i grammi si possono correggere.
- **Piatti italiani**: circa 55 piatti con porzione standard (amatriciana, carbonara, gricia, cacio e pepe, lasagne, pizze, supplì, panini, cotoletta, parmigiana…), calcolati dagli ingredienti di una ricetta tipica.
- Circa 170 alimenti da tabelle CREA e USDA FoodData Central, più gli alimenti che aggiungi dall'etichetta.
- Equazioni da meta-analisi (Mensink/OMS 2016, Mensink 2003, Vincent 2019, Weggemans 2001, Brown 1999), con zuccheri liberi (Te Morenga 2014), cafestolo del caffè (Urgert 1997), steroli vegetali (Ras 2014), matrice di formaggi e cioccolato, risposta nel tempo (Hodson 2002), stagione (Ockene 2004), peso (Dattilo 1992) e calibrazione bayesiana sui tuoi esami: le fonti sono nella scheda *Metodo e fonti*.

Le stime hanno un intervallo di incertezza e **non sostituiscono il medico**.

## Pubblicazione con GitHub Pages

1. Nella repo: **Settings → Pages**.
2. In *Build and deployment* scegli **Source: Deploy from a branch**, branch **main**, cartella **/ (root)**, poi **Save**.
3. Dopo un minuto l'app è su `https://cristallombcx.github.io/Colesterolo/`.

## Installazione sul telefono

- **iPhone (Safari)**: apri il link, tocca Condividi e poi **Aggiungi alla schermata Home**.
- **Android (Chrome)**: apri il link, menu ⋮ e poi **Installa app** (o *Aggiungi a schermata Home*).

Funziona anche offline.

## Dati

I dati restano solo sul dispositivo (localStorage), senza server. Per salvarli o spostarli su un altro dispositivo usa **Profilo ed esami → Backup dei dati**, dove puoi scaricare, copiare e importare un backup.

## Struttura

- `index.html`: tutta l'app (HTML, CSS, JS, database alimenti)
- `manifest.webmanifest`, `icons/`: installazione come app
- `sw.js`: funzionamento offline (aumenta `VERSION` a ogni rilascio)
