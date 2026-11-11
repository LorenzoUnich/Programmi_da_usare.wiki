# Glossario Git / GitHub (minimo indispensabile)
Questi sono un insieme di comandi fondamentali per github. Fanne buon uso!
## Concetti base

| Termine | Significato |
|---|---|
| **Repository (repo)** | La "cartella del progetto" gestita da Git. Contiene i file + tutta la storia delle modifiche (nascosta nella cartella `.git/`). |
| **Working directory** | I file che vedi e modifichi normalmente nella cartella. |
| **Staging area (index)** | Zona intermedia: i file che hai "preparato" con `git add` e che entreranno nel prossimo commit. |
| **Commit** | Uno "snapshot" (fotografia) dello stato dei file in un certo istante, con un messaggio e un autore. Ogni commit ha un hash, ossia un codice identificativo (es. `ad96501`). |
| **HEAD** | Puntatore al commit corrente (dove sei "adesso" nella storia). |
| **Branch** | Un ramo di sviluppo, cioè una linea di commit. Permette di lavorare in parallelo senza toccare il ramo principale. Se per esempio vuoi fare delle modifiche di cui non sei sicuro a partire dal codice principale |
| **main** | Nome del branch principale (prima si chiamava `master`). È quello che di solito vedi su GitHub. Solitamente crei i branch a partire da questo. |
| **Remote** | Una copia del repository che sta su un server (nel tuo caso GitHub). |
| **origin** | Nome convenzionale del remote principale (quello da cui hai clonato o a cui hai collegato la cartella). |
| **Tracking** | Un branch locale è "collegato" (tracking) a un branch remoto: `main` locale ↔ `origin/main` remoto. |
| **Upstream** | Il branch remoto a cui il tuo branch locale è collegato (es. `origin/main` per il tuo `main`). |

## Comandi / azioni

| Comando | Cosa fa |
|---|---|
| `git init` | Trasforma una cartella normale in un repository Git (crea `.git/`). Si fa una volta sola. |
| `git clone <url>` | Scarica un repository remoto in locale (copia completa con storia). |
| `git status` | Mostra lo stato: file modificati, in staging, branch corrente, se sei avanti/indietro rispetto al remoto. **Il comando più utile.** |
| `git add <file>` / `git add .` | Sposta file dalla working directory alla **staging area** (li "prepara" per il commit). |
| `git commit -m "msg"` | Crea un commit con i file in staging e il messaggio dato. |
| `git push` | Carica i commit locali sul remote (GitHub). |
| `git pull` | Scarica i commit dal remote e li **unisce** al tuo branch locale (merge). |
| `git pull --rebase` | Scarica i commit remoti e **riappende i tuoi sopra** (storia lineare, senza commit di merge). Preferibile se lavori da solo. |
| `git fetch` | Scarica i commit remoti **senza** unirli al tuo lavoro. Serve solo a "vedere" cosa c'è di nuovo. |
| `git log --oneline` | Mostra la lista dei commit (hash + messaggio), dal più recente. |
| `git diff` | Mostra le differenze tra working directory e staging (o tra commit, con argomenti). |
| `git branch` | Elenca i branch locali. `git branch -vv` mostra anche il tracking e se sei avanti/indietro. |
| `git switch <nome>` / `git checkout <nome>` | Cambia branch. |
| `git switch -c <nome>` | Crea un nuovo branch e ci si sposta sopra. |
| `git merge <branch>` | Unisce un altro branch dentro quello corrente (crea un commit di merge se le storie sono divergenti). |
| `git rebase <branch>` | Riappende i tuoi commit sopra un altro branch (riscrive la storia, più pulito ma da non usare su commit già condivisi). |
| `git remote -v` | Mostra gli URL dei remote configurati (fetch e push). |
| `git remote set-url origin <url>` | Cambia l'URL del remote `origin` (es. da HTTPS a SSH). |
| `git reset --hard <commit>` | Riporta il branch (e i file!) a un commit precedente. **Distruttivo**: perdi le modifiche non committate. |
| `git restore <file>` | Annulla le modifiche non committate di un file (torna all'ultimo commit). |
| `git stash` | Mette da parte le modifiche non committate (per riprenderle dopo con `git stash pop`). |

## Termini di stato

| Termine | Significato |
|---|---|
| **Untracked** | File che Git non sta ancora tracciando (mai aggiunto con `git add`). |
| **Modified** | File tracciato ma modificato rispetto all'ultimo commit, non ancora in staging. |
| **Staged** | File in staging, pronto per il prossimo commit. |
| **Clean** | Nessuna modifica pendente: working directory = ultimo commit. |
| **Ahead N** | Il tuo branch locale ha N commit in più rispetto al remoto (devi fare `push`). |
| **Behind N** | Il remoto ha N commit in più rispetto al locale (devi fare `pull`). |
| **Diverged** | Sia tu che il remoto avete commit in più: serve `pull --rebase` (o merge) prima di pushare. |
| **Fast-forward** | Push/pull che non richiede merge perché le storie non sono divergenti (solo aggiunta lineare di commit). |
| **Conflict** | Due modifiche incompatibili sullo stesso punto di un file: Git chiede di risolverlo a mano. |
| **`.gitignore`** | File di testo che elenca pattern di file/cartelle da **non** tracciare (es. `.DS_Store`, `*.log`, `__pycache__/`). |

## Flusso tipico (solo, niente collaboratori)


```cd "/percorso/della/tua/cartella"```     # se non sei già dentro

***

```git status ```                          # 1. guarda cosa è cambiato
***
```git add . ```                             # 2. prepara TUTTO (o `git add file.py` per uno solo)
***
```git commit -m "descrizione breve"    ```  # 3. fotografa
***
```git push    ```                          # 4. spedisci a GitHub