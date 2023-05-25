https://www.atari-forum.com/viewtopic.php?t=42429 contains occasionally contains an useful hint, let's make a note of them here:
- take a look at default shortcuts in SDL version (I use only CTRL+ALT+A and CTRL+U)
- screen shaking
- DSP-based FLAC decoder (later extend to MP2)
- some of the games contains PSG data for the SN76489 which translates very well to the YM (https://www.atari-forum.com/viewtopic.php?p=442039#p442039)
- quarter resolution for hicolor + hires games; maybe mono output?
- games to test on TT030: https://www.atari-forum.com/viewtopic.php?p=443323#p443323 & https://www.atari-forum.com/viewtopic.php?p=444589#p444589, updated: https://www.atari-forum.com/viewtopic.php?p=445314#p445314
- ctpci support (single buffering only, at least for now and no VBL)
- Graphics::ManagedSurface::setPalette() while scrolling up and down in the game list using keys... (https://www.atari-forum.com/viewtopic.php?p=444236#p444236)
- Scumm::ScummEngine::remapPaletteColor(int, int, int, int) while dig startup
- ~~document "Enable low latency audio mode" (and check its impact)~~ (doesn't seem to help: https://www.atari-forum.com/viewtopic.php?p=445009#p445009)
- how to profile: https://www.atari-forum.com/viewtopic.php?p=443946#p443946
- take a look at https://github.com/mbitsnbites/libsac for wav compression (4b -> 16b)
- Gobliiins: https://www.atari-forum.com/viewtopic.php?p=444994#p444994
- supervidel seems to be broken, at least in asylum
- return to zork is suspiciously slow with audio buffer = 1024: https://www.atari-forum.com/viewtopic.php?p=445642#p445642
- try the testbed for codecs: https://github.com/scummvm/scummvm/pull/4832#issuecomment-1497179364
- check Common::XMLParser::parse() time
- beg_update if aes detected...
- engines based on Graphics::Screen don't have to use my chunky buffer (however
  it may be tricky to detect this situation)
- increase file buffer size with setvbuf or by using
  Common::wrapBufferedWriteStream and disabling stdio buffering
- don't hardcode some of the buffers for cacheing purposes, determine the size
  based on amount of free RAM
- don't hardcode some of the buffers for cacheing purposes, determine the size
  based on amount of free RAM
