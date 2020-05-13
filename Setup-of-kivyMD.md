2020 05 13

A big part of this project is to get from scratch (no python installation or IDE or MS Visual Studio) to getting apps out for desktop or mobile.

For a start I'll follow this video: https://www.youtube.com/watch?v=kRWtSkIYPFI&list=PLy5hjmUzdc0nMkzhphsqgPCX62NFhkell&index=1

Which specifies I need python3.  But not python 3.8 (yet) (use kivy==2.0.0rc1 with python3.8
or switch to python 3.7) - from Discord user

I installed Git first (as I am going to document this on Github).  Next I'll download Python 3.7, cause well I heard 3.8 doesn't work.  Specifically python 3.7.7 (released 10 March 2020)

While installing Python I don't want to select my Windows partition as I might want to reinstall it at a point, and it's SSD and only has 88gb left, so I'm trying to use it sparingly.

Default install path is: :\Users\user\AppData\Local\Programs\Python\Python37, but I'm going with E:\Python37, and I'm ticking "add python to environment variables" which was unticked.

Next I have to clone the kivyMD repo, which is here: https://github.com/HeaTTheatR/KivyMD/  however, the folder I'm in currently is already this git project, so I'll try to clone in somewhere else.

After cloning I ran into this error (while trying to follow the instructions on the video):
`[CRITICAL] [Window      ] Unable to find any valuable Window provider. Please enable debug logging (e.g. add -d if running from the command line, or change the log level in the config) and re-run your app to identify potential causes`
`sdl2 - ImportError: DLL load failed: The specified module could not be found.`
  `File "E:\Python37\lib\site-packages\kivy-2.0.0rc2-py3.7-win-amd64.egg\kivy\core\__init__.py", line 62, in core_select_lib`
    `fromlist=[modulename], level=0)`
  `File "E:\Python37\lib\site-packages\kivy-2.0.0rc2-py3.7-win-amd64.egg\kivy\core\window\window_sdl2.py", line 27, in <module>`
    `from kivy.core.window._window_sdl2 import _WindowSDL2Storage`

I haven't been able to get this working, but have been encouraged to try to see if other code works. (other than the kitchen_sink app)

I noticed from the YT vid that he uses pycharm, which I had some issues with before but I'll document how to fix that.

To get pycharm to support syntax highlighting for .kv files you can get a .jar file from here: https://github.com/Zen-CODE/kivybits/tree/master/IDE

Rerunning:
pip install kivy
pip install docutils pygments pypiwin32 kivy.deps.sdl2
pip install kivy.deps.glew

got the stuff error to go away, and the kitchensink app to work.  (Not sure why all those were not installed as dependencies, but there we go)












