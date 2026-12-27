# Android ADB QoL

[Português do Brasil](README.pt-BR.md)

These guides help an AI agent inspect an Android device, propose changes and verify the result. You choose the scope and approve changes. The guides contain no background service or automatic installer.

## Start with a read-only review

Use a device you manage and a trusted computer with [Android Platform Tools](https://developer.android.com/tools/releases/platform-tools). Authorize USB debugging only for that computer. The basic workflow needs ADB and works without root.

Give the agent the [app drawer guide](app-drawer/README.md) and a request such as this one.

> Review my app drawer and home screen. Keep my widgets in place. Ask about my preferences and show me a proposal before making any changes.

Keep the [report](app-drawer/RELATORIO.md) and screenshots private. Use the [checklist](app-drawer/CHECKLIST.md) to verify the outcome. If the screen differs from the guide, stop gestures and review the [recovery steps](app-drawer/ADB.md).

The optional [energy review](app-drawer/ENERGIA.md) examines background activity without changing policies or freezing apps. Detailed operating guides are in Portuguese.
