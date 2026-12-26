# People-Playground-Wayland-Port
Adds native wayland support to People Playground's native linux build
[README.md](https://github.com/user-attachments/files/36876051/README.md)
# People Playground: Native Wayland Mod (Linux)

This mod makes the Linux version of People Playground run natively on Wayland.

Normally the game only knows how to talk to X11. On a Wayland desktop (KDE Plasma,
GNOME, Sway, Hyprland and others) it then runs through a compatibility layer called
XWayland. With this mod the game opens a real Wayland window and draws with Vulkan
directly, with nothing in between.

You don't need to edit any game files yourself. The installer does everything, and
you can undo it at any time.


## Before you start

Check these three things:

1. **You're on Linux with a Wayland desktop.**
   Not sure? Open a terminal and run `echo $XDG_SESSION_TYPE`.
   If it prints `wayland`, you're good.

2. **The game runs as the Linux version, not through Proton.**
   In Steam, right-click People Playground → Properties → Compatibility.
   Make sure "Force the use of a specific Steam Play compatibility tool"
   is **unticked**.

3. **The game has been started at least once** and is fully downloaded.


## How to install

1. **Close the game** if it's running.

2. **Extract the download.** Right-click `pp-wayland-port.tar.gz` and choose
   "Extract Here", or in a terminal:

   ```
   tar xf pp-wayland-port.tar.gz
   ```

3. **Open a terminal in the extracted folder:**

   ```
   cd pp-wayland-port
   ```

4. **Run the installer:**

   ```
   ./install.sh
   ```

   It finds the game in your Steam library by itself. If it can't (for example
   because the game is installed somewhere unusual), give it the game folder:

   ```
   ./install.sh "/path/to/steamapps/common/People Playground"
   ```

   You can find that folder in Steam: right-click the game → Manage →
   Browse local files.

5. **Start the game from Steam** the way you normally do. That's it.

The installer says "Done" when it's finished. If anything is wrong, it tells you
what and changes nothing.


## Did it work?

Start the game, then run this in a terminal:

```
grep ppwayland ~/.config/unity3d/"Studio Minus/People Playground"/Player.log | head -5
```

If you see a line saying **"native Wayland video driver initialised (no X11)"**,
the mod is working.

If nothing shows up, the game started the normal X11 way. See
"Something's wrong" below.


## After a game update

When Steam updates the game, or you use "Verify integrity of game files", Steam
puts the original game files back and the mod is switched off.

To switch it back on, run `./install.sh` again.


## How to uninstall

From the extracted folder:

```
./uninstall.sh
```

This puts the game back exactly as it was. You can also run
`"<game folder>/wayland.sh" disable` to switch the mod off but leave its files in
place.


## Settings (optional)

After installing, there's a file called `wayland.conf` in the game folder. Open it
with any text editor.

| Setting | What it does |
|---|---|
| `PRESENT_MODE=immediate` | **Default.** Lowest input delay. On KDE with "Allow tearing in fullscreen" turned on, you may see slight screen tearing. |
| `PRESENT_MODE=mailbox` | No tearing, still low delay. |
| `PRESENT_MODE=fifo` | Classic vsync. Smoothest picture, highest delay. |
| `DISABLE=1` | Turns the mod off and runs the game the normal X11 way. Handy for comparing the two. Set it back to `0` to turn the mod on again. |

Changes take effect the next time you start the game.


## Something's wrong

**The installer says "not the native Linux build".**
Steam is running the game through Proton. Turn that off (see "Before you start",
step 2), let Steam download the Linux version, then run the installer again.

**The installer says "unsupported engine version" or "UnityPlayer_s.debug missing".**
Use "Verify integrity of game files" in Steam first. If it still fails, the game
has been updated to a version this mod doesn't support yet.

**The installer says libraries are missing.**
Install `libwayland-client` and `libxkbcommon` with your distro's package manager.
They're installed on almost every Wayland desktop already.

**The game won't go fullscreen on KDE.**
Check System Settings → Window Management → Window Rules for a rule that blocks
fullscreen. The mod uses the window name `people-playground`, so rules aimed at
Proton games (`steam_app_...`) shouldn't catch it.

**The game crashes or freezes.**
Run `"<game folder>/wayland.sh" disable` to go back to normal. If you want to
report the problem, include the file
`~/.config/unity3d/Studio Minus/People Playground/Player.log`.

**You added `SDL_VIDEODRIVER=wayland` to the game's launch options.**
Remove it. It doesn't work with this game, and the mod doesn't need it.


## Good to know

- **Steam's overlay (Shift+Tab)** probably won't respond to keyboard and mouse
  while the mod is on. That's a limitation of the overlay, not something the mod
  can fix.
- **Only this game is affected.** Nothing on your system is changed outside the
  game's own folder.
- **Your saves and settings are untouched.**
- **This mod contains no game files.** It only adds its own small files next to
  the game.


## For the curious: how it works

The game is made with Unity 2020.3, which has a copy of the SDL library built
into it. That copy only knows X11.

The mod is a small library (`libppwayland.so`) that loads alongside the game. It:

- swaps that built-in X11 window code for its own Wayland code (window, keyboard,
  mouse, cursor, displays)
- points Unity's Vulkan renderer at the Wayland window
- runs as a tiny Vulkan layer that turns on Wayland support and picks the
  low-delay display mode

To do this safely, it reads the debug symbols Steam ships with the game
(`UnityPlayer_s.debug`). It checks that they match the game exactly before
changing anything. If they don't match, it does nothing and the game runs normally.

The full source code is in `wayland-port/src/`. To rebuild it yourself, run
`wayland-port/build.sh` (you need gcc, wayland-scanner, wayland-protocols and the
Vulkan headers).
