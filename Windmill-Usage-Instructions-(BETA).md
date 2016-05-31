## Windmill Usage Instructions

To be able to use Windmill, the newest version of the Firefox Web Browser of the developer channel is required. You can get it here:

https://www.mozilla.org/en-US/firefox/channel/#developer

Using other versions of Firefox may cause issues where some features are not working correctly or where Windmill won't even start. The Firefox browser is required, because Windmill is based on XUL, XPCOM and some other Firefox-only APIs.

To start Windmill, you need to run Firefox using the ```-app```-Switch and set the path to the application.ini file of Windmill after it. (You can find it in the root directory of this git repository.)

Windmill doesn't create logfiles by itself (because it doesn't get the full output), so you need to redirect the output manually to a logfile if possible, e.g. using ```> winmdill.log```. (\*.log files are ignored from the repository)

If you want, you can create a batch file with the following content:

```batch
@echo off
"path/to/firefox.exe" -app "path/to/Windmill/application.ini" > windmill.log
```

and execute it each time to start Windmill.

After some loading time (because the stylesheets need to be generated - don't worry, this will only happen the first time and maybe after some patches) a configuration wizard will appear.

Because Windmill is still a beta version, it may happen that data gets lost, even though it did not happen until now. (With the exception of the configuration file, but this gets usually fixed before commits are pushed)

Windmill works currently only on Windows systems, there is currently no support for other operating system.

If any bugs occur, please report them using the issue tracker of this repository. We will try to fix them as fast as posible.

## Known bugs:

- The sidedeck ("second editor window" which also displays modules) doesn't work correctly for all modules. 
- There is a bug with the hover effect if you hover tabs over decks. ("editor windows") Sometimes, they don't disappear and will stay there.
- The port scanner has some false negatives: Some games will be marked as if the ports are closed, while in true they're open.
- Some functionality like moving or resizing the window doesn't work as you may expect them to work. Especially moving the window will cancel, if you move too fast.
- The selection tool of the image preview module may snap weirdly to edges
- Some icons may not match their meaning, because they're used as placeholders

### Logs and Bug reports

If bugs ocur, please report them including all (relevant) information (error messages, logfiles etc.) using the issue tracker. Inside the navigation, there is an icon showing a console. If you click it, the log will be displayed. Some helpful errors will be displayed there, but sometimes some more information will be logged, which will only be logged in the logfile. (Which was mentioned above) 

If an error occurs, the console icon flashes red and the logged error is highlighted inside the log view. Sometimes, errors will be hidden. This is the case, if an error is *expected* and therefore catched, but sometimes they show real errors. To display or hide them, you can click onto the eye icon. (They often occur in dialogs and in the "Host Game" tab)

### StartupCache

Currentyl, you need to manually disable the startup cache of Windmill, so updates to JavaScript modules can be reloaded each time you start Windmill. To clear the startup cache, you need to delete the following file, if it exists: 

```
C:/Users/[Username]/AppData/Local/Windmill/windmill/Profiles/[profile name]/startupCache/startupCache.4.little
```

After that (and even if there is no file), it is recommended to create an empty file with the same name "startupCache.4.little" and set it read-only. This way, the file will not be created and you don't have to bother clearing the cache each patch.

**Warning:** It may happens that Firefox creates a new profile. This may also happen without noticing it. In this case, you need to manually disbale the startup cache again.