### What are extensions?
*An extension is an add-on for LockWidgets. It allows developers to display custom views in the style of an iOS Widget. An extension uses a plist file that specifies information about your extension so LockWidgets can easily determine and display information about your extension to the user.*

### Setup required for extensions
To make LockWidgets recognise your extension, you need a few things. 
- First, you must create the following directory in the root of your project: ``layout/Library/Application Support/LockWidgets/Extensions/``
- Inside of this directory you can create a folder called ``yourExtensionName`` and a plist file with the same name.
- Inside the ``yourExtensionName`` folder you can place your **icon.png, this must be 30x30 for the best results.**

### Extension plist file
The extension plist file tells LockWidgets vital information about your extension (i.e. the class to use, the display name, the specifier, etc.)

An example of an extension plist file would look like this:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>specifier</key>
    <string>com.neinzedd9.notepad</string>
    <key>mainClass</key>
    <string>NZ9NotepadViewController</string>
    <key>iconPath</key>
    <string>notepad/icon.png</string>
    <key>displayName</key>
    <string>Notepad</string>
</dict>
</plist>
```
> Plist example from [Notepad by Blake Boxberger](https://repo.dynastic.co/package/notepad)