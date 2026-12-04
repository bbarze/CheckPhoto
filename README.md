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
- Visualizzazione affiancata dei contenuti simili con:
  - percorso;
  - dimensione;
  - risoluzione;
  - data di acquisizione;
  - percentuale di somiglianza.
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
