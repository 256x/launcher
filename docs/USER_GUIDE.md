# Literal Launcher - User Guide

## Home Screen

The home screen shows your clock, date, and battery level in the center. A `+` is appended to the battery level while charging (e.g. `85%+`).

Around the edges are six invisible tap zones — top/middle/bottom on each side. Each can be assigned to an app.

### Tapping

| Target | Single Tap | Long Press |
|---|---|---|
| Side slot (6 zones) | Launch assigned app | Assign app to slot |
| Clock | Launch assigned app | Assign app to slot |
| Date | Launch assigned app | Assign app to slot |
| Battery | Launch assigned app | Assign app to slot |
| Double-tap anywhere | Launch assigned app | Assign app to slot |
| Bottom center | Expand notifications | — |

### Swipe Up

Swipe up from anywhere on the home screen to open the app list.

---

## App List

A text-only alphabetical list of your installed apps.

- **Tap**: Launch the app and return to home
- **Long press**: Open the app menu
- **Tap outside the list**: Return to home
- **Settings gear (top right)**: Open settings

### App Menu (long press)

- **rename**: Change the display name shown in the list
- **send to chest**: Remove the app from the main list and place it in the Chest
- **send to warehouse**: Remove the app from the main list and store it in the Warehouse
- **app info**: Open system app settings

### Renaming Tips

Names are displayed in lowercase by default (change this in Settings → Display). Use prefixes to control sort order:

- `a_` prefix → floats to the top of the list
- `z_` prefix → sinks to the bottom

---

## The Chest

The Chest holds apps you rarely use — out of sight, but directly launchable.

Open the Chest by tapping the **chest** button at the bottom corner of the app list. It slides up as a bottom sheet covering about 75% of the screen. Tap outside the sheet, press Back, or tap **done** to close it.

- **Tap an app name**: Launch it directly
- **Unarchive icon**: Move the app back to the main list
- **Archive icon**: Send the app to the Warehouse

Unlike hidden apps in other launchers, Chest apps don't need to be "unhidden" before use. They're just one extra tap away.

---

## The Warehouse

The Warehouse is deep storage for apps you (almost) never open. Apps in the Warehouse are hidden from both the app list and the Chest.

Open it from **Settings → Warehouse**.

- **Tap an app name**: Launch it directly
- **Unarchive icon**: Move the app to the Chest

Apps assigned to a slot can still be launched from the home screen, even while in the Warehouse.

---

## Settings

Open settings by tapping the gear icon (top right of the app list).

### Appearance

- **Font**: Default / Serif / Mono / Scope
- **Scale**: Adjust overall UI size
- **Transparent bg**: Show wallpaper through the home screen

### Colors

- **Background**: Main screen and list background color
- **Text**: App names, clock, date, battery
- **Accent**: Chest title, buttons, highlights
- **Clock**: Clock, date, and battery display color (independent of Text)

### Display

Toggle visibility of **Clock**, **Date**, and **Battery** on the home screen.

- **Date case**: lowercase / UPPERCASE / Title Case for the day-of-week display

### Layout

- **Controls on left**: Moves the app list and Chest button to the right side for left-hand use
- **Lock slots**: Prevents accidental long-press slot reassignment
- **List spacing**: Adjusts the vertical gap between app names in the drawer (0-32dp)
- **App list case**: lowercase / UPPERCASE / Title Case for app names in the drawer

### Slots

Assign apps to all slots from a single screen — an alternative to long-pressing each zone individually.

---

*Fixed UI labels (buttons, menus) are always lowercase. Date and app list case are configurable in Settings.*
