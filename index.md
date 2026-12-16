---
title: GymTracker - Privacy
---

[Italiano](#informativa-sulla-privacy-di-gymtracker) · [English](#english)

# Informativa sulla privacy di GymTracker

In vigore dal 16 dicembre 2026. Sviluppatore: Miky01. Contatto:
gymtracker.apps@gmail.com.

## In breve

- GymTracker tiene i tuoi dati **solo sul tuo telefono e sul tuo orologio**.
- L'app **non ha un server** e **non chiede il permesso di usare Internet**: non invia dati
  a me, a nessun servizio di analisi, di pubblicità o di segnalazione degli errori.
- Non ci sono account, registrazioni o profili online.
- Health Connect, il backup e l'orologio sono funzioni che decidi tu: l'app funziona anche senza.

## Quali dati usa l'app

**Allenamenti.** Schede, esercizi, serie (peso, ripetizioni, note), orari e durata degli
allenamenti. Li scrivi tu, dal telefono o dall'orologio.

**Corpo.** Se usi la sezione Corpo: data di nascita, altezza e sesso (servono solo alla stima del
grasso corporeo), peso, misure del corpo, pliche, foto dei check-in e la stima del grasso che l'app
calcola. Sono dati sulla salute e sull'aspetto fisico. Li inserisci tu, oppure il peso arriva da
Health Connect (vedi sotto). Le foto che scegli dalla galleria vengono **copiate** nello spazio
privato dell'app: l'originale resta dov'è.

**Battito e calorie.** Se l'orologio le misura durante un allenamento, l'app salva il battito
cardiaco e le calorie totali di quell'allenamento. Se l'orologio non le fornisce, l'app non le
inventa: il dato risulta "non disponibile".

**Impostazioni.** Lingua, colore, unità di misura, cartella del backup, se hai già visto
l'introduzione.

## Dove stanno i dati

In un database sul telefono e in un database sull'orologio, nello spazio privato dell'app, che le
altre app non possono leggere. Le foto dei check-in sono file nello stesso spazio privato. Se
disinstalli l'app, il sistema li cancella.

## Con chi sono condivisi

Con nessuno, tranne nei quattro casi seguenti, che dipendono da una tua scelta.

### 1. Telefono e orologio

Il telefono manda all'orologio le schede, gli esercizi, l'unità di misura e il colore scelti;
l'orologio manda al telefono gli allenamenti fatti, le serie, il battito e le calorie. Lo scambio
usa il servizio di comunicazione fra telefono e orologio di Google (Wear OS Data Layer, parte di
Google Play Services): **non passa da un server di GymTracker**, che non esiste. Peso, misure del
corpo e foto **non** vanno all'orologio.

### 2. Health Connect

Health Connect è il deposito dei dati di salute di Android. L'app lo usa solo se glielo permetti,
con i permessi che Android ti mostra:

- **lettura del peso**, e delle pesate passate se concedi anche l'accesso allo storico: serve a
  mostrare il peso nella sezione Corpo. Non legge nient'altro;
- **scrittura degli allenamenti conclusi**, solo se attivi l'esportazione dalle Impostazioni: la sessione
  (orario di inizio e fine e nome della scheda), il battito e le calorie totali misurate
  dall'orologio. Serie, pesi e ripetizioni non vengono scritti.

I permessi si chiedono una volta sola al primo avvio, con una breve spiegazione prima della schermata
di Health Connect, e puoi rifiutarli: l'app funziona uguale. Dopo si chiedono solo quando premi il
pulsante relativo. Concedere i permessi non accende l'esportazione: gli allenamenti si scrivono solo
se la attivi dalle Impostazioni. I permessi si revocano in qualsiasi momento dalle impostazioni di
Health Connect. Quello che scrivi in Health Connect può
essere letto dalle altre app a cui concedi il permesso: dipende da loro e da te, non da GymTracker.

### 3. Backup

Il backup è un file `.gymbackup` che l'app scrive in una **cartella che scegli tu** (anche una
cartella di un servizio come Google Drive, se il telefono la espone). Contiene allenamenti, schede,
dati del corpo e foto. **Non è cifrato**: chi può aprire quella cartella può leggerlo. Se la scegli
dentro un servizio online, quel servizio lo tratta secondo le proprie regole. Non scegliendo
nessuna cartella, nessun backup viene creato.

### 4. Quello che decidi di inviare tu

L'app non ha accesso a Internet. Alcune funzioni preparano un testo o un file e lo passano
all'app che scegli tu, **solo quando premi il pulsante** e ogni volta da capo:

