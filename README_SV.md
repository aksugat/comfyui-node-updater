# ComfyUI Node Updater
[![English](https://img.shields.io/badge/lang-English-blue.svg?style=for-the-badge)](README.md)
[![Svenska](https://img.shields.io/badge/lang-Svenska-green.svg?style=for-the-badge)](README_SV.md)

Ett litet Windows-program för ComfyUIs `custom_nodes`-mapp: det berättar vilka noder som har
upstream-commits som väntar och uppdaterar **endast de du bockar för**. Slut på `git reset --hard` på
allt – och inget som har lokala ändringar rörs någonsin.

![ComfyUI Node Updater with three nodes behind upstream](screenshots/updates.png)

## Anledning
När du uppdaterar `custom_nodes` handlar det oftast om en av tre saker: ett så kallat "bulk"-skript
som återställer alla repon (och tyst kastar bort lokala commits eller ändringar), en "update all"-funktion
i Manager som inte ger dig något val, eller en terminal per mapp. Det här programmet försöker lösa de
problemen. Det visar vad som faktiskt ligger efter, låter dig välja och vägrar förstöra ditt arbete.

## Funktioner

- **Vy per nod**: nuvarande commit → upstream-commit, hur många commits den ligger efter och
  ämnesraderna för upp till tre av dem.
- **Bocka för det du vill ha**; sedan uppdaterar en knapp exakt de noderna. `Select all` / `Select none`
  och filtret `Only nodes with updates`.
- **Lokalt arbete skyddas**: en lokal commit eller en ej committad spårad fil markerar raden
  `left alone` (bärnsten) och inaktiverar kryssrutan – en reset skulle förstöra arbetet, så programmet gör det inte.
- **Requirements-installerare** (valfritt): installerar en nods `requirements.txt` i din ComfyUI-Python,
  antingen per nod eller automatiskt efter uppdateringar. Den vägrar ersätta ROCm-bygget av torch/triton (detaljer nedan).
- Hämtar sex repon åt gången, så att kontrollera ~25 noder tar bara några sekunder.
- Kommer ihåg din `custom_nodes`-mapp, fönsterstorlek och inställningar.
- **Fem teman**, som byts live från prickarna i verktygsfältet: Midnight, OLED, Nord, Dracula, Latte.
- Aktivitetslogg med varje `git`- och `pip`-steg.

## Teman

![Nord theme](screenshots/themes.png)
Välj någon av de fem prickarna till höger i verktygsfältet; fönstret och titelraden ändras omedelbart
och valet sparas. Midnight är standard, OLED är äkta svart för mörka rum och Latte är det ljusa.

## Beroenden

- Windows 10/11
- `git` i `PATH`
- .NET 8 Desktop Runtime för release-bygget (finns redan på de flesta Windows-installationer med .NET;
  annars [ladda ner det här](https://dotnet.microsoft.com/download/dotnet/8.0)). Bygg det fristående
  ("*self-contained*") om du behöver köra det på en maskin som saknar det.

## Kom igång

- **Ladda ner**: hämta `ComfyNodeUpdater.exe` från [Releases](../../releases) - en enda fil, inget installationsprogram.
- **Bygg**: se [Bygga](#bygga).

## Hur / Användning

1. Starta `ComfyNodeUpdater.exe`. Den kontrollerar den senast ihågkomna mappen; med `Change folder` väljer du din
   `custom_nodes`-mapp (t.ex. `H:\rocm313\ComfyUI\custom_nodes`).
2. Blå rader har uppdateringar. Bocka för dem du vill ha och tryck på **Update selected**.
3. Starta om ComfyUI så att den nya nodkoden laddas.

En nod som du nyss klonat ligger redan på upstreams senaste commit, så den visas aldrig som uppdaterbar.
Det gör inget – dess beroendekrav (*requirements*) spelar fortfarande roll:

### Färska kloner och `requirements.txt`

Varje rad som har en `requirements.txt` visar en **Install requirements**-knapp, även när noden är
`up to date`:

![Installera beroenden efter en färsk klon](screenshots/requirements.png)

- **Manuellt**: klicka på knappen – den visar vad som skulle installeras och frågar först.
- **Automatiskt**: bocka för `Install requirements.txt after updating (portable Python)`; för varje nod
  som uppdateras installeras kraven direkt efter återställningen. Måltolkens sökväg står på samma rad
  (`python: …\python_embeded\python.exe`); `settings` öppnar pip-inställningarna.

### Conda eller någon annan miljö

`settings` tar ett kommando som slutar med `-m pip`, så installationen kan göras i vilken miljö ComfyUI än körs i:

![pip-inställningar](screenshots/pip-settings.png)

```text
{python} -m pip                                          (standard: python-sökvägen ovan)
conda run -n comfy --no-capture-output python -m pip
call C:\miniconda3\Scripts\activate.bat comfy && python -m pip
```

`{python}` ersätts med sökvägen i det första fältet, så i det enkla conda-fallet pekar man det fältet mot `…\miniconda3\envs\comfy\python.exe`. Kommandot körs via `cmd`, så `&&`-kedjor och aktiveringsskript fungerar precis som i en terminal.

### Den kan inte förstöra ditt ROCm-bygge

En blind `pip install -r requirements.txt` kan dra in CUDA-paket i en ROCm-miljö. Det här programmet:

1. Tar bort `torch`, `torchvision`, `torchaudio`, `triton`, `triton-windows`, `pytorch-triton`,
   `pytorch-triton-rocm`, `xformers`, `flash-attn`, `tensorrt`, `onnxruntime-gpu` från filen, och
   tar bort pip-alternativrader (`-r`, `--index-url`, `-e`) så att de inte kan komma tillbaka.
2. Kör `pip install --dry-run --report` först; om ett *beroende* skulle installera något blockerat paket,
   vägrar den och namnger det innan något skrivs till disk.
3. Först därefter körs den riktiga installationen, med utdata som strömmas direkt till aktivitetsloggen.

## Vad den inte gör

- Ingen `git clean`, ingen filradering och inga ospårade (untracked) filer rörs.
- Ingen reset på en nod som har lokala commits eller ej committade spårade filer.
- Inga egna nätverksanrop: bara git fetch/pull för mappen du pekar den mot, och pip när du ber den installera något.

Själva uppdateringen är `git reset --hard <upstream>` – på en ren nod ger det samma resultat som `git pull` skulle ge dig.

## Kommandorad

Användbart i skript och för att kontrollera utan fönster:

```text
ComfyNodeUpdater.exe --self-test report.txt            # skapar tillfälliga repos, 18 kontroller, exit 0/1
ComfyNodeUpdater.exe --check <custom_nodes> report.txt # endast fetch-skanning, skriver report.txt (+ .json)
ComfyNodeUpdater.exe --pip <node folder> [report.txt] [python.exe] [command]
ComfyNodeUpdater.exe --folder <custom_nodes> [--theme nord] # öppna fönstret på den mappen, engångskörning
ComfyNodeUpdater.exe --version
```

`--check` uppdaterar aldrig någonting. `--pip` följer samma filter- och dry-run-regler som fönstret.

## Bygga

Källkoden är i C# / .NET 8 / WPF, utan NuGet-paket.

```powershell
git clone https://github.com/aksugat/comfyui-node-updater
cd comfyui-node-updater
./build.ps1            # -> dist\ComfyNodeUpdater.exe
```

eller manuellt:

```powershell
dotnet publish src -c Release -r win-x64 --self-contained false `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o dist
```

För en dator utan .NET, lägg till `--self-contained true` (en enstaka fil på ca 150 MB).

`./build.ps1 -SelfContained` gör det åt dig.

## Struktur

| Sökväg | Beskrivning |
|---|---|
| `src/MainWindow.xaml(.cs)` | fönstret |
| `src/NodeChecker.cs` | skanning, fetch, behind/ahead, skydd av lokalt arbete |
| `src/Git.cs` | git-köraren (inget konsolfönster, inga frågor) |
| `src/PipInstaller.cs` | filtrering av requirements, dry-run-skydd, installation |
| `src/Models.cs` | en rads status och text |
| `src/Settings.cs` | sparad mapp, python-sökväg, alternativ |
| `src/SelfTest.cs` | kontroller med tillfälliga repos som används av `--self-test` och CI |
| `src/Headless.cs` | `--check`-läge |

## Anteckningar

- `.NET 8` krävs vid körning för release-bygget; det krävs inte för det fristående (self-contained) bygget.
- Appen läser endast git-status; den varken klonar, raderar eller lägger till noder.
- Testad på Windows 11 med ComfyUI 0.44 och ROCm, mot tillfälliga repos för skyddsmekanismerna och
  från början till slut genom fönstret för uppdateringsflödet.

## Publicera en ny version

Versionen ligger i `src/ComfyNodeUpdater.csproj` (`<Version>`). För att publicera:

```powershell
# höj <Version>, gör en commit, och kör sedan:
git tag v1.0.1
git push origin v1.0.1
```

CI bygger exe-filen, kör självtestet med 18 kontroller och bifogar binärfilen till en GitHub-release för taggen.

## Licens

MIT — se [LICENSE](LICENSE).
