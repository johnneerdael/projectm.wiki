# Applications using projectM

This page contains a (non-exhaustive) list of applications either directly being developed by the core projectM team or
provided by third-party developers.

**Important:** Please note that the core projectM developers can only provide support for applications that are part of
the main project. We cannot give you any advice or technical support for third-party apps.

## Applications provided by the projectM team

These applications are developed by the core projectM team as open-source projects and supported via the gitHub project
pages:

- [Standalone Application](https://github.com/projectM-visualizer/projectm/releases)  
  Available for Windows, macOS and Linux. Requires the latest
  [Microsoft Visual C++ redistributable package](https://docs.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)
  to run on Windows.
- [Steam Release](https://store.steampowered.com/app/1358800/projectM_Music_Visualizer/)  
  Available for Windows, macOS and Linux. It's free and doesn't require Steam to be running. This app is basically the
  same as the standalone version.
- [Standalone Qt Application](https://github.com/projectM-visualizer/projectm/releases)  
  An alternative user interface built with Qt that has a preset playlist manager, preset rating support and a
  configuration dialog. Currently only works on Linux using PulseAudio for retrieving audio data.
- [Music.app Plugin](https://github.com/projectM-visualizer/projectm/releases/)  
  A visualization plug-in for the macOS Music app.

## Applications by third-party developers

This is a list of applications, players and plug-ins using projectM for visualizing audio content, either as a
standalone visualizer or part of a larger application. All these sources are maintained by people not (directly)
involved in projectM core development and some of these apps might even be closed source or commercial products.

- [Brew](https://formulae.brew.sh/formula/projectm)  
  Homebrew package for macOS. Contains the standalone version above. Also comes with the development files.
- [Android Standalone App](https://play.google.com/store/apps/details?id=com.psperl.prjM)  
  Available in the Google Play Store, this app can visualize audio played on most modern Android devices. It is
  available as an ad-supported free version and an ad-free paid version. The apps are being developed and published by
  one of the original projectM authors, Peter Sperl.
- [Android TV / Google TV App](https://play.google.com/store/apps/details?id=com.psperl.projectMTV) (paid)  
  A special Android TV version of the app above, available in the Google Play Store. Developed and published by Peter
  Sperl.
- [ProjectM TV](https://github.com/johnneerdael/projectm-tv) (Android TV / Google TV)  
  Free and open-source (LGPL 2.1) visualizer for Android TV, installed as an APK (no Play Store) and updated through
  GitHub releases. It visualizes the music another app plays on the TV and ships with a curated pack of 9,606 presets
  from the *Cream of the Crop* collection. Built on projectM 4.1.7 with TV-specific work: audio detection that also works
  on NVIDIA SHIELD Dolby output, preset shaders compiled in the background to avoid freezes at preset switches,
  adaptive resolution to hold the frame rate, track title and artist from the playing app, and no network access unless
  optional auto-update is enabled. Includes a fix for projectM's shader translator
  ([#1031](https://github.com/projectM-visualizer/projectm/pull/1031)). Validated on NVIDIA SHIELD TV; other devices
  are untested. Issues go to the [ProjectM TV repository](https://github.com/johnneerdael/projectm-tv/issues).
- [VLC Media Player](https://www.videolan.org/vlc/)  
  Open-source media player for many formats and devices. Uses projectM as a visualization plug-in (not included on all
  platforms though).
- [Kodi](https://kodi.tv/)  
  On most platforms, Kodi comes with a projectM plug-in in the official add-on repository.
- [UltraStar Deluxe](https://usdx.eu/)  
  A free and open source karaoke game for PC, similar to SingStar.
- [Silverjuke](https://www.silverjuke.net/)  
  An open-source jukebox application that uses projectM for added visual appeal, but hasn't seen much activity in the
  last years.
- [Clementine Music Player](https://www.clementine-player.org/)  
  Qt-based cross-platform music player inspired by Amarok 1.4 using projectM to visualize played audio.
- [VCV Rack](https://vcvrack.com/)  
  The open-source Eurorack modular synthesizer simulator for Windows/Mac/Linux. ProjectM comes in two flavours LFMEmbedded and LFMFull that can be added 
  to your account from here (https://library.vcvrack.com/?query=&brand=RPJ&tag=&license=) 
- [Eyedrop Music Visualizer](https://play.google.com/store/apps/details?id=net.protyposis.android.eyedrop) (Android)  
  Android music visualizer powered by projectM 4 and optimized for phones, tablets, and TVs. 
  Supports playback and microphone input visualization. 
  Integrates media controls and now-playing information from most modern media players. Free and ad-free.

If you know of any other application using projectM that's missing in the list, feel free to add it.