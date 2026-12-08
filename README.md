# girék

Your private remote workspace, in a Windows desktop app.

[Download girék for Windows](https://github.com/vslgeneration/girek/releases/latest/download/Girek-Windows.zip)

Extract the ZIP, then run **Install girek.cmd** to create a desktop shortcut, or open **girek.exe** directly. Windows 10/11 x64 and Microsoft Edge WebView2 Runtime are required.

Connect both devices to your own Tailscale account. Add the private HTTPS address of your configured girék host once, then choose your PC to connect. Your host remains responsible for screen capture and remote input; this package is the Windows viewer.

On iPhone, use the host’s private HTTPS address in Safari. Add it to the Home Screen for an app-like, edge-to-edge workspace.

## Updates

The Windows viewer checks GitHub Releases at startup. New executables must match the signed release manifest and checksum. Updates install from the computers screen, preserve local settings, and roll back if the new window cannot start. Active remote sessions delay installation.

The host component is deployed separately; a viewer update never silently stops a running host. Release packages contain no private device addresses, pairing keys, or account credentials.

This is preview software. Hardware, network conditions, browser restrictions, and game anti-cheat software can affect remote input and streaming. Windows Authenticode signing is not yet provided. Third-party notices are included in the ZIP.