- **Condividi scheda**: il file della scheda, con i pesi solo se lo chiedi;
- **Importa, crea, correggi o modifica una scheda con un'AI** (per esempio ChatGPT o Gemini): le
  istruzioni e i nomi dei tuoi esercizi; per correggere una risposta anche il testo che avevi
  incollato e gli errori trovati dall'app; per modificare una scheda anche quella scheda con i suoi
  pesi e le sue note e la richiesta che scrivi; per crearne una quello che scrivi nella
  richiesta, se scrivi qualcosa, i nomi dei tuoi esercizi e, solo se sono
  accesi in quel momento, il riassunto dei tuoi allenamenti e i tuoi dati (sesso, età, altezza e
  peso attuale; mai la data di nascita);
- **Analisi dei progressi con un'AI**: un riassunto degli allenamenti delle ultime settimane
  (frequenza, volume, serie per gruppo muscolare, andamento e record degli esercizi); solo se li
  attivi quella volta, l'andamento del peso corporeo e il tipo del tuo obiettivo; e, se la scegli, una
  tua scheda con i pesi e le note, da far rivedere. Mai foto, misure o battito;
- **Segnala allo sviluppatore**: un'email, che invii tu dalla tua app di posta, con l'elenco delle
  cose che l'app non ha saputo importare, la versione e la lingua. Mai la scheda.

I dati facoltativi partono solo se in quella schermata il loro interruttore è acceso. Dall'invio il testo è trattato
dall'app o dal servizio che hai scelto, secondo le sue regole: GymTracker non lo vede e non lo
riceve. Le istruzioni per l'AI contengono il link a una pagina pubblica del sito di GymTracker con
gli eventuali aggiornamenti delle regole: la apre l'AI, non l'app, e non riceve nessun tuo dato.

## Permessi che l'app chiede

| Permesso | A cosa serve |
|---|---|
| Health Connect: peso, storico del peso, scrittura di allenamento, battito e calorie | Vedi sopra. Solo su tua richiesta |
| Notifiche | L'avviso di fine recupero |
| Allarmi esatti | Far suonare l'avviso di fine recupero al secondo |
| Vibrazione | La vibrazione dell'avviso |
| Orologio: battito, riconoscimento dell'attività e sensori | Misurare battito e calorie durante l'allenamento. Se li neghi, l'allenamento funziona lo stesso |

L'app non chiede la posizione, i contatti, il microfono, la fotocamera né l'accesso a tutte le tue
foto: sceglie solo le foto che selezioni tu, con il selettore di sistema.

## Per quanto tempo si conservano

Finché non li cancelli o non disinstalli l'app. Un backup resta nella cartella finché non lo
cancelli tu; dei backup automatici l'app tiene gli ultimi 10 e rimuove i più vecchi, solo nella cartella che hai scelto.

## I tuoi diritti

