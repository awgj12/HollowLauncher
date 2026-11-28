# Hollow Launcher

An Android launcher mixing iOS and One UI ideas with a minimal text mode inspired by
[VOID](https://github.com/Hes01/app-void). Written from scratch. Android 8.0+. No libraries, no internet access.

## Features
- **Two home styles:** icons (dock, folders, clock) or Void (text, suggestions, search)
- App drawer with a tall One UI-style header, and an App Library grouped by category
- Search with aliases, `.all` and `.void` commands, optional auto-open
- Suggestions based on how often and at what time you open apps (stored only on the phone)
- Customise theme, accent, background, font, clock, icon shape and size, grid, dock, glass, corners and gestures
- Hide, rename, settings backup and restore through the clipboard

## Controls (defaults)
| Action | Result |
|---|---|
| Swipe up | Drawer (search in Void mode) |
| Swipe down | Notifications |
| Swipe left | App Library |
| Swipe right | Search |
| Tap empty space (Void) | Search |
| Hold empty space, or type `.void` | Settings |
| Hold an app | Home, dock, folder, alias, hide, info, uninstall |

Back or the Home button returns to the home screen.

## Get the APK
1. Create a repository on github.com and upload these files, keeping the folders.
2. Check that `.github/workflows/build.yml` is there. Hidden folders are often skipped by upload;
   if so, use **Add file > Create new file**, type that path as the name and paste the contents.
3. Open the **Actions** tab, then **Build APK**. Run it if it has not started.
4. When it is green, open the run and download **hollow-apk**. Unzip it.
5. Install the APK on your phone (allow installs from that source), then pick Hollow as the Home app.

These are debug builds. A new build may be signed with a different key, so you may need to uninstall
the old one first. Copy a settings backup before doing that.

## Not included yet
Widgets, drag-and-drop arranging, multiple home pages, third-party icon packs, notification badges,
work-profile apps and real background blur.
