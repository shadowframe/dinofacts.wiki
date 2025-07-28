# GIT die wichtigsten Befehle

## Git installieren und konfigurieren

### 1. GIT herunterladen:

[git-scm.com](https://git-scm.com/downloads/win)

### 2. 

## 🐙 Git Repository klonen & Python Umgebung einrichten

### 1. Repository klonen

Kopiere das gewünschte Repository auf deinen Rechner oder Server:

```bash
git clone git@github.com:shadowframe/REPONAME.git
```

### 2. Wechsle in das geklonte Verzeichnis

```bash
cd REPONAME
```

### 3. Virtuelle Python-Umgebung erstellen

Der folgende Befehl funktioniert auf **MacOS**, **Linux** und **Windows** (CMD/Powershell):

```bash
python -m venv .venv
```

### 4. Virtuelle Umgebung aktivieren

- **MacOS / Linux:**

    ```bash
    source .venv/bin/activate
    ```

- **Windows (CMD):**

    ```cmd
    .venv\Scripts\activate
    ```

- **Windows (PowerShell):**

    ```powershell
    .venv\Scripts\Activate.ps1
    ```

> **Hinweis:**  
> Auf Windows unterscheidet sich die Aktivierung der Umgebung.  
> Mehr Infos findest du hier:  
> [Python Virtual Environments (w3schools)](https://www.w3schools.com/python/python_virtualenv.asp)

---

### 5. Abhängigkeiten installieren

Falls eine `requirements.txt` vorhanden ist, installiere alle benötigten Pakete mit:

```bash
pip install -r requirements.txt
```

---

### 6. Anwendung starten

Starte die Anwendung wie in der jeweiligen Projektbeschreibung angegeben, z.B.:

```bash
streamlit run
