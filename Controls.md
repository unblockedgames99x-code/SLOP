# BE THE MONSTER • Field guide • 0.2.0

## Put it on a Quest 3 or 3S

1. Keep **Install Quest.cmd** beside **BE-THE-MONSTER.apk** on your Windows PC. Connect one developer-enabled Quest with a USB data cable. Approve USB debugging inside the headset.
2. Double-click **Install Quest.cmd**. The installer looks for the Android Platform Tools bundled with this PC's Unity installation, then the standard Android SDK and PATH. It checks that the attached device identifies itself as a Quest and uses an in-place install. It never uninstalls an older app.
3. After **Success**, open **BE THE MONSTER** in the headset library under **Unknown Sources**. The game runs on the headset. A PC is only needed here for sideloading.
4. If you already use the Android Platform Tools, the equivalent command from the APK folder is `adb -d install -r BE-THE-MONSTER.apk`. The package ID is `studio.buttonclub.bethemonster`. This APK uses a development signing certificate.

No headset was connected during production. Installation, the first immersive launch and controller feel are still open checks. If the installer reports no device, check the USB authorization prompt, the cable and the device list with `adb devices -l`.

## First round

Stand or sit at a comfortable height when tracking starts. In the Button Club, aim the right controller at **COIL**. Use **MODE +** to cycle to **SANDBOX** and **VOTE +** to select **CANDY YARD**. Tap **PLAY**. Look directly at a practice puppet and press **A**. The tongue will catch it if it is within seven meters and the line is clear. Approach and strike. Grip two different sections, pull them apart and release. Press **Y** to restore the practice targets. Return with **B**.

For a survival round, select blue **SNAG**, choose **HUNT** and press **PLAY**. Entering a match without opening a room starts offline play with labeled bots. The left wrist shows time, objectives and cooldowns. Results stay up for six seconds before the club reopens.

| Quest control | Action |
| --- | --- |
| Right trigger | Press a control or strike in reach. A quick forward hand swipe can also hit a nearby rival. |
| A or left trigger | Start as host or activate the monster power. Aim with your gaze for COIL. |
| Both grip buttons | Use either hand or both. Hold against scenery and pull to climb. Release on a push for momentum. Grip a fallen section as a monster and release to throw. |
| Hands on floor | Push down and back to launch. Climbing and pushing use controller poses. |
| X | Jump. Launch higher from spring mushrooms. |
| Left stick | Optional head-relative movement. |
| Right stick | Optional 30-degree snap turn. |
| Y | Open lobby options or reset Sandbox targets and cooldown as host. |
| B | Close a panel. In a round the host returns everyone to the lobby and a guest leaves the room. |

**Options** has five local destruction levels from Off to Extreme. Full is the initial setting on a clean install. You can disable stick movement and snap turning, edit your name before joining, and change SNAG's dye and patch. Turn around in the lobby to find the dressing mirror and roster. Look for the bobbin near the sewing machine. Tap it, then hit the seven gold buttons within 13 seconds for a rosette.

## The cast

| Puppet | Height | Speed | Power | Cooldown |
| --- | ---: | ---: | --- | ---: |
| SNAG | 1.300 m | 5.0 m/s | Survivor. Use low marked passages and climb away. | — |
| ZIP | 1.820 m | 6.4 m/s | Rush at 9 m/s for 1.5 seconds. A rushing attack deals extra damage. | 9 s |
| COIL | 1.716 m | 6.1 m/s | Tether a runner within 7 m for up to 1.4 seconds. Cover breaks the link. | 10 s |
| ECHO | 1.690 m | 6.3 m/s | Detect moving rivals within 14 m for 3 seconds. Staying still avoids detection. | 12 s |
| SPINDLE | 1.885 m | 5.9 m/s | Span a gap with silk. Two active wires at most, 18 seconds each. | 8 s |
| WISP | 1.755 m | 6.2 m/s | Pass through marked fabric for 2 seconds. Attacks pause while phased. | 12 s |
| RUMBLE | 2.015 m | 6.0 m/s | Slow grounded opponents inside 5 m. Jump or climb to dodge. | 11 s |

## Six modes

- **Hunt** gives one hunter 90 seconds to catch all five survivors.
- **Infection** turns caught runners into more monsters. Last 120 seconds to survive.
- **Thread Heist** gives runners 150 seconds. Walk up to a brass button, carry it to the green bank and repeat for all three. The wrist gives direct bearing and distance. A caught carrier returns the button to its original location.
- **Mayhem** puts everyone in monster roles with respawns. Most eliminations in 120 seconds wins.
- **Hide & Scream** includes a 15-second hiding period in 105 seconds. The seeker cannot see runners during preparation. Moving quickly gives away your location. Stay inside the shrinking ring at the end. Noise uses in-game movement without microphone input.
- **Sandbox** is untimed. Empty seats become practice puppets.

## Play with friends on different networks

Install build 0.2.0 on each device. In **ROOMS → INTERNET**, the host presses **PRIVATE** and shares the eight digits. Guests key in those digits and select **JOIN CODE**. Check the player count, choose puppets and vote. The host presses **PLAY**. Keep the host in the room throughout the session. For an open room, use **PUBLIC** to host and **FIND** to join.

For play on one local network, select **ROOMS → LAN** and use four digits. To play alone with bots, press **PLAY** without opening a room.

See [multiplayer setup and results](Testing/Multiplayer.md) for room behavior, network requirements and troubleshooting.

## Optional Windows preview

Extract [Windows-Preview.zip](Testing/Windows-Preview.zip) and launch **Button Club/Club.exe**. Click to capture the mouse. Use mouse aim, WASD, Space to jump, left click for selection or strike, E or right click for power, Q and F to grip, T for options or targets and Tab to return. In the lobby, keys 1–7 choose SNAG through RUMBLE, M cycles modes, V votes and P starts. Escape releases the mouse and can exit a round. This monoscopic test player has no tracked hand input.
