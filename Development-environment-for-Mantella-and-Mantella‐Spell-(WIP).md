This guide will teach how to setup an environment to develop for Mantella and Mantella-Spell. There are certainly other ways to do it, other tools or procedures, but this one works quite well for me.

# Tools used
## Mandatory
- [Python version `3.11`](https://www.python.org/downloads/release/python-3116/) I am using `v3.11.6`but other subversions of `v3.11` should work as well
- [Visual Studio Code (VSCode)](https://code.visualstudio.com/) as a code editor for both Python and Papyrus
- CreationKit
## Optional
- Git - while not required to just make it run, it is needed if you want to commit your changes to Mantella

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