I dati sono già sul tuo dispositivo: puoi vederli, correggerli, esportarli (il backup) e
cancellarli (dall'app o disinstallandola). Poiché non ricevo i tuoi dati, non ho niente da
consegnarti o cancellare per tuo conto. Per qualunque domanda: gymtracker.apps@gmail.com.

## Minori

L'app non è pensata per i minori di 16 anni e non li cerca come pubblico.

## Cambiamenti

Se cambierà il modo in cui l'app tratta i dati, questa pagina sarà aggiornata prima dell'uscita della
versione che lo cambia, con una nuova data di entrata in vigore.

---

<a id="english"></a>

# GymTracker privacy policy

Effective 16 December 2026. Developer: Miky01. Contact:
gymtracker.apps@gmail.com.

## In short

- GymTracker keeps your data **only on your phone and your watch**.
- The app has **no server** and **does not request the Internet permission**: it sends no data to
  me, nor to any analytics, advertising or crash-reporting service.
- There are no accounts, sign-ups or online profiles.
- Health Connect, backup and the watch are features you choose: the app works without them.

## What data the app uses

**Workouts.** Plans, exercises, sets (weight, repetitions, notes), start and end times and
duration of workouts. You enter them, on the phone or on the watch.

**Body.** If you use the Body section: date of birth, height and sex (used only to estimate body
fat), weight, body measurements, skinfolds, check-in photos and the body-fat estimate the app
computes. This is health and physical-appearance data. You enter it yourself, or the weight
comes from Health Connect (see below). Photos you pick from your gallery are **copied** into the
app's private storage: the original stays where it is.

**Heart rate and calories.** If the watch measures them during a workout, the app saves the heart
rate and the total calories of that workout. If the watch does not provide them, the app does not
make them up: the value is shown as "not available".

**Settings.** Language, color, units, backup folder, whether you have already seen the
introduction.

## Where the data lives

In a database on the phone and a database on the watch, in the app's private storage, which other
apps cannot read. Check-in photos are files in the same private storage. If you uninstall the app,
the system deletes them.

## Who it is shared with

Nobody, except in the four cases below, each of which depends on your choice.

### 1. Phone and watch

The phone sends the watch the plans, exercises, unit and color you chose; the watch sends the phone
the workouts done, sets, heart rate and calories. The exchange uses Google's phone-to-watch
communication service (Wear OS Data Layer, part of Google Play Services): **it does not go through
a GymTracker server**, which does not exist. Weight, body measurements and photos are **not** sent
to the watch.

### 2. Health Connect

Health Connect is Android's store for health data. The app uses it only if you allow it, with the
permissions Android shows you:

- **reading weight**, and past weigh-ins if you also grant access to history: used to show your
  weight in the Body section. It reads nothing else;
- **writing completed workouts**, only if you turn on the export in Settings: the session
  (start and end time and the plan name), heart rate and total calories measured by the watch.
  Sets, weights and repetitions are not written.

Permissions are requested once, at first launch, with a short explanation before the Health Connect
screen, and you can decline them: the app works the same. After that they are requested only when you
press the relevant button. Granting the permissions does not turn the export on: workouts are written
only if you turn it on in Settings. You can revoke the permissions at any time in Health Connect
settings. What you write to Health Connect can be read
by other apps you grant permission to: that depends on them and on you, not on GymTracker.

### 3. Backup

A backup is a `.gymbackup` file the app writes into a **folder you choose** (including a folder of
a service such as Google Drive, if your phone exposes it). It contains workouts, plans, body data
and photos. **It is not encrypted**: anyone who can open that folder can read it. If you choose a
folder inside an online service, that service handles it under its own rules. If you choose no
folder, no backup is made.

### 4. What you decide to send

The app has no Internet access. Some features prepare a text or a file and hand it to the app you
choose, **only when you press the button**, and every time anew:

- **Share plan**: the plan file, with weights only if you ask for them;
- **Import, create, fix or edit a plan with an AI** (for example ChatGPT or Gemini): the
  instructions and the names of your exercises; to fix an answer, also the text you had pasted and
  the errors the app found; to edit a plan, also that plan with its weights and notes and the
  request you write; to create one, what you write in the request, if anything, the names of
  your exercises and, only if they are switched on at that moment, the
  summary of your workouts and your details (sex, age, height and current weight; never your date
  of birth);
- **Progress analysis with an AI**: a summary of your workouts over the last weeks (frequency,
  volume, sets per muscle group, trend and records of your exercises); only if you turn them on
  that time, your body-weight trend and the type of your goal; and, if you pick one, one of your plans with
  its weights and notes, to be reviewed. Never photos, measurements or heart rate;
- **Report to the developer**: an email, which you send from your own mail app, listing the things
  the app could not import, plus the app version and language. Never the plan.

Optional data is sent only if its switch is on in that screen. Once sent, the text is handled by the
app or service you chose, under its own rules: GymTracker does not see or receive it. The
instructions for the AI contain a link to a public page on the GymTracker site with any updates to
the rules: the AI opens it, not the app, and it receives none of your data.

## Permissions the app requests

| Permission | What it is for |
|---|---|
| Health Connect: weight, weight history, write workout, heart rate and calories | See above. Only on your request |
| Notifications | The end-of-rest alert |
| Exact alarms | Sounding the end-of-rest alert on the second |
| Vibration | The alert vibration |
| Watch: heart rate, activity recognition and sensors | Measuring heart rate and calories during a workout. If you deny them, the workout still works |

The app does not request location, contacts, microphone, camera or access to all your photos: it
only reads the photos you select, through the system picker.

## How long it is kept

Until you delete it or uninstall the app. A backup stays in the folder until you delete it; the
app keeps the latest 10 automatic backups and removes older ones, only inside the folder you chose.

## Your rights

The data is already on your device: you can see it, correct it, export it (the backup) and delete
it (in the app or by uninstalling). Because I do not receive your data, there is nothing for me to
hand over or delete on your behalf. For any question: gymtracker.apps@gmail.com.

## Children

The app is not designed for children under 16 and does not target them.

## Changes

If the way the app handles data changes, this page will be updated before the release that
changes it, with a new effective date.
