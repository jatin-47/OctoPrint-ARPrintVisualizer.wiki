Welcome to the OctoPrint-ARPrintVisualizer wiki!

Octoprint is a Flask based server and Knockoutjs based interactive UI.
Plugins extend the functionality of the core octoprint software. So, whatever we do in a plugin is injected into the existing core of octoprint.

The main components are:
1. The **init.py** file where all the backend stuff is done with mixins and config.yaml files, we kind of get data and use core features to implement the **backend**.
2. The **templates** are the HTML page blueprints where **data** from backend and js files is injected.
3. The js files are based on the **knockoutjs** library which is based on **ViewModels**. We make our own ViewModels and also inherit the core existing ViewModels to make the **UI** for the plugin.


Some key points:
1. Mixins are some inbuilt core plugins which we use to build new plugins.
2. Templates are binded with ViewModels defined in Knockoutjs files.
2. There are some inbuilt ViewModels too, which we can inject into our own new ViewModels.
3. By default, the new template uses custom bindings (ViewModel) 