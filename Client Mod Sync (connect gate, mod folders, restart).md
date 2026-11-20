# Client Mod Sync (connect gate, mod folders, restart)

Part of the [7DTD Modding Knowledgebase](README.md). These are facts learned while building
**AutoUpgrayedd**, which syncs a client's mods to a dedicated server before joining. They
were verified by decompiling 3.x `Assembly-CSharp` on 2026-11-18. See also
[Networking - Connecting and Chat](Networking%20-%20Connecting%20and%20Chat.md).

---

## Every join goes through `ConnectionManager.Connect(GameServerInfo)`

The server browser (`XUiC_ServerBrowser.connectToServer`), direct IP
(`XUiC_ServerBrowserDirectConnect`), `InviteManager`, and Steam `LobbyHost` all call
`SingletonMonoBehaviour<ConnectionManager>.Instance.Connect(gsi)`. `Connect` itself opens the
"Connecting to server…" `XUiC_ProgressWindow` and then starts `protocolManager.ConnectToServer`.
That makes **a Harmony prefix returning `false` a clean pre-join gate**: no window has opened
yet and no network state has been touched. To let the join through later, call `Connect(gsi)`
again with a one-shot bypass flag set.

- Before calling `Connect`, callers set `LastGameServerInfo` and `LastJoinSource`, and they
  close their own window first. A cancel path should therefore reopen the main menu itself:
  `LocalPlayerUI.primaryUI.windowManager.Open(XUiC_MainMenu.ID, _bModal: true)`. That is the
  same thing the game's own connect-cancel lambda does.
- The server password has already been saved by then
  (`ServerInfoCache.Instance.SavePassword(gsi, pw)`), so a reconnect after a restart reuses it.
- IP and port: `gsi.GetValue(GameInfoString.IP)` and `gsi.GetValue(GameInfoInt.Port)`. Lobby
  and P2P joins can have an empty IP.
- `GameInfoString` also contains `ServerDescription` and `ServerWebsiteURL`. That list is
  longer than the 2.6 list in the networking note.

### Persisting a `GameServerInfo` across a restart

`gsi.ToString()` and `new GameServerInfo(string)` are lossy: the parser splits each field on
`:` and keeps only the second part. Serialize the public `Strings`, `Ints` and `Bools`
read-only dictionaries (enum name → value) instead. Rebuild with `new GameServerInfo()` and
then the public `SetValue(GameInfoString|GameInfoInt|GameInfoBool, …)` overloads.

## Where mods load from

`ModManager.LoadMods()` scans **`ModsBasePath` first**, which is
`GameIO.GetDeviceLocalUserGameDataDir() + "/Mods"` (`%APPDATA%\7DaysToDie\Mods` on Windows).
It then scans **`ModsBasePathLegacy`**, which is `<game>/Mods`. Within each root the
directories are sorted. A duplicate `<Name>` is skipped with
`Mod with same name (X) already loaded, ignoring`. The first copy wins, so a copy in the user
folder beats one in the game folder. The user folder can be written without admin rights,
which makes it the right place to install downloaded mods.

`ModManager.GetLoadedMods()` returns `Mod` objects with `Name`, `DisplayName`,
`VersionString` and `Path`. On a dedicated server that is the set of mods to publish.

## Replacing mods means a restart and an out-of-process helper

A running game keeps loaded mod DLLs memory-mapped (see the "Running-game DLL lock" in
[Mod Structure](Mod%20Structure.md)). All mod DLLs also load before any `InitMod` runs, so a
mod can't swap other mods at startup either. The working pattern:

1. Download and verify into a staging folder under `<UserData>/YourMod/`.
2. Write a plan file and start a helper (`powershell -ExecutionPolicy Bypass -File …` or
   `/bin/sh` under `nohup`) from a **copy outside your own mod folder**, because the mod may be
   updating itself. Then call `Application.Quit()`.
3. The helper waits for the PID to exit, swaps the folders (copy + delete, since the two paths
   may be on different volumes), and relaunches
   `Process.GetCurrentProcess().MainModule.FileName` with
   `Environment.GetCommandLineArgs().Skip(1)`. The child inherits Steam's environment.
4. On the next `ModEvents.MainMenuOpened`, wait for
   `NetPackageManager.GetPackage<NetPackageRequestToEnterGame>()` to stop throwing, then
   call `Connect` to rejoin.

**Skipping the main menu flash before the auto-rejoin.** `XUiC_MainMenu.Open(xui)` first
opens the menu background (`OpenGlobalMenuWindows`). On the first open it may show the news
screen and return. Otherwise it raises `ModEvents.MainMenuOpening`, and only opens the menu
window if no handler returns `StopHandlersAndVanilla`. To skip the menu, set the public static
`XUiC_MainMenu.shownNewsScreenOnce = true` early (in `InitMod`/`Awake`). Then return
`StopHandlersAndVanilla` from `MainMenuOpening` and open an `XUiC_ProgressWindow` ("Joining…")
over the background instead. To cancel, open `XUiC_MainMenu.ID` directly. That raises only
`MainMenuOpened`, not `MainMenuOpening`.

Reference implementation: `AutoUpgrayedd/src/Client/UpdateApplier.cs` and
`AutoUpgrayedd/tools/apply-update.ps1`.

## Native dialogs from code (main menu or in-game)

- `XUiC_ProgressWindow.Open(LocalPlayerUI.primaryUI, text, escDelegate)` opens the window.
  `SetText(ui, text, false)` and `Close(ui)` update and close it, and `IsWindowOpen()` checks
  it. Append `"\n\n[FFFFFF]" + Utils.GetCancellationMessage()` for the standard
  "press ESC to cancel" line.
- `XUiC_MessageBoxWindowGroup.ShowCustom(xui, title, text, "", g => { … })` gives up to three
  buttons through `g.Buttons[0..2]`. Each button takes
  `.Set(captionLocKey, PlayerAction hotkeyOrNull, callback)` or
  `.DefaultConfirm/DefaultCancel(locKey, cb)`. **The caption is a localization key**, because
  `Set` calls `Localization.Get`. The callback runs one frame later, *after* the box has
  closed. Pass `_openMainMenuOnClose: false` when the callback opens its own UI. Calling
  `Set` needs a reference to `InControl.dll` for `PlayerAction`.

## Adding a main-menu button and a menu window (3.x)

- The main menu buttons are `<mainmenubutton name="btnX" … caption_key="…"/>` children of
  `/windows/window[@name='mainMenu']/grid` in `Data/Config/XUi_Menu/windows.xml`. A mod's
  `Config/XUi_Menu/windows.xml` can `insertAfter` one, for example after
  `mainmenubutton[@name='btnOptions']`.
- The `MainMenuButtons` controller binds each button by name in `XUiC_MainMenuButtons.Init`,
  using `TryGetChildByIdAndType<XUiC_Button>("btnOptions", …)` and `OnPress +=`. To bind your
  own button, add a Harmony **postfix on `XUiC_MainMenuButtons.Init`** and do the same thing.
  The handler should close `__instance.windowGroup` and then open your group.
- The menu `xui.xml` has window groups directly under `<xui>` (`<append xpath="/xui">`), with
  no ruleset.
- Templates that are useful in menu windows (from `XUi_Common/templates.xml`): `boxbg`,
  `headerbox`, `pager` (`XUiC_Paging`: `SetLastPageByElementsAndPageLength`, `GetPage`,
  `SetPage`, event `OnPageChanged`), `labeledbutton`, `labeledglyphbutton`
  (`action="GUI Cancel"`) and `iconbutton`. The vanilla `blocked_players_list` template is a
  good model for a two-panel paged list with per-row buttons.
- For Esc → main menu, set `windowGroup.openWindowOnEsc = XUiC_MainMenu.ID` in `OnOpen`, as
  `XUiC_Credits` does.
- **Mod controllers need an assembly-qualified name:**
  `controller="AutoUpgrayeddModManager, AutoUpgrayedd"`. Without the `, AssemblyName` part,
  XUi logs `Controller '…' not found` and silently uses the base controller. See
  [XUi - Window System](XUi%20-%20Window%20System.md).
- Vanilla 3.x controllers use the `[XuiBindComponent]`, `[XuiBindEvent]` and
  `[XuiXmlBinding]` attributes. It's untested whether these get wired for mod classes. Hand
  wiring is safe: `GetChildById` / `GetChildrenByType<T>()` in `Init`, plus
  `override GetBindingValueInternal`. `RefreshBindings()` takes no arguments in 3.x.
- Labels support BBCode by default (`support_bb_code`), so inline `[FFAA44]…[-]` works for
  colored status text.
