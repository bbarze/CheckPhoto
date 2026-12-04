# CheckPhoto

**CheckPhoto** è un’applicazione desktop per Windows che aiuta a organizzare raccolte di fotografie e video.

Confronta una cartella sorgente con una libreria esistente, individua file con lo stesso nome e determina se si tratta dello stesso contenuto o di elementi diversi.

![CheckPhoto](camera-logo-design-template-282a8ada2f727b29fb8811c0cc3d4b23_screen.jpg)

## Funzionalità

- Confronto tra una cartella da controllare e una libreria fotografica.
- Ricerca ricorsiva dei file nelle sottocartelle.
- Rilevamento dei duplicati mediante hash SHA-256.
- Confronto visuale delle immagini tramite campionamento, ridimensionamento e confronto in scala di grigi.
- Confronto dei video tramite campioni estratti da cinque istanti con FFmpeg.
- Lettura della data di acquisizione dai metadati EXIF delle fotografie.
- Visualizzazione affiancata dei contenuti simili con percorso, dimensione, risoluzione, data di acquisizione e percentuale di somiglianza.
- Soglie configurabili per considerare automaticamente due elementi uguali o diversi.
- Spostamento nel Cestino dei file meno recenti o di qualità inferiore.
- Sostituzione delle copie esistenti quando il nuovo file è più grande.
- Ricerca dei duplicati già presenti nella libreria.
- Salvataggio delle cartelle e delle impostazioni nell’`App.config`.
- Registro delle operazioni mostrato nell’interfaccia e tramite log4net.

## Formati supportati

### Foto

- `.jpg`
- `.png`
- `.cr2`

### Video

- `.mp4`
- `.avi`

## Come funziona

1. Selezionare **Folder to check**, ovvero la cartella da esaminare.
2. Selezionare **Photos library**, ovvero la libreria esistente.
3. Impostare opzionalmente le soglie superiore e inferiore di somiglianza.
4. Avviare il controllo con **CHECK**.
5. L’applicazione cerca ricorsivamente i file della cartella sorgente.
6. Per ogni file viene cercata nella libreria una copia con lo stesso nome.
7. I contenuti vengono confrontati tramite hash, metadati, immagini o video.
8. Gli elementi identici o simili vengono gestiti automaticamente oppure mostrati all’utente per una decisione manuale.

Se il nuovo file è più grande di quello presente nella libreria, il vecchio file viene spostato nel Cestino e sostituito dal nuovo. Se il nuovo file è più piccolo, viene spostato nel Cestino quello nuovo.

## Tecnologie utilizzate

- C#
- Windows Presentation Foundation
- .NET Framework 4.7.2
- Visual Studio 2019
- FFMpegCore
- FFmpeg e FFprobe
- log4net
- Newtonsoft.Json
- Windows API Code Pack
- System.Drawing

## Requisiti

- Windows
- .NET Framework 4.7.2
- Visual Studio 2019 o più recente
- NuGet
- `ffmpeg.exe`, `ffprobe.exe` e `ffplay.exe`

Gli eseguibili FFmpeg vengono distribuiti nel progetto come archivi `.zip` e vengono estratti automaticamente nella cartella dell’applicazione al primo utilizzo.

## Compilazione

1. Clonare il repository:

```bash
git clone https://github.com/bbarze/CheckPhoto.git
cd CheckPhoto
```

2. Aprire `CheckPhoto.sln` con Visual Studio.
3. Ripristinare i pacchetti NuGet.
4. Selezionare la configurazione `Debug` o `Release`.
5. Compilare la soluzione.
6. Avviare il progetto `CheckPhoto`.

## Avvio manuale

Dopo la compilazione, eseguire:

```text
CheckPhoto\bin\Debug\CheckPhoto.exe
```

oppure:

```text
CheckPhoto\bin\Release\CheckPhoto.exe
```

## Migliorie possibili

- Migrazione a .NET moderno e WPF .NET.
- Aggiunta di unit test e test di integrazione.
- Supporto per ulteriori formati di immagini e video.
- Rilevamento dei contenuti duplicati indipendentemente dal nome del file.
- Algoritmi di somiglianza più robusti, come perceptual hash o rilevamento delle caratteristiche.
- Gestione corretta delle immagini ruotate, ritagliate o riscalate.
- Elaborazione asincrona e annullabile delle cartelle più grandi.
- Migliore gestione della memoria durante il confronto di immagini ad alta risoluzione.
- Anteprima più grande e interfaccia adattiva.
- Modalità di conferma anticipata per tutti i file rilevati.
- Eliminazione o sostituzione definitiva configurabile oltre al Cestino.
- Creazione di un rapporto finale in CSV o JSON.
- Localizzazione dell’interfaccia in più lingue.
- Migrazione da `packages.config` a PackageReference.
- Aggiornamento delle librerie obsolete.
- Validazione della configurazione e delle soglie percentuali.
- Pacchetti portabili o installer MSI/EXE.
- Ripristino delle operazioni effettuate in caso di errore.

## Struttura del progetto

```text
CheckPhoto/
├── App.xaml                 # Applicazione WPF
├── MainWindow.xaml(.cs)     # Interfaccia principale e processo di confronto
├── CompareWindow.xaml(.cs)  # Confronto visivo di due foto o video
├── DuplicateWindow.xaml(.cs)# Visualizzazione dei duplicati trovati
├── ucListaDuplicati.xaml    # Controllo per l’elenco dei duplicati
├── InspectionDuplicate.cs   # Modello dei duplicati rilevati
├── App.config               # Configurazioni persistenti
├── packages.config          # Dipendenze NuGet
└── log4net.config           # Configurazione dei log
```

## Licenza

Questo progetto è distribuito sotto licenza **GNU General Public License v3.0 (GPL-3.0)**.

Di conseguenza, chi utilizza, modifica o distribuisce il software deve rendere disponibile il codice sorgente delle versioni derivate secondo i termini della GPL-3.0.

Testo completo della licenza: [GNU GPL v3](https://www.gnu.org/licenses/gpl-3.0.html).

## Autore

- [bbarze](https://github.com/bbarze)
