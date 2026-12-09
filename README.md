# Girék

Your private remote workspace, in a Windows desktop app.

[Download Girék for Windows](https://github.com/vslgeneration/girek/releases/latest/download/Girek-Windows.zip)

Extract the ZIP, then run **Install girek.cmd** to create a desktop shortcut, or open **girek.exe** directly. Windows 10/11 x64 and Microsoft Edge WebView2 Runtime are required.

Give each PC a name on first launch. Every Windows installation can host and connect. Computers signed in to the same Tailscale owner account appear automatically; choose a ready PC to open its workspace. iPhones are viewers and do not appear as Windows hosts.

Girék prepares Tailscale and screen capture automatically. If necessary, complete the first Tailscale account sign-in and approve the one-time Windows setup prompt. Tailscale must stay connected on both devices, but its window can stay closed. Girék prefers the private IPv6 device route and falls back to IPv4 if that route cannot connect, while retaining the original HTTPS address and certificate verification. HTTPS Serve may require enabling HTTPS in your tailnet; Funnel is not required.

Hover **Quick access** in the tray menu to choose a ready PC and connect directly. **Open Girék** restores the main window. Closing the window keeps Girék and its host in the system tray. Use **Quit Girék** from its tray icon to stop both. The host PC must remain awake and unlocked. A lime border marks a live remote session on the captured monitor. Drag or click the floating **Girék** button to disconnect, toggle fullscreen, or open **Display & quality**. Open **Display & quality** during a session to choose **Fit to my screen**, which shows the complete desktop at your display size without cropping or borders. Different aspect ratios stretch; **Keep proportions** preserves the original aspect ratio. You can also choose stream resolution, fullscreen, and the **Maximum quality** preset (60 FPS target, 80 Mbps). Streaming resolution does not change the physical monitor settings. Windows Graphics Capture is preferred when available, with DirectX and GDI fallbacks.

On iPhone, use the host’s private HTTPS address in Safari. Add it to the Home Screen for an app-like, edge-to-edge workspace. Slide one finger to move the visible pointer, tap to click at its position, hold then slide to drag, and pinch to zoom. The keyboard button opens direct typing into the selected PC field.

## Messages and calls

Choose **Messages & calls** in the Windows app or browser workspace. Select a PC to send messages or start a **Voice call**; the recipient chooses **Accept** or **Decline**. Allow microphone access for calls. Windows keeps Messages available while Girék runs in the tray, including during screen sharing. Keep the iPhone page open to receive calls; background push calling is not provided. Update both PCs first.

The destination PC stores the latest 1,000 messages in a file encrypted with Windows DPAPI. Each paired browser sees its own conversation, and the destination PC sees its inbox. The destination PC must be running for new messages. Voice uses the private Tailscale connection and is not recorded by Girék.

## Updates

The Windows app checks GitHub Releases at startup. New executables must match the signed release manifest and checksum. Updates install automatically from the computers screen, preserve local settings, and roll back if the new window cannot start. Active outgoing sessions and voice calls delay desktop installation.

The host is included and updated with the desktop app. A busy host waits for its current incoming session to end before replacing the host executable. Release packages contain no private device addresses, pairing keys, or account credentials.

This is preview software. Hardware, network conditions, browser restrictions, and game anti-cheat software can affect remote input and streaming. Windows Authenticode signing is not yet provided. Third-party notices are included in the ZIP.
