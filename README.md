# 🏠 Domocasa — Web App (Blazor)

Interfaccia web sviluppata in **Blazor** per il controllo domotico dell'abitazione all'interno dell'ecosistema IoT **domocasa**. Consente di navigare tra le stanze della casa e gestire i relativi dispositivi con un'interfaccia chiara, pulita e immediata.

## ✨ Panoramica

Dalla schermata **Home** è possibile accedere rapidamente a ciascun ambiente tramite il menu laterale o le card colorate dedicate alle stanze:

* **Cucina (`/cucina`)** — Controllo di *Luce cappa* e *Lampadario*
* **Soggiorno (`/soggiorno`)** — Controllo di *Lampadario* e *Ventilatore*
* **Camera da letto (`/camera-da-letto`)** — Controllo di *Bajour destra*, *Bajour sinistra* e *Lampadario*
* **Bagno (`/bagno`)** — Controllo della *Lampada*

Ogni dispositivo mostra uno stato visivo in tempo reale (*Acceso/Spento* o *Accesa/Spenta*) e pulsanti dedicati per l'attivazione e lo spegnimento.

## 🖥️ Anteprima interfaccia

![Schermata Home di Domocasa](docs/dashboard.PNG)

![Schermata Home di Domocasa](docs/soggiorno.PNG)

## 🧱 Architettura e integrazione

L'applicazione web fa parte dell'architettura **domocasa**, che affianca all'interfaccia Blazor anche client **Desktop (WPF)** e **Mobile (MAUI)**. Lo scambio dei messaggi avviene tramite **RabbitMQ** (con *Virtual Host*, *Exchange* dedicati e code per dispositivo/servizio), consentendo il dialogo disaccoppiato con i microcontrollori fisici e con **Azure Function** per l'elaborazione.

## 🚀 Avvio locale

1. Clona il repository:
   ```bash
   git clone <url-del-repository>
   ```
2. Entra nella cartella del progetto Blazor e ripristina i pacchetti:
   ```bash
   cd <cartella-progetto-blazor>
   dotnet restore
   ```
3. Avvia l'applicazione:
   ```bash
   dotnet run
   ```

## 🛠️ Roadmap / Prossimi passi

* Collegamento effettivo dei comandi (`Accendi` / `Spegni`) al broker **RabbitMQ** per pilotare i dispositivi reali e ricevere lo stato aggiornato.
* Estrazione di un componente riutilizzabile per le card dei dispositivi (`DeviceCard`) per ridurre la duplicazione del markup tra le stanze.
* Aggiunta di funzionalità extra (es. regolazione velocità ventilatore o scenari rapidi).