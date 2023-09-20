Usability:
- take a look at default shortcuts in SDL version (I use only CTRL+ALT+A and CTRL+U)
- ~~document "Enable low latency audio mode" (and check its impact)~~ (doesn't seem to help: https://www.atari-forum.com/viewtopic.php?p=445009#p445009)
- https://freemint.github.io/tos.hyp/en/bios_sysvars.html#conterm

To check:
- adding new game (general algorithm: first check available files, then compare?)
- fix and speedup sprits: https://www.atari-forum.com/viewtopic.php?p=449462#p449462
- check another speedup: https://discord.com/channels/581224060529148060/1142181507713220661/1153364600566333440
- check percentage fllled of screen in addDirtyRects
- https://www.atari-forum.com/viewtopic.php?p=448071#p448071
- ST RAM mix buffer, memset in mixer code instead of mixing silence (https://www.atari-forum.com/viewtopic.php?p=448188#p448188)
- tooltips (antoniou79 has worked on it, ask him for advice?)
- testbed video player: is it any faster?
- report (per engine) performance issues in bug tracker (gob, asylum, ...) (tag those issues with "performance" or similar)
- optimize the c2p routines (register reusage...)
- dsp mixer: It should just be necessary to replace makeRateConverter() with a new version, and to move the class declaration for RateConverter_Impl into a separate header if you need to inherit from it.

Profiling:
- how to profile: https://www.atari-forum.com/viewtopic.php?p=443946#p443946
- Graphics::ManagedSurface::setPalette() while scrolling up and down in the game list using keys... (https://www.atari-forum.com/viewtopic.php?p=444236#p444236)
- Scumm::ScummEngine::remapPaletteColor(int, int, int, int) while dig startup
- return to zork is suspiciously slow with audio buffer = 1024: https://www.atari-forum.com/viewtopic.php?p=445642#p445642
- increase file buffer size with setvbuf or by using Common::wrapBufferedWriteStream and disabling stdio buffering
- rectangle blitting: https://www.atari-forum.com/viewtopic.php?p=449897#p449897

Research:
- some of the games contains PSG data for the SN76489 which translates very well to the YM (https://www.atari-forum.com/viewtopic.php?p=442039#p442039)
- take a look at https://github.com/mbitsnbites/libsac for wav compression (4b -> 16b)
- try the testbed for codecs: https://github.com/scummvm/scummvm/pull/4832#issuecomment-1497179364
- in general try the `test` directory

Possible but unlikely:
- don't hardcode some of the buffers for cacheing purposes, determine the size based on amount of free RAM
- quarter resolution for hicolor + hires games; maybe mono output?
- ctpci support (single buffering only, at least for now and no VBL; can be checked also on TT+Mach64 but unlikely to find a solution except writing to current resolution...)
- external player support https://www.atari-forum.com/viewtopic.php?p=449019#p449019
- 8+3 filenames: https://www.atari-forum.com/viewtopic.php?p=448570#p448570, https://www.atari-forum.com/viewtopic.php?p=449407#p449407

Other:
- games to test on TT030: https://www.atari-forum.com/viewtopic.php?p=443323#p443323 & https://www.atari-forum.com/viewtopic.php?p=444589#p444589, updated: https://www.atari-forum.com/viewtopic.php?p=445314#p445314