- Don't use a Bash heredoc to write Python edit scripts on this machine. It collapses `\\`
  into `\`, so `"\\t"` and `"\\n"` in the script turn into real tab and newline characters.
  Write the script with the Write tool instead.

## ModEvents available on 3.x

`GameAwake`, `GameStarting`, `MainMenuOpening` (interruptible), `MainMenuOpened`,
`GameStartDone`, `CreateWorldDone`, `GameUpdate`, `WorldShuttingDown`, `GameShutdown`,
`ServerRegistered`, `UnityUpdate`, `PlayerLogin` (interruptible, server side, so it can reject
a joining client), `PlayerJoinedGame`, `PlayerSpawning`, `PlayerSpawnedInWorld`,
`PlayerDisconnected`, `SavePlayerData`, `GameMessage`, `ChatMessage`, `CalcChunkColorsDone`,
`EntityKilled`. Handlers have the signature `void H(ref ModEvents.SXxxData data)`.

## Kicking a player at login with a custom message

`ModEvents.PlayerLogin` is called from `LegacyModAuthorizer.Authorize`, which runs as authorizer
order 150 before the world loads. Its handler signature is
`ModEvents.EModEventResult H(ref ModEvents.SPlayerLoginData d)`. To deny a player, set
`d.CustomMessage` and return `StopHandlersAndVanilla`. The server logs
`Denying login from mod: <Name>` and kicks with `EKickReason.ModDecision`. The client shows
its own localized `auth_mod` text, then `"\n" + CustomMessage`. A client that doesn't have
your mod also doesn't have your localization, so write the message as plain text on the
server. `d.ClientInfo.ip` (`network.GetIP`) gives the client's address. To work out whether a
client has a mod without a custom NetPackage, have the mod make an HTTP request (with a
recognisable User-Agent) just before `Connect`. **Match on the player's platform ID, not the
source IP.** An IP match also admits anyone sharing that IP. It broke in testing: a client
on the server's own PC was let in without the mod because an earlier fetch from that IP was
still inside the window. The client sends
`Platform.PlatformManager.NativePlatform.User.PlatformUserId.CombinedString` (`Steam_7656…`) and
`CrossplatformPlatform.User.PlatformUserId.CombinedString` (`EOS_…`) in a request header. At
`PlayerLogin`, `d.ClientInfo.PlatformId` / `CrossplatformId` are already set to the same strings
(the `[Auth]` lines run first). Before auth, `PlatformId` is `Local_<none>`, so ignore `Local_*`.
AutoUpgrayedd's `ClientGate` does this, with the IP kept only as a fallback for logins that
have no platform ID.

## Shipping a per-server Windows helper exe (AutoUpgrayedd installer)

- **Build a .NET Framework 4.8 exe with only the .NET SDK.** Use an SDK-style csproj with
  `<TargetFramework>net48</TargetFramework>`, `<UseWindowsForms>true</UseWindowsForms>`, and
  `PackageReference Microsoft.NETFramework.ReferenceAssemblies 1.0.3`
  (`PrivateAssets="all"`). Plain `dotnet build` then works without a targeting pack. The
  result is tiny (about 40 KB) and runs on stock Windows 10 and 11. For JSON, reference
  `System.Web.Extensions` (`JavaScriptSerializer`), which handles public fields.
  `BaseOutputPath` and `BaseIntermediateOutputPath` must go in a `Directory.Build.props`
  (otherwise warning MSB3539). Don't put the project under `src/`: the mod's SDK project
  would compile its `.cs` files too, because of the default `**/*.cs` glob.
- **Per-download config without rebuilding:** append `[UTF-8 JSON][int32 LE length][8-byte magic]`
  to the exe as you serve it. Windows ignores data past the PE image. The exe reads it back from
  the tail of `Application.ExecutablePath`. Taking the server address from the request's `Host`
  header gives the address that actually worked for that player.
- **Launching the game without EAC:** start `<game>\7DaysToDie.exe` directly
  (`7DaysToDie_EAC.exe` is the EAC one). `steam_appid.txt` sits next to it, so Steam attaches.
  To land the player in a server, write AutoUpgrayedd's
  `%APPDATA%\7DaysToDie\AutoUpgrayedd\pending-connect.json` first. 7DTD has no built-in
  "connect on launch" argument, so a "join this server" desktop shortcut has to go through a
  helper that writes that file and then starts the game.
- **Desktop shortcut (`.lnk`) from net48 without COM interop types:**
  `Type.GetTypeFromProgID("WScript.Shell")` + `InvokeMember("CreateShortcut", InvokeMethod, …)`,
  then set `TargetPath`/`Arguments`/`WorkingDirectory`/`IconLocation` (`<game>\7DaysToDie.exe,0`)
  with `SetProperty` and call `Save`. Reflection avoids needing `dynamic` (and the `Microsoft.CSharp`
  reference). Point it at a copy of the exe in `%APPDATA%`, not the downloaded one (players clear
  Downloads). Put the server in the arguments, not in the copy's config trailer, so one copy can
  serve several servers. Quote each value, and strip `"` and trailing `\` from it (a trailing `\`
  escapes the closing quote under `CommandLineToArgvW`).
- **Finding the game:** check the registry value
  `HKLM\...\Uninstall\Steam App 251570\InstallLocation`, then
  `HKCU\Software\Valve\Steam\SteamPath` + `steamapps\libraryfolders.vdf` (`"path"` entries) +
  `steamapps\common\7 Days To Die`.
- **Dark-themed WinForms gotcha:** a disabled `FlatStyle.Flat` Button or CheckBox draws
  grey-on-dark text that you can't read. Leave it enabled, style an "inactive" look yourself
  and guard the click handler.
- **Verifying UIs on the user's machine:** a hidden WinForms form's `DrawToBitmap` renders
  only the background (its child controls aren't drawn). A screen capture
  (`CopyFromScreen`) grabs whatever the user has in front and pops windows onto their
  desktop, so don't use it while the user is active. Headless Edge
  (`msedge --headless=new --screenshot=… --window-size=1280,2900 file:///…`) is a clean way
  to check generated HTML.

## Serving files from a dedicated server

Use a raw `TcpListener` with a minimal HTTP/1.1 response, not `HttpListener`. On Windows,
binding `HttpListener` to a non-localhost prefix needs an admin `netsh http add urlacl`.
`System.IO.Compression` (`ZipArchive`, `ZipFile`) is available in both the client and the
dedicated-server `Managed/` folders, and so is `Newtonsoft.Json`.
