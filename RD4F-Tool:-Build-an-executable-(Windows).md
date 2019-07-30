## Compile on Windows 10 

1. **Install a LaTeX interpreter**, for example MiKTeX: 
https://miktex.org/download

2. **Install Python librairies 3.7.4** or higher: https://www.python.org/downloads/ with adding Python to PATH (see picture below)
<p align="center"><img src="https://zupimages.net/up/19/31/gu0q.png" width="500"></p>

3. **Install Python routines**. First in a Windows terminal upgrade pip tool :
> python -m pip install --upgrade pip

next install some libraries:
> python -m pip install numpy==1.16.4 pyparsing==2.4.0 matplotlib PyQt5 crossrefapi pyinstaller 

The commande 'pip freeze' could give you the list of installed packages. 
````
altgraph==0.16.1
certifi==2019.6.16
chardet==3.0.4
crossrefapi==1.3.0
cycler==0.10.0
future==0.17.1
idna==2.8
kiwisolver==1.1.0
matplotlib==3.1.1
numpy==1.16.4
pefile==2019.4.18
PyInstaller==3.5
pyparsing==2.4.0
PyQt5==5.13.0
PyQt5-sip==4.19.18
python-dateutil==2.8.0
pywin32-ctypes==0.2.0
requests==2.22.0
six==1.12.0
urllib3==1.25.3
````

4. **Clone the RD4F-Tool GIT respository** with GitHub Desktop (or Git for Windows)

5. **Excute** the main.py script in a terminal opened in the "src" directory of the respository:
> python main.py

Some tex packages (e.g. type1cm and zhmetrics) could be required by MikTeX during the first loading, just accept (it could take a while...). 

6. **Compile** from the "src" directory:
> pyinstaller main.py --exclude-module PyQt4 --onefile --noconsole 

You should have a "main.exe" executable in the new "dist" folder. Copy the "ressources folder" in the "dist" folder and enjoy.
If the "Failed to execute script" error occurs during execution of the main application, you can try to use --onedir (instead of --onefile) option or/and without --noconsole option.

7. (optionnal) **Make an installer** (e.g. with Inno Setup http://www.jrsoftware.org/isdl.php)



