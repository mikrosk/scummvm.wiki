Usability:
- take a look at default shortcuts in SDL version (I use only CTRL+ALT+A and CTRL+U)

To check:
- adding new game (general algorithm: first check available files, then compare?)
- check percentage fllled of screen in addDirtyRects
- NOVA / SDL screen setup routines
- fullscreen blits with SuperBlitter for single/triple-buffering (perhaps also remove direct&single at least for SV because of that)
- tooltips (antoniou79 has worked on it, ask him for advice?) ... maybe better repro with https://www.atari-forum.com/viewtopic.php?p=463449#p463449 ?
- optimize the c2p routines (register reusage...)
- dsp mixer: It should just be necessary to replace makeRateConverter() with a new version, and to move the class declaration for RateConverter_Impl into a separate header if you need to inherit from it.
- optimized path for in:22050 -> out:44100
- custom sample_rate per game rate
- fake_rate (44100 ~= 49170 etc) to avoid resampling (this could also help for aranym if its config file has 44100)
- set null to midi in full: https://bugs.scummvm.org/ticket/14793 (done in 2.8 branch only)
- automatically detect when to copy fullscreen data without middle buffer?
- add some 8+3 mapping to https://github.com/mikrosk/scummvm/blob/7a14a262fc6e2d3ea33956967328975d21fddfc1/common/fs.cpp#L329 ? (teenagent.dat etc ... read about /brUs again, maybe we can apply those rules)
  - https://www.atari-forum.com/viewtopic.php?p=448570#p448570, https://www.atari-forum.com/viewtopic.php?p=449407#p449407
- title placement: https://bugs.scummvm.org/ticket/14774
- the feeble files intro runs fast as hell without speech and without music (https://www.atari-forum.com/viewtopic.php?p=461753#p461753) ... test the file buffer increase (see bellow)
-  mixCallback()'s memset() calls (https://www.atari-forum.com/viewtopic.php?p=462449#p462449)
- eero's somi experiments: https://www.atari-forum.com/viewtopic.php?p=462444#p462444
- if key == 0, use the SV blitting

Profiling:
- how to profile: https://www.atari-forum.com/viewtopic.php?p=443946#p443946
- increase file buffer size with setvbuf or by using Common::wrapBufferedWriteStream and disabling stdio buffering
- rectangle blitting: https://www.atari-forum.com/viewtopic.php?p=449897#p449897
- report (per engine) performance issues in bug tracker (asylum, sherlock ...) (tag those issues with "performance" or similar)
- proc3 (& rle decoder) being bottleneck: https://www.atari-forum.com/viewtopic.php?p=462442#p462442
- HE games have "save ini files" called too often: https://www.atari-forum.com/viewtopic.php?p=462158#p462158
- restrict keyword
- create some simple profiler for one frame (perhaps in the frame limiter class) + rewrite at least some engines with sleep(10) into that
- sanitarium/scummvm easymint vs freemint: https://www.atari-forum.com/viewtopic.php?p=468890#p468890 (video playback in aniplay... https://www.atari-forum.com/viewtopic.php?p=468917#p468917)

Research:
- AGI, Kyra, SCI and SCUMM engines all have separate implementations of PCjr/SN76489 which translates very well to the YM (https://www.atari-forum.com/viewtopic.php?p=442039#p442039)
- take a look at https://github.com/mbitsnbites/libsac for wav compression (4b -> 16b)
- try the testbed for codecs: https://github.com/scummvm/scummvm/pull/4832#issuecomment-1497179364
- in general try the `test` directory
- check atari st (4bpp) and amiga (5/6bpp) games whether they can be handled with a faster c2p?

Possible but unlikely:
- don't hardcode some of the buffers for cacheing purposes, determine the size based on amount of free RAM
- quarter resolution for hicolor + hires games; maybe mono output?
  - similarly, 640x480 games in 320x240? (special c2p required)
- external player support https://www.atari-forum.com/viewtopic.php?p=449019#p449019

Other:
- Playable games: https://www.atari-forum.com/viewtopic.php?p=462012#p462012
