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
### Configuring Python
Using type hints and letting PyLance do type checking for you is a great way to find bugs early.
1. Activate the basic Python type checking by opening the settings of VSCode (Either Gear button in lower left corner or `Crtl + ,`).
2. In the settings search for `python.analysis.typeCheckingMode`
3. Change the setting from `off` to at least `basic`

### Replacing Pyro in the Papyrus Extension
1. Go to [the latest Pyro release](https://github.com/fireundubh/pyro/releases/tag/1656807840) and download the `pyro-master-1656807840.zip`.
2. On your system, navigate to `C:\Users\{your windows username}\.vscode\extensions\joelday.papyrus-lang-vscode-3.2.0\pyro`. This is the location of the Papyrus VSCode extension.
3. Replace the content in the `pyro` folder with the content of the `pyro-master-1656807840.zip`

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
   1. `py -3.11 -m venv MantellaEnv` (confirm with Enter) -> creates a virtual environment (venv) called `MantellaEnv` inside the folder. In Python a virtual environment creates a separate working space for your project and packages inside it don't interfere with other projects. Visual studio will most likely ask you in the bottom right corner if you want to use this venv, confirm with yes. This can take a short moment.
   2. `.\MantellaEnv\Scripts\Activate` (confirm with Enter) -> Activates the venv `MantellaEnv`.
   3. `pip install -r requirements.txt` (confirm with Enter) -> pip will install all required python packages listed in the `requirements.txt`. This will take some time. The process is complete once you type into the terminal again.
9. Everything is set up now. To run Mantella directly from VSCode, either open the `main.py` in the top folder and press F5 to run it (select _Python_/_Python debugger_ in the top command palette when it pops up), or create a dedicated `launch.json` for the `main.py`

# Mantella-Spell
Setting up the development environment for Mantella-Spell is a little more involved. While not strictly required, I'm using Mod Organizer 2 for managing mods and I recommend it. I use it through the rest of the guide.

## Additional Requirements
On top of VSCode and the CreationKit we also need:
- The source scripts of [SKSE](https://skse.silverlock.org/). They are contained in the normal download, but a normal user does not extract them.
- SkyUI **AND** the [SkyUI SDK 5.1](https://github.com/schlangster/skyui/wiki)
- [UIExtensions](https://www.nexusmods.com/skyrimspecialedition/mods/17561) **AND** [BAE](https://www.nexusmods.com/fallout4/mods/78?tab=description) to unpack its scripts from it.
- The latest [SKSE_HTTP](https://github.com/Leidtier/SKSE_HTTP) plugin, download it from the _Releases_ section of the GitHub
- The latest [Mantella Launcher](https://github.com/art-from-the-machine/Mantella-SKSE-Launcher) plugin. Download it from the _Releases_ section of the GitHub. You need both the `MantellaLauncher.dll` and the `Source code.zip`.
- The rest of Mantella's mod dependencies.
- Additional helpful mods and tools:
   - SSEEdit
   - A crash logger.
   - [**More Informative Console**](https://www.nexusmods.com/skyrimspecialedition/mods/19250) to better inspect actors in the game

## Setup
1. Start out with creating a new instance in MO2 called _Skyrim Mantella Development_. I am developing on the latest version of Skyrim but older versions should work as well.
2. Install Mantella's mod requirements into this new profile. (Details below)
   ![grafik](https://github.com/user-attachments/assets/677b6a03-952d-41cd-8ae5-c7e1170957d5)
   - **SKSE**: Create a new empty mod called `SKSE64`. Open the downloaded zip file of SKSE. It contains a folder called `Data`. Copy the __contents__ of the `Data` folder into the folder of the new mod you just created. The mod folder should now contain a folder called `Scripts` that contains the `.pex` files and another folder called `Source` within that contains the corresponding `.psc` files.
   - **SkyUI SDK**: just as with SKSE above, create an empty mod and call it `SkyUI_5.1_SDK`. Open the SkyUI SDK `.zip/.7z` that you downloaded and copy the `Scripts` folder into the new mod.
   - **SkyUI**: Install like a normal mod.
   - **UIExtensions**: Install mod as usual. Use BAE (link above) to extract the `scripts` folder from the `UIExtensions.bsa`. The extracted `scripts` folder should be right next to the `UIExtensions.bsa` and `UIExtensions.esp` in the folder of the mod.
   - **SKSE_HTTP**: Install **SKSE_HTTP** like a normal mod.
   - **MantellaLauncher**: Download both the `MantellaLaucnher.dll` and the `Source code.zip` from the link above. Create a new empty mod called *MantellaLauncher*. Extract the `Scripts` folder from the `Source code.zip` to the new mod folder. Next to the `Scripts` folder create a new folder called `SKSE` that contain a folder called `Plugins` and copy the `MantellaLauncher.dll` into this `Plugins` folder.
   - **Address library**: Install Address library as a normal mod.
   
3. Clone the **Mantella-Spell** repository or download it's source code. Create a new empty mod called `MantellaSpellDev` in MO2. Copy the contents of the downloaded repository into the new mod without the `Spriggit_data` folder. Later you will not want to copy the `.vscode` folder or the `skyrimse.ppj` back and forth but keep them (you will need to edit with paths on your own system. See steps 6 and 7 below.)

   Note: While the new mod folder will be your working directory, I find it easier if this is not the folder managed by Git. Working with multiple branches seems easier if I just copy the content manually back and forth between this working directory and the different branch folders. But maybe you find another approach that is easier for you.
4. Position the *MantellaSpellDev* mod further up in your modlist so that the *SKSE_HTTP* and *MantellaLauncher* overwrite the contents of *MantellaSpellDev* (See picture above).
5. Start VSCode and go to _File_ -> _Open folder..._. Open the mod folder we created in step 3. Trust the authors.   
   ![grafik](https://github.com/user-attachments/assets/f94361c4-1cf3-4159-9e6e-a6b0bdfaf144)
6. Edit the `task.json` in the `.vscode` folder. Change the `gamePath` parameter to the folder that contains the `SkyrimSE.exe` of your development instance.
7. Edit the `skyrimse.ppj` in the main folder.
   - Change the value of the variable called `GameFolder` from `{Put the path to your Skyrim main folder here}` to the directory containing the `SkyrimSE.exe` of your development instance, just like in step 6.
   - Change the value of the variable called `ModsFolder` from `{Put the path to your mods folder in MO2 here}` to the `mods` directory of your MO2 instance. Press the _Show open folders menu..._ button in MO2 (see below) and select _Open Mods folder_. Copy the address of this folder into the variable. ![grafik](https://github.com/user-attachments/assets/8f2fd42c-7434-4dd0-bc45-e351552f3df4)
8. Save your changes to `task.json` and `skyrimse.ppj`. Thats it, you should be all set now.
9. Press `Crtl + Shift + B` to compile the `.psc` files of MantellaSpell to `.pex`