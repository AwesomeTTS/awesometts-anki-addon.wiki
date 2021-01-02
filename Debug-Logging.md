AwesomeTTS has a debug logging feature which can help troubleshoot tricky issues. It's a developer option but can also be used by advanced users.

# Windows
1. Open command line by clicking start menu, and typing 'cmd'. Choose **Command Prompt**.
2. type **cd c:/Program Files/Anki**
3. type **set AWESOMETTS_DEBUG_LOGGING=file**
4. type **set AWESOMETTS_DEBUG_FILE=%TEMP%\awesometts.log**
4. type **anki**
5. Use AwesomeTTS and attempt to exercise the feature which is problematic / experiencing bugs.
6. Close Anki.
7. Open Windows Explorer, enter **%TEMP%** in the address bar. You should see a file named **awesometts.log**. Paste the contents of the file when requested in an issue.

# Mac
