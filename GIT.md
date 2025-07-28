Clone ein Repo auf deinen Rechner oder Server:

`git clone git@github.com:shadowframe/REPONAME.git`

Wechsle in das Verzeichnis:

`cd REPONAME`

Erstelle eine Virtuelle Python Umgebung und aktiviere sie

Wenn du Windows nutzt beachte unbedingt, dass die Befehle anders lauten als auf MacOS und Linux, du findetst die Windows Befehle auf folgender Seite:

https://www.w3schools.com/python/python_virtualenv.asp

`python -m venv .venv` # Auf Windows und Linux gleich

`source .venv/bin/activate`

`.venv\Scripts\activate` # für windows Backslash statt Slash und ohne "source"

# nur wenn notwendig, vor Ausführung lieber googeln 
git config --global pull. rebase true