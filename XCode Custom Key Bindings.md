http://stackoverflow.com/questions/27006557/adding-custom-key-bindings-to-xcode

* Close Xcode
* Open the file /Applications/Xcode.app/Contents/Frameworks/IDEKit.framework/Resources/IDETextKeyBindingSet.plist with sudo privileges
* Add your custom commands, save and then start Xcode.
* Set key bindings in Xcode preferences

Example:
```
        <key>_Custom_Commands</key>
        <dict>
                <key>Insert New Line Below</key>
                <string>moveToEndOfLine:, insertNewline:</string>
                <key>Insert New Line Above</key>
                <string>moveUp:, moveToEndOfLine:, insertNewline:</string>
                <key>Duplicate Current Line</key>
                <string>selectLine:, copy:, moveToEndOfLine:, insertNewline:, paste:, deleteBackward:</string>
                <key>Delete Current Line</key>
                <string>selectLine:, delete:</string>
                <key>Cut Current Line</key>
                <string>selectLine:, cut:</string>
                <key>Copy Current Line</key>
                <string>selectLine:, copy:</string>
        </dict>
```