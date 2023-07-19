Usability:
- take a look at default shortcuts in SDL version (I use only CTRL+ALT+A and CTRL+U)
- ~~document "Enable low latency audio mode" (and check its impact)~~ (doesn't seem to help: https://www.atari-forum.com/viewtopic.php?p=445009#p445009)

To check:
- engines based on Graphics::Screen don't have to use my chunky buffer (however it may be tricky to detect this situation) (cur/previous source + fullscreen update?)
- don't hardcode some of the buffers for cacheing purposes, determine the size based on amount of free RAM
- no key click after exit (even though I'm doing SND_RESET, hm...)
- check percentage fllled of screen in addDirtyRects; check same/nearly same rects avoid adding?
- adding new game (root, macresman, general algorithm)
- nature of copyRectToScreen when walking
- overlay without middle buffer
- direct draw with c2p
- https://www.atari-forum.com/viewtopic.php?p=448071#p448071
- ST RAM mix buffer, memset in mixer code
- tooltips (antoniou79 has worked on it, ask him for advice?)
- indy4's screen shaking: after K.O. it would enter an infinite loop on TT...
- 8+3 filenames: https://www.atari-forum.com/viewtopic.php?p=448570#p448570
- remove useless files: https://www.atari-forum.com/viewtopic.php?p=448633#p448633
- FW click during intro in Hatari (not Aranym) freezes everything

Profiling:
- how to profile: https://www.atari-forum.com/viewtopic.php?p=443946#p443946
- Graphics::ManagedSurface::setPalette() while scrolling up and down in the game list using keys... (https://www.atari-forum.com/viewtopic.php?p=444236#p444236)
- Scumm::ScummEngine::remapPaletteColor(int, int, int, int) while dig startup
- Gobliiins: https://www.atari-forum.com/viewtopic.php?p=444994#p444994
- return to zork is suspiciously slow with audio buffer = 1024: https://www.atari-forum.com/viewtopic.php?p=445642#p445642
- increase file buffer size with setvbuf or by using Common::wrapBufferedWriteStream and disabling stdio buffering

Research:
- some of the games contains PSG data for the SN76489 which translates very well to the YM (https://www.atari-forum.com/viewtopic.php?p=442039#p442039)
- take a look at https://github.com/mbitsnbites/libsac for wav compression (4b -> 16b)
- try the testbed for codecs: https://github.com/scummvm/scummvm/pull/4832#issuecomment-1497179364
- in general try the `test` directory

Possible but unlikely:
- quarter resolution for hicolor + hires games; maybe mono output?
- ctpci support (single buffering only, at least for now and no VBL; can be checked also on TT+Mach64 but unlikely to find a solution except writing to current resolution...)
- external player support https://www.atari-forum.com/viewtopic.php?p=449019#p449019

Other:
- games to test on TT030: https://www.atari-forum.com/viewtopic.php?p=443323#p443323 & https://www.atari-forum.com/viewtopic.php?p=444589#p444589, updated: https://www.atari-forum.com/viewtopic.php?p=445314#p445314
