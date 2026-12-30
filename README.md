# SVIDIA VMS update channel

The auto-update feed and installer downloads for **SVIDIA VMS**.

**Current version: 9.1.26.346** — [download the installer](https://github.com/SVIDIA/vms_update/releases/latest)

An installed copy checks this channel by itself and applies an update overnight (between 01:00 and
05:00 local time), so there is normally nothing to do here. The download above is for a first
install, or for putting VMS on a machine that has no internet access. You can also check on demand
with the update button in the VMS toolbar, which reports the current update status.

One installer, `vms-setup.msi`, covers both ways of installing: **for everyone on this computer**
(needs administrator rights) or **just for me** (no admin rights needed). The installer asks which
you want; updates then follow whichever you chose.

---

## What's new

### 9.1.26.346 — 30 December 2026

**Several NVRs with one public name.** VCore8 NVRs can share one public name (*name*.svidia.net), each with
its own port. At the first secure connection, VMS now looks up the NVR by its name and port, so another NVR
with the same name no longer causes a warning about a wrong NVR.

**Fixed:** in the *New Enrollment Code* window, the names of the chosen NVR and user were dark on a dark
background and hard to read.

**Fixed:** while events of an NVR in another time zone were played, the time in the text shown with an event
could be wrong by hours.

### 9.1.26.345 — 28 December 2026

**See whose clock a time comes from.** In playback and on live pictures, **S** now stands before the NVR's
time and **L** before the time of your computer.

- **On the timeline:** you see the NVR's time (**S**). If you play cameras of several NVRs whose clocks
  differ, for example in different time zones, you see your computer's time (**L**), so that events from all
  of them line up. Hover over a camera's line to see both times.
- **Exports stay as they were:** exported videos and pictures, and their file names, have no mark.

**Fixed:** with an NVR in another time zone, live pictures showed your computer's time instead of the NVR's,
and the quick picture you get by dragging along the timeline with the right mouse button could be from
another hour.

### 9.1.26.344 — 28 December 2026

**A new, secure login for VCore8 NVRs.** VMS and the NVR now encrypt the whole connection, and VMS checks
that it is talking to the right NVR. For this, every user chooses a new password once for each NVR, with a
code from the NVR's administrator.

- **If you use an NVR:** when it supports the new login, VMS tells you after connecting that you need a new
  password. Enter the code and choose your password, or press *Not Now* and go on working as before; VMS asks
  again the next time you start it. You can also do it later: right-click the NVR in the tree, choose *Edit
  Connection* and press *New password with a code...*.
- **If you manage an NVR:** make the codes on the *Enrollment* page of the NVR's web configuration. Each code
  is for one user, works once and is valid for 7 days. Once you use the new login yourself, you can also
  right-click a user on the *Users* tab of *NVR Configuration* and choose *New Code*.
- **Before you change over:** with a new password, your user name on that NVR works only with programs that
  know the new login. SVIDIA Camera Manager knows it from version 1.26.12.104 on. Older versions of VMS and
  Camera Manager, and the mobile apps, do not know it yet. If you need one of them with the same user name,
  choose *Not Now* for the time being.
- **Is it secure?** Hover over the NVR in the tree: *Security* shows *Secure* or *Old login, not secure*. If a
  different NVR ever answers at the address of a secure one, VMS sends it nothing and asks you first.

The NVR needs VCore8 version 8.0.2681 or later. Other NVRs work as before; once a day, connecting to
one of them can take about 3 seconds longer.

The old login will be switched off in a later version of VCore8. Until then, users without a new password can
log in as before.

### 9.1.26.343 — 26 December 2026

**Open a camera's own web page from VMS.** Some settings of a camera can only be changed on its own web
page. VMS can now open that page through a VCore8 NVR, so it also works when only the NVR can reach the
camera, for example when you are in another office. Right-click the camera in the tree and choose *Open
camera web page*, or use the button with the same name on the *Camera* tab of *NVR Configuration*.

- **Switch it on first.** It is off until an administrator turns on *Allow supervisors to open camera web
  pages* on the *Preferences* page of the NVR's web configuration.
- **Automatic login.** On most cameras VMS logs in for you with the login stored on the NVR. If the camera
  does not accept it, VMS tells you and does not try it again in that window, because many cameras block
  further logins after a few wrong ones.
- **After a change.** If you change the camera's password or its video streams there, the NVR needs the same
  change, or it stops recording that camera. When VMS notices this, it asks whether to open the camera source
  settings, so you can correct them right away.

You need to be logged on to the NVR as an administrator, and the NVR needs VCore8 version 8.0.2461 or
later. On other NVRs nothing changes.

The page is shown with the Microsoft Edge WebView2 Runtime. Windows 11 already has it; if it is missing on
your computer, VMS tells you where to get it.

### 9.1.26.342 — 22 December 2026

**Camera passwords are hidden.** The *Password* field in *Edit Camera Source Settings* (*NVR
Configuration*, *Camera* tab) no longer shows the camera's password on the screen. Press *Show* beside
the field to check it and *Hide* to cover it again. It is hidden every time you open the window.

**Uniview cameras: choose what the camera itself looks for.** Some Uniview cameras can detect people and
vehicles on their own. On a VCore8 NVR that supports it, press *Auto Detect* in the same window to choose
what the camera detects: people, vehicles, line crossing, an intrusion zone or people counting, as far as
the camera has them. The *Camera* tab shows what is switched on. After you save, it updates by itself as
soon as the camera has taken the new settings, and the result is listed in *Messages*. The NVR needs
VCore8 version 8.0.2199 or later for this; until it has it, nothing changes.

### 9.1.26.340 — 21 December 2026

**Let the NVR find your cameras.** A VCore8 NVR can now search its own network for cameras, and VMS lets
you add the ones it finds. Right-click the NVR in the tree and choose *Add Cameras*, or open the new *Add
Cameras* tab in *NVR Configuration*. Press *Scan*, tick the cameras you want, or drag them onto the slots
you want them in, and press *Add cameras*. *Add Cameras* on an NVR group does the same for all its NVRs in
one window.

- **See what you are adding.** Each camera is listed with a picture from it once the NVR can log in to it,
  and the list tells you which cameras are new, already recorded, need a login, or have no password set yet.
- **Logins.** *Credentials…* holds the logins the NVR tries on the cameras it finds, in the order you
  choose. For a single camera, use *Retry login…*.
- **Other networks.** *Networks…* sets where the NVR looks, including subnets behind a router, and
  addresses it must never scan.
- **Nothing is replaced by surprise.** VMS asks before it uses a switched-off slot that still holds another
  camera, and shows how many channels the NVR's license has left.

You need to be logged on to the NVR as an administrator, and the NVR needs VCore8 version 8.0.2117 or
later. On other NVRs, *Add Cameras* still opens the list of switched-off cameras, as before.

### 9.1.26.338 — 13 December 2026

**Replaced licenses on (V6) NVRs.** When the license of an V6 NVR has been
replaced by a new one, for example after a hardware change or when channels were added, the old
license is no longer valid. VMS shows a *License revoked* message that names the old license and
the one that replaced it, adds it to *Messages*, and disconnects from that NVR. Install the
replacement license on the NVR, then right-click the NVR in the tree and choose *Reconnect*.

### 9.1.26.336 — 19 November 2026

**Fixed:** on computers where VMS is installed *just for me*, a black command window appeared on the
screen for a moment every 15 minutes. It was the VMS updater checking whether it was time to look for
an update. The updater now works without showing any window. You may see the window one last time
while this update installs.

Updates still arrive as before: overnight, or soon after you switch the computer on if it was off
overnight.

### 9.1.26.335 — 19 November 2026

**See who is connected to an NVR.** When you are logged on to an NVR as an administrator, hover over
the NVR in the tree to see how many users are connected to it and their user names. The NVR's *Info*
window (right-click the NVR, then *Info*) shows the same list and keeps it up to date while it is open.
This works with VCore8 NVRs and with older NVRs. On a VCore8 NVR, a user name that is logged on from
several computers at the same time is counted once.

**Security update:** a third-party library that VMS uses internally (MessagePack) has been updated to a
version without a known vulnerability. VMS did not use the affected part of it, so there is nothing you
need to do.

### 9.1.26.334 — 13 November 2026

**Fixed:** the arrows for moving a camera's ROI (the area chosen with *Set ROI*) moved it too far: one
click could shift a tall or wide ROI by up to a quarter of the whole picture. Each click now moves the
ROI by a quarter of its own width or height, and stops at the edge of the picture. This applies in both
live view and playback.

### 9.1.26.333 — 9 October 2026

**Add the Alarm Panel back in R-CAD.** *Add New Device* now lists the *Alarm Panel* under *System
Devices* whenever the NVR has none, for example after it was deleted, or on a new VCore8 install, which
starts without one. An NVR can have only one Alarm Panel, so the entry is hidden while one exists. A
VCore8 NVR needs an update that adds Alarm Panel support; until it has it, VMS tells you the NVR could
not create the Alarm Panel instead of adding an empty block.

**VMS tells you when the NVR refuses a new device.** If the NVR will not add a device, for example
because another operator has just added an Alarm Panel, VMS now says so and reloads the R-CAD scheme,
instead of doing nothing.

**Fixed:** after the Alarm Panel was deleted, its inputs and outputs stayed listed in the *I/O* tab. The
*I/O* tab now follows the Alarm Panel being added or deleted straight away, without reconnecting.

**Fixed:** inputs added to an Alarm Panel by raising *Inputs Count* had an extra *PopUp* switch that did
nothing.

*Graphics Program* is no longer offered in *Add New Device*, as it is not used. Existing ones keep
working.

### 9.1.26.332 — 2 October 2026

**Cameras show their real state as soon as VMS connects.** The NVR tree now colours each camera from
what the NVR itself reports, checked every few seconds, instead of waiting for someone to look at the
camera. **Fixed:** on a VCore8 NVR every working camera could show red after VMS started and turn green
only once you hovered over it or opened it; on older NVRs, cameras that were recording could show red
the same way.

**See why a camera is not working.** With a VCore8 NVR of version 8.0.1521 or later, the tree tells
three cases apart: *connecting* (blue) for a camera that has just started or is reconnecting, *no video
source configured* (a red camera with a small yellow gear) for a camera that is switched on but has no
address yet, as on a fresh install, and *failed* (the crossed-out red camera) for a camera that has an
address but sends no video. Hover over a camera to see why it failed (for example "camera unreachable",
"wrong camera user name or password" or "video stopped"), since when, and how many times the NVR has
tried to reconnect it; administrators also see the NVR's own explanation. The same details are in the
camera's *Info* window (right-click the camera, then *Info*).

**The tree keeps up with changes.** On a VCore8 NVR, a camera that is switched on, switched off or
renamed, from this computer or any other, now appears, disappears or is renamed in the tree within about
a second, without reconnecting. A camera that is switched on but beyond the number of cameras the NVR is
licensed for is not shown, and VMS says so in *Messages*.

**Video tiles say why they are empty.** A tile whose camera sends no picture now shows *CONNECTING*,
*NO SOURCE* or *NO VIDEO*, instead of staying black.

**Fixed:** removing a camera from the NVR tree did not save the change on the NVR, so the camera came
back after the NVR restarted. It now stays removed until you add it again with *Add Cameras*.

**Fixed:** answering *No* when asked whether to remove a camera showed an "NVR disconnected" error.

### 9.1.26.331 — 27 September 2026

**See where the motion is on the playback timeline.** On a VCore8 NVR, each camera's recorded stretch
on the timeline now shows how much was moving: the green gets brighter where there was more motion,
so busy moments stand out at a glance. The same shade means the same amount of motion on every camera
and at every zoom. Recordings made before the NVR was upgraded carry no motion information and are
shown hatched. The *Motion Heatmap* is on by default; right-click the timeline to switch it off or on,
and the choice is remembered for each playback view. It loads quickly even for many cameras, because
all cameras are asked at once instead of one after another.

**Quiet keyframes are dimmed in frame view.** When the timeline is zoomed in far enough to show single
frames, the keyframes a VCore8 NVR records at regular intervals while nothing is moving are shown dimmer,
so the frames with real activity are easier to find.

**Right-click on the timeline opens its menu.** A right-click on the camera lanes now opens the
timeline menu. To preview a frame, hold the right button and drag; a right-click that does not move
no longer starts a preview.

**Fixed:** *Show in main view* on the on-top monitor could open a view that had nothing to do with the
cameras in the window. It returned to the view the window was first filled from, even after cameras
had been added or removed since. It now opens the view with the same cameras as the window. If there
is no such view, it opens the one that shows the most of them, with a message saying how many of the
window's cameras are in it. If no view has any of them, VMS comes to the front with a message and the
main view is left as it was.

### 9.1.26.329 — 18 September 2026

**UniFi and analog sensors in R-CAD.** On a VCore8 NVR, the R-CAD editor now works with the new
*UniFi Sensor* and *Analog Sensor* devices, listed under *System Devices*. The UniFi console's API key
is hidden as you type it, with a *Show* button beside it so you can check what you pasted, and the
sensor's status information is shown read-only.

**See data travel along the wiring.** When a device sends out a reading, such as a UniFi temperature or
a new ADATA record, the pin it leaves from now flashes briefly, so you can tell which wires are
carrying data. Until now those pins looked idle even while readings were flowing through them.

**Archive jumps land on the right moment across a clock change.** Events from a VCore8 NVR now carry
an exact time, and jumping from an event into the archive uses the NVR's time zone as it was on the
day of that event. An event recorded on the other side of a summer/winter time change used to open
the recording an hour away from the moment it happened.

**Fixed:** a wire drawn while a device's properties were being edited could be lost when the change
was saved. The wire stayed on screen but no data flowed along it. Wiring is now kept, and property
changes take effect on their own a moment after you stop editing, without pressing *Apply*. A device
that had been moved no longer jumps back to its old position when its changes are saved.

**Fixed:** adding inputs to an Alarm Panel gave each new input a copy of the last input's settings,
including which users are allowed to operate it. New inputs, and new pins on other devices, now start
with default settings.

**Fixed:** new user pins on an FCM push-notification device did not appear, so no user could be
assigned to them. They now show as an empty row you can select.

**Fixed:** lowering a device's pin count could leave a wire hanging on screen from a pin that no
longer exists.

**Fixed:** *Set output* on an alarm-panel output always opened with the switch off, whatever the
output was actually doing. It now opens showing the output's current state; for a group, the switch
shows on only when every output in it is on.

### 9.1.26.328 — 17 September 2026

**Keep cameras in view while you work in other programs.** A new *on-top monitor* puts a small live
window above everything else on screen, so a handful of cameras stays visible while you work in
email, a report or any other application — including while VMS itself is minimised. Open it from the
new button next to the SVIDIA logo in the top bar, which also closes the window or resets it to its
default corner.

Fill it by dragging a view from the camera list onto it, or right-click the view and choose *Show in
on-top monitor*. The view inside VMS is left exactly as it was, so the small window can show a
smaller grid than the one you work with. It behaves like any other view: drag the picture to move
the window, pull an edge or a corner to resize it, double-click a camera for full size and back, and
right-click to change the layout or remove cameras. *Show in main view* brings VMS back to the front
on the same view. Its position, size and cameras are remembered, and it reopens with VMS if you left
it open.

**Fixed:** VMS windows showed a generic Windows icon instead of the SVIDIA one when switching
between open windows. The on-top monitor carries its own version of the icon, so the two windows are
easy to tell apart.

### 9.1.26.327 — 8 September 2026

**The update button stays put.** On some installations the update icon in the top bar appeared for a
moment as VMS started and then disappeared again. It is now shown once, when there is something to
report, and stays.

**Update status is always within reach.** Clicking the icon reports the installed version, when
updates are installed, and when the next check is due — on any installed copy, including one that has
not yet had its first overnight check. Until now the icon, and with it the status, only appeared once
a check had recorded a result, so a freshly installed machine had no way to see any of it.

If a scheduled check has been missed — a computer switched off overnight, say — the status now says so
instead of naming a check date that has already gone by.

**Fixed:** while an update was waiting to install, the notification *The new version is available*
reappeared every minute for as long as VMS stayed open. It now appears once.

**Fixed:** longer messages in dialogs were squeezed into a fixed-height window, overlapping the title
bar above and the buttons below. Dialogs now grow to fit what they have to say.

### 9.1.26.326 — 7 September 2026

**Fixed:** on the first run after upgrading, VMS could carry over a *mixture* of settings from two
older generations — some of your camera list, layouts and preferences from VMS2020, the rest from a
9.1.26.316-era build — because the two store their settings under the same file names. Only
VMS2020's settings are carried over now, so what you get is one coherent set rather than a blend.

This applies to machines that have not yet run VMS 2026 for the first time. Where the settings were
already carried over, nothing changes and nothing is re-copied; the older folders are left on disk
either way.

### 9.1.26.325 — 7 September 2026

**A refused connection now says why.** When an NVR turns a connection away, VMS asks the NVR about
its licence and reports what the NVR itself says — for example **License expired 2026-09-03** — in
place of the flat "VClient not licensed" it showed for every refusal. The reason appears wherever
the NVR's error already did: the hover panel in the NVR tree, the NVR Information dialog, and the
message that appears when the connection fails.

If the licence turns out to be fine, it says so instead, so a refusal caused by something else no
longer sends you to check a licence that was never the problem. The licence itself is only readable
by an administrator on a current NVR; anywhere else the previous wording is unchanged.

### 9.1.26.324 — 7 September 2026

**See where an NVR is reachable from the internet.** The NVR Information dialog now shows a
**Public addr** row — `<name>.svidia.net:<port>` — for any NVR registered with SVIDIA's dynamic-DNS
service. That is the address to hand to someone connecting from off-site, in place of hunting for
the site's WAN address. If a port is not reachable from the internet the row says so, with a note
that the router still needs to forward it; the address is still shown, because it keeps working over
a LAN or VPN.

The **Messages** tab now also reports when that address is registered, when the NVR's public IP
changes, when a requested name is already taken, and when the address is released.

Both need an NVR whose public-address (dynamic DNS) feature is switched on. Older NVRs are
unaffected — the row is simply not shown, and nothing else in the dialog changes.

### 9.1.26.323 — 1 September 2026

- **Fixed:** in NVR Configuration, reconnecting a camera with the **Connected** toggle did not take
  effect.

### 9.1.26.322 — 1 September 2026

**One installer, replacing the previous two-part setup.** A single `vms-setup.msi` now handles both
install types, silent enterprise rollout and auto-updates.

- **Uninstall now asks about your settings** instead of always leaving them behind. Scripted
  uninstalls can decide with `REMOVESETTINGS=0` or `REMOVESETTINGS=1`.
- **Settings moved** to `%AppData%\SVIDIA LLC\VMS2026.*`. Settings from the two previous versions are
  migrated automatically the first time the new build runs.
- Installing for everyone on a computer now also removes a copy the same user had installed just for
  themselves, so one machine no longer ends up with two.
- Updates are staged per install type, so per-user and per-machine fleets can be rolled out
  separately.

### 9.1.26.316 — 28 August 2026

- **Fixed:** copies installed **just for me** never received automatic updates.
- **Fixed:** the installer failed on locked files when VMS was running — it now closes VMS first.
- **Fixed:** the installer preselected an option that a user without administrator rights could not
  complete.
- **Check for updates** in the app now uses the current updater.
- **R-CAD:** new **Watchlist** node for licence-plate allow/deny lists, and its alarms.
- **Fixed:** system events and operator messages could stop arriving entirely — a camera's status LED
  could also show a stale state in the tree.

---

## For administrators

Silent install, for scripted or enterprise rollout:

```
:: for everyone on the computer (run elevated)
msiexec /i vms-setup.msi /qn ALLUSERS=1 REBOOT=ReallySuppress

:: just for the current user
msiexec /i vms-setup.msi /qn MSIINSTALLPERUSER=1 ALLUSERS=2 REBOOT=ReallySuppress

:: uninstall - always state what should happen to the settings
msiexec /x vms-setup.msi /qn REMOVESETTINGS=0
```

Every release asset is signed by **SVIDIA LLC** and published with its SHA-256; the updater refuses
anything that fails either check.
