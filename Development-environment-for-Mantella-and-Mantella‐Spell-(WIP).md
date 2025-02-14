This guide will teach how to setup an environment to develop for Mantella and Mantella-Spell. There are certainly other ways to do it, other tools or procedures, but this one works quite well for me.

# Tools used
## Mandatory
- [Python version `3.11`](https://www.python.org/downloads/release/python-3116/) I am using `v3.11.6`but other subversions of `v3.11` should work as well
- [Visual Studio Code (VSCode)](https://code.visualstudio.com/) as a code editor for both Python and Papyrus
- CreationKit (installed via Steam)
## Optional
- Git - while not required to just make it run, it is needed if you want to commit your changes to Mantella
- [Spriggit](https://github.com/Mutagen-Modding/Spriggit) - A tool that is able to turn a `.esp / .esl` into text files and back again, allowing it to be handled by a VCS like Git. Required if commiting changes to `Mantella.esp`

# Setup
## Python
If Python isn't already installed, download the version for your system from the link above (most likely Windows 64-bit). Run the installer and when it asks if Python should be added to the PATH, do so.

## Visual Studio Code
Download from the link above and install. Start and choose your theme. 
On the toolbar on the left, click on the Extension tab. VSCode can be extended with extensions that are able to provide lots of new functionalities.
Required Extensions:
- _Python_ by Microsoft (This should also install _PythonDebugger_ and _Pylance_)
- Papyrus by Joel Day
  - This also requires an update of the included Papyrus script compiler [Pyro](https://github.com/fireundubh/pyro)

![grafik](https://github.com/user-attachments/assets/71b64a8e-1241-4b1b-b260-40e2c9d5e6c5)

# Mantella
## Setup for Mantella
1. Clone the [Mantella Repo](https://github.com/art-from-the-machine/Mantella) via Git or download its source code and unzip its content into a folder.
2. In VSCode, go to _File_ -> _Open Folder..._ and in the dialog navigate to the folder you created in 1. Press _Select Folder_.
3. You will be asked if you trust the authors of this project, click yes.
4. At this pint it should look similar to this:
![grafik](https://github.com/user-attachments/assets/3475d243-a180-40a3-857d-9ac595db31ca)
5. Next we need to install the required python packages. In the top menu click on _Terminal_ -> _New Terminal_
6. The new terminal opens up in the bottom.
7. Switch the terminal from _PowerShell_ to _Command Prompt_
![grafik](https://github.com/user-attachments/assets/17dc7978-ddab-4437-8665-23baafdadabf)
8. This is the point where you now enter/copy the installation commands from Mantella's github page into the terminal. The commands are:
   1. `py -3.11 -m venv MantellaEnv` (confirm with Enter) -> creates a virtual environment (venv) called `MantellaEnv` inside the folder. In Python a virtual environment creates a separate working space for your project and packages inside it don't interfere with other projects. Visual studio will most likely ask you in the bottom right corner if you want to use this venv, confirm with yes.
   2. `.\MantellaEnv\Scripts\Activate` (confirm with Enter) -> Activates the venv `MantellaEnv`.
   3. `pip install -r requirements.txt` (confirm with Enter) -> pip will install all required python packages listed in the `requirements.txt`
9. Everything is set up now. To run Mantella directly from VSCode, either open the `main.py` in the top folder and press F5 to run it (select _Python_/_Python debugger_ in the top command palette when it pops up), or create a dedicated `launch.json` for the `main.py`

## Activate Python type checking
Using type hints and letting PyLance do type checking for you is a great way to find bugs early.
1. Activate the basic Python type checking by opening the settings of VSCode (Either Gear button in lower left corner or `Crtl + ,`).
2. In the settings search for `python.analysis.typeCheckingMode`
3. Change the setting from `off` to at least `basic`