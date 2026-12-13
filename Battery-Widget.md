# Battery widget

New in 1.5.0. A Home widget that shows how much battery is left, how long it should last, and what uses it. After mdgalati's widget and code, [issue 14](https://github.com/lara-2-ko/aleph.koplugin/issues/14). Thank you!

**Customize Home → + Add widget → Device → Battery.** Sizes S, M and L.

<img src="https://raw.githubusercontent.com/lara-2-ko/aleph.koplugin/main/screenshots/home-battery-bookshelf-games.png" alt="The Battery widget on Home" width="280">

## The tile
- The **battery percent**, with a battery icon.
- **Time left** at your usual pace, or **Charging**. For the first hours it says **Learning your usage…**.
- What drains it most, or your reading pace (for example **Reading: 1.2%/h**).
- A tall tile adds bars for **since the last charge**: Reading, Home and menus, Games and Asleep, with what costs extra.

**Tap the widget** for the details page. The gesture **Aleph: battery details** (in KOReader's gesture settings) opens it too.

## The details page
- **Now**: the percent and the time left.
- **Since the last charge**: how much went to reading, Home and menus, each game and sleep, with the hours each took.
- **How fast it drops (last 7 days)**: percent an hour while reading, on Home, asleep, and percent a day.
- **What costs extra (awake, on against off)**: how much faster the battery drops with **Wi-Fi**, **Bluetooth** and the **front light** (above 50%) on. KOReader cannot tell what uses power, so Aleph compares the times with each one on and off. Each needs half an hour with it and half an hour without it; until then its row says **not enough data yet** with the hours so far.

## How it works
- Aleph writes a line to its battery log every 5 minutes, and when the e-reader sleeps, wakes, starts or stops charging, turns Wi-Fi on or off, or opens or closes a game.
- It logs **only while the Battery widget is on Home**: remove the widget and the logging stops.
- The log is `aleph_battery_log.txt` in KOReader's settings folder. It is trimmed by itself, and stays on the e-reader.
- If you already use mdgalati's battery log patch, Aleph reads that patch's log and writes nothing of its own.

## Bluetooth
KOReader does not say whether Bluetooth is on, so Aleph asks a plugin that knows:

- **Kobo:** with the **kobo.koplugin** plugin (by ogkevin).
- **Kindle:** with the **HID Passthrough** plugin ("BT Manager - HID Passthrough"), Bluetooth counts as on while its page turner service runs.

Without one of them, Bluetooth always counts as off.

## For plugin authors
Another plugin can add a column to the log, and a section to the details page:

```lua
local ok, Battery = pcall(require, "aleph_battery")
if ok and Battery.addColumn then
    Battery.addColumn("myplugin", "My plugin", function()
        return is_on and "on" or "off"   -- a short value, or nil
    end)
end
-- Battery.changed()           -- a value changed: write a line now
-- Battery.removeColumn("myplugin")
```

Ids may use letters, digits and `_` (up to 16); values letters, digits, `_` and `-` (up to 24). The value is asked at every line. The details page then shows, for each value, how fast the battery drops and for how many hours.
