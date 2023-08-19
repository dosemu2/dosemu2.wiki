<!--- Converted to markdown from the original html document at https://github.com/dosemu2/dosemu2/blob/cf2305534d7bbbed61ce9cca8231305e239ba443/doc/tweaks.html --->
# Known tweaks needed to run programs under dosemu2

This file lists programs that needs specific tweaks in order to run them under dosemu2.

* * *
<!--- TOC can be automatically generated using https://github.com/ekalinin/github-markdown-toc --->

**Table of Contents**

   * [1. Millenium](#1-millenium)
      * [1.1. Millenium game fails to detect Sound Blaster, unless the SB IRQ is 5](#11-millenium-game-fails-to-detect-sound-blaster-unless-the-sb-irq-is-5)
      * [1.2. Millenium game crashes when entering space combat](#12-millenium-game-crashes-when-entering-space-combat)
   * [2. Need For Speed Special Edition](#2-need-for-speed-special-edition)
      * [2.1. Wrong colors in video clips.](#21-wrong-colors-in-video-clips)
      * [2.2. Hangs or glitches in video clips.](#22-hangs-or-glitches-in-video-clips)
      * [2.3. Installer crashes or unstable.](#23-installer-crashes-or-unstable)
   * [3. Gobliiins](#3-gobliiins)
      * [3.1. Goblins halts at startup with "Divide Error" message](#31-goblins-halts-at-startup-with-divide-error-message)
   * [4. Prehistorik 2](#4-prehistorik-2)
      * [4.1. Game freezes or crashes shortly after start.](#41-game-freezes-or-crashes-shortly-after-start)
      * [4.2. Sound is crackling.](#42-sound-is-crackling)
   * [5. Carmageddon](#5-carmageddon)
      * [5.1. Timer is too fast during race](#51-timer-is-too-fast-during-race)
   * [6. Simon 2](#6-simon-2)
      * [6.1. Game freezes at start.](#61-game-freezes-at-start)
   * [7. Prince of Persia 2](#7-prince-of-persia-2)
      * [7.1. Game slows down unbearably after some playing.](#71-game-slows-down-unbearably-after-some-playing)
   * [8. Cosmo game by Apogee Software](#8-cosmo-game-by-apogee-software)
      * [8.1. Cosmo's Cosmic Adventure doesn't start](#81-cosmos-cosmic-adventure-doesnt-start)
   * [9. Pinball Fantasies](#9-pinball-fantasies)
      * [9.1. Long start-up delay (like half a minute)](#91-long-start-up-delay-like-half-a-minute)
      * [9.2. Black screen and hang after choosing the table.](#92-black-screen-and-hang-after-choosing-the-table)
      * [9.3. Game doesn't see the Fx keys that should start the game.](#93-game-doesnt-see-the-fx-keys-that-should-start-the-game)
   * [10. WordPerfect 6.2](#10-wordperfect-62)
      * [10.1. Hang trying to play the MIDI file embedded in document.](#101-hang-trying-to-play-the-midi-file-embedded-in-document)
   * [11. LEXICON 1.2 (mod 8.98)](#11-lexicon-12-mod-898)
      * [11.1. dosemu crashes after a few minutes of work.](#111-dosemu-crashes-after-a-few-minutes-of-work)
   * [12. Test Drive 2](#12-test-drive-2)
      * [12.1. Game doesn't start, just returns to command prompt.](#121-game-doesnt-start-just-returns-to-command-prompt)
   * [13. Tetris Classic, Super Tetris](#13-tetris-classic-super-tetris)
      * [13.1. Game is too slow.](#131-game-is-too-slow)
   * [14. Street Fighter 2](#14-street-fighter-2)
      * [14.1. Game crashes on intro screen.](#141-game-crashes-on-intro-screen)
   * [15. Game Wizard (GW)](#15-game-wizard-gw)
      * [15.1. Hangs on start.](#151-hangs-on-start)
   * [16. Seven Cities of Gold](#16-seven-cities-of-gold)
      * [16.1. Game hangs on start-up](#161-game-hangs-on-start-up)
   * [17. Baby Jo "Going Home"](#17-baby-jo-going-home)
      * [17.1. Game crashes on intro screen or hangs.](#171-game-crashes-on-intro-screen-or-hangs)
   * [18. Alcatraz](#18-alcatraz)
      * [18.1. Game is unstable and slow.](#181-game-is-unstable-and-slow)
   * [19. Blake Stone](#19-blake-stone)
      * [19.1. Game does not start.](#191-game-does-not-start)
   * [20. Police Quest IV and Quest for Glory IV](#20-police-quest-iv-and-quest-for-glory-iv)
      * [20.1. Game hangs when trying to quit.](#201-game-hangs-when-trying-to-quit)
   * [21. Ski or Die](#21-ski-or-die)
      * [21.1. Game-play is too fast.](#211-game-play-is-too-fast)
   * [22. Unnecessary Roughness](#22-unnecessary-roughness)
      * [22.2. Game does not start.](#221-game-does-not-start)

* * *

## 1\. Millenium

### 1.1. Millenium game fails to detect Sound Blaster, unless the SB IRQ is 5

Solution: set $\_sb\_irq=(5). Fortunately this is a default setting, so in most cases you won't care.

* * *

### 1.2. Millenium game crashes when entering space combat

Solution: to the file 2200gx.exe apply the following patch:

```
000030B2: AA 47 
```

* * *

## 2\. Need For Speed Special Edition

### 2.1. Wrong colors in video clips.

Solution: to file nfs.exe apply the following patch:

```
000607E6: 00 08 
```

[see here for details](http://www.os2museum.com/wp/need-for-speed-se-video-glitch/)

* * *

### 2.2. Hangs or glitches in video clips.

Solution: to file nfs.exe apply the following patch:

```
000B8E5A: 78 EB
000B8E72: 78 EB 
```

* * *

### 2.3. Installer crashes or unstable.

Solution: to file infsd.exe apply the following patch:

```
0002873E: 7C EB 
```

[see here for details](https://github.com/stsp/dosemu2/issues/26#issuecomment-98486498)

* * *

## 3\. Gobliiins

### 3.1. Goblins halts at startup with "Divide Error" message

Solution: apply the following patch to gobega.exe:

```
00004A19: F7 90
00004A1A: F3 90 
```

* * *

## 4\. Prehistorik 2

### 4.1. Game freezes or crashes shortly after start.

Solution: set

```
$_umb_f0 = (off) 
```

in your dosemu.conf or .dosemurc.

* * *

### 4.2. Sound is crackling.

Solution: set

```
$_dos_up = (off) 
```

in your dosemu.conf or .dosemurc. The only "explanation" we can provide, is a conspiracy theory that prehistoric is trying to slander third-party DOSes that put LoL/SDA to UMB.

* * *

## 5\. Carmageddon

### 5.1. Timer is too fast during race

[see here for details](http://carmageddon.wikia.com/wiki/Glitch:Sped_up_timer)

Solution: for hi-res mode, apply the following patch to carma.exe:

```
00083549: 89 83
0008354A: C5 E8
0008354B: 29 04
0008354C: F5 90
0008354D: 89 90
0008354E: 2D A3 
```

For low-res mode, apply the following patch to carma.exe:

```
00083549: 89 83
0008354A: C5 E8
0008354B: 29 02
0008354C: F5 90
0008354D: 89 90
0008354E: 2D A3 
```

Unfortunately the timer is still a bit unstable, and runs as slower as faster you drive your car. To completely disable the timer, apply the following patch to carma.exe:

```
00083549: 89 83
0008354A: C5 E8
0008354B: 29 00
0008354C: F5 90
0008354D: 89 90
0008354E: 2D A3 
```

* * *

## 6\. Simon 2

### 6.1. Game freezes at start.

Solution: apply the following patch to runflat.exe:

```
000130FF: 75 90
00013100: F7 90
00013110: 75 90
00013111: F6 90
00013112: D1 90
00013113: E9 90 
```

* * *

## 7\. Prince of Persia 2

### 7.1. Game slows down unbearably after some playing.

Solution: update to v1.1 of the game or apply the following patch to prince.exe:

```
00016549: CF CB 
```

* * *

## 8\. Cosmo game by Apogee Software

### 8.1. Cosmo's Cosmic Adventure doesn't start

Solution: Unpack the cosmo1.exe which is packed with LZEXE. Then apply the following patch:

```
00011F8F: 75 90
00011F90: F9 90 
```

* * *

## 9\. Pinball Fantasies

### 9.1. Long start-up delay (like half a minute)

No solution yet.

* * *

### 9.2. Black screen and hang after choosing the table.

Solution: A few driver files needs to be patched. Or just patch the one that you selected in a sound setup.

Apply the following patch to sb16.sdr:

```
00002007: F7 90
00002008: F3 90 
```

Apply the following patch to sbpro.sdr:

```
000020A4: F7 90
000020A5: F3 90 
```

Apply the following patch to sb20.sdr:

```
0000206B: F7 90
0000206C: F3 90 
```

Apply the following patch to sblaster.sdr:

```
00001F25: F7 90
00001F26: F3 90 
```

* * *

### 9.3. Game doesn't see the Fx keys that should start the game.

No solution yet, the game is unplayable.

* * *

## 10\. WordPerfect 6.2

### 10.1. Hang trying to play the MIDI file embedded in document.

Apply the following patch to vmp.com:

```
00002C4B: 72 90
00002C4C: 0D 90
00002C5B: 01 00 
```

[see here for details](https://github.com/dosemu2/dosemu2/issues/1189#issuecomment-639217647)

* * *

## 11\. LEXICON 1.2 (mod 8.98)

### 11.1. dosemu crashes after a few minutes of work.

Looking at lexicon code, the crash seems intentional. Probably some kind of a copy protection. Apply the following patch to lexicon.exe:

```
0000ED9C: 74 EB
00011DAE: 74 EB 
```

* * *

## 12\. Test Drive 2

### 12.1. Game doesn't start, just returns to command prompt.

Test Drive 2 only works from drives up to F:. In most dosemu2 setups, these drive letters are occupied. Solution is to copy the game to C:.

* * *

## 13\. Tetris Classic, Super Tetris

### 13.1. Game is too slow.

Solution: set

```
$_timer_tweaks = (on) 
```

* * *

## 14\. Street Fighter 2

### 14.1. Game crashes on intro screen.

Solution: set

```
$_timer_tweaks = (on) 
```

* * *

## 15\. Game Wizard (GW)

### 15.1. Hangs on start.

Solution: set

```
$_dos_up = (off)
```



* * *

## 16\. Seven Cities of Gold

### 16.1. Game hangs on start-up

Apply the following patch to 7cities.exe:

```
000049DE: 72 90
000049DF: D8 90
```


* * *

## 17\. Baby Jo "Going Home"

### 17.1. Game crashes on intro screen or hangs.

Solution: set

```
$_timer_tweaks = (on) 
```


* * *

## 18\. Alcatraz

### 18.1. Game is unstable and slow.

Solution: set

```
$_timer_tweaks = (on) 
```


* * *

## 19\. Blake Stone

### 19.1. Game does not start.

Solution: Run the game with the version argument:
```
bstone version
```
Version 1.00 is known not to work in DOSEMU. Version 2.00 and higher work.
Patches can be found here: https://legacy.3drealms.com/blake/index.html

The patch to 2.00 and 2.10 check for the presence of `bstone.exe`, but does not patch this file.
```
touch bstone.exe
```
and
```
rm bstone.exe
```
afterwards will allow the patchers to work. The patcher for 3.00 is win32 based and doesn't work in DOSEMU.



* * *

## 20\. Police Quest IV and Quest for Glory IV

### 20.1. Game hangs when trying to quit.

Apply the following patch to sbpro.drv:

```
00000B3F: E2  90
00000B40: FD  90
```

* * *

## 21\. Ski or Die

### 21.1. Game-play is too fast.

Solution: use [[patched skiega|https://github.com/dosemu2/dosemu2/files/8884731/skiega.gz]].
Since the initial file is packed, we provide
the patched file itself rather than the code
diff.


* * *

## 22\. Unnecessary Roughness

### 22.1. Game does not start.

Apply the following patch to ur.exe:

```
0002AC4E: A5 90
0002AC4F: A5 90
```

Or switch to a newer CPU that supports UMIP.

Note that more would be needed to make the game actually playable.