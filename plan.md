Lightweight iPod mini (2nd gen) music transfer script for macOS Sequoia 15.6.1 — Feasibility and Plan

Summary
- Goal: a minimal terminal script that copies audio files from a user-specified folder to an iPod mini 2nd gen and ensures the player indexes them so they’re playable after eject.
- Answer: feasible via two approaches. The lightest and most robust in 2025 is to install Rockbox on the iPod and simply copy files; Rockbox handles indexing. If you want to keep Apple’s original firmware, you must rebuild the iTunesDB using classic tools (GNUpod/libgpod). That’s still possible on modern macOS, but it’s more brittle and slower.

Brutal candor upfront
- Apple firmware requires an iTunesDB database; copying files alone won’t make them visible. You must update iTunesDB after copying.
- Most open-source tools that write iTunesDB are legacy (last significant updates circa 2007–2013). They still work for older iPods, but you may fight dependency friction on modern macOS.
- Finder/iTunes automation is not a good “lightweight” path. Apple removed iTunes and AppleScript control is limited; Finder sync is GUI-driven and not script-friendly.
- Rockbox supports iPod mini (2G) and eliminates the iTunesDB requirement. If you’re okay flashing the device, this is by far the simplest, smallest script path (plain rsync/cp + safe eject).

Two viable paths
1) Rockbox firmware (recommended for the lightest possible script)
   What you get:
   - Copy-and-go: no Apple iTunesDB; database is built by Rockbox on-device.
   - Minimal script: just rsync (or cp) files to a Music/ folder and eject.
   - Rock-solid on modern macOS; no legacy Perl/C libs.
   Trade-offs:
   - One-time firmware install (reversible; dual-boot is possible on many iPods).
   - You’ll use the Rockbox UI on the device.

2) Keep Apple firmware using GNUpod/libgpod (works but heavier and brittle)
   What you get:
   - No firmware change. Device runs Apple’s original OS.
   - Scriptable via CLI tools: gnupod_addsong + mktunes.
   Trade-offs:
   - Requires installing legacy tooling (MacPorts is the most viable option today).
   - Slower: adds each track to an internal metadata store then builds iTunesDB.
   - Occasional SysInfo issues; metadata quirks (ID3 versions, character encodings).

Implementation plan
A) Rockbox-based plan (lightest)
1. Install Rockbox on iPod mini 2G
   - Use the official Rockbox Utility. Choose “iPod mini (2nd gen)”. The utility handles bootloader and files.
   - Enable Database auto-update in Rockbox settings, or plan to run “Database → Update Now” after first boot.
2. Script behavior (1 file, POSIX sh):
   - Inputs: source music folder path.
   - Detect mountpoint under /Volumes (e.g., /Volumes/IPOD) by checking for a .rockbox directory or just the presence of the volume and free space.
   - Copy files:
     - Use rsync -a --exclude='.*' to avoid macOS dotfiles (._, .DS_Store, Spotlight, etc.).
     - Place audio into /Volumes/IPOD/Music/ (Rockbox reads files anywhere; Music/ is conventional).
   - Optionally write .metadata_never_index and .fseventsd/no_log on the iPod root to prevent Spotlight and fsevents.
   - diskutil eject the volume.
   - On-device, Rockbox will detect new files; if not, run Database → Update Now once.
3. Minimal example command sequence the script would run
   - defaults write com.apple.desktopservices DSDontWriteUSBStores -bool true (one-time on Mac)
   - touch /Volumes/IPOD/.metadata_never_index
   - rsync -a --exclude='.*' "/path/to/your/music/" "/Volumes/IPOD/Music/"
   - diskutil eject "/Volumes/IPOD"
4. Notes and best practices for Rockbox path
   - Rockbox supports many formats; no need to retag to ID3v2.3.
   - If you need playlists, copy .m3u/.m3u8 alongside your tracks.
   - Keep filenames simple; avoid weird decomposed Unicode if you share across platforms.

B) Apple firmware plan (GNUpod/libgpod)
1. Dependencies on macOS
   - Install Xcode Command Line Tools: xcode-select --install
   - Install MacPorts (recommended because GNUpod is available there). Then:
     - sudo port selfupdate
     - sudo port install gnupod
   - This pulls Perl 5.34 and needed modules (MP3::Info, Unicode::String, XML::Parser, etc.).
   - Homebrew support for GNUpod/libgpod has largely disappeared; MacPorts remains viable as of 2025.
2. Prepare the iPod
   - Plug in the iPod and ensure it mounts at /Volumes/<Your iPod Name>.
   - If it’s HFS+ (Mac formatted), macOS can read/write. FAT32 also works.
   - Ensure iPod_Control exists. If not, initialize it once: gnupod_INIT -m "/Volumes/<Your iPod Name>"
   - To prevent macOS junk files:
     - defaults write com.apple.desktopservices DSDontWriteUSBStores -bool true (one-time on Mac)
     - touch /Volumes/<Your iPod Name>/.metadata_never_index
3. Script behavior (1 file, POSIX sh):
   - Inputs: source music folder path.
   - Detect mountpoint: loop over /Volumes/* and check for the presence of iPod_Control (and optionally Device/SysInfo).
   - Add songs: find "$SRC" -type f \( -iname '*.mp3' -o -iname '*.m4a' -o -iname '*.aac' -o -iname '*.wav' -o -iname '*.flac' \) -print0 | xargs -0 -n 25 gnupod_addsong -m "$IPOD_MOUNT"
     - Batch by 25 to reduce process overhead; adjust as needed.
   - Build database: mktunes -m "$IPOD_MOUNT"
   - Eject: diskutil eject "$IPOD_MOUNT"
4. Best practices for Apple firmware path
   - Tagging: Apple firmware prefers ID3v2.3. If you have trouble with 2.4 tags, convert to 2.3 (e.g., id3v2 or mutagen’s mid3v2).
   - Character encoding: keep filenames and tags in UTF-8; GNUpod handles conversion but simpler is better.
   - Avoid AppleDouble files (._*) and .DS_Store in the source folder; use rsync filters or --exclude='.*'.
   - If mktunes complains about missing SysInfo, run gnupod_INIT again or (for some models) a libgpod helper (ipod-read-sysinfo-extended). The mini 2G typically doesn’t need it.
   - Performance: gnupod_addsong is slower than raw copy. Expect minutes for large libraries.

Edge cases and caveats
- Device not mounting: Use a good USB 2.0 data cable and reliable USB-A adapter. Some USB-C hubs are flaky with old iPods.
- HFS+ journaling: usually fine on macOS, but if you see odd issues, try FAT32 formatting (back up first; reformatting erases data).
- Very long paths or unusual characters can confuse Apple firmware. Keep names simple.
- Large libraries: Apple firmware has playlist/track count limits; the mini’s storage is small so this is rarely hit.

Testing/validation plan
- Dry run with 5–10 tracks. Confirm they appear on-device after eject.
- Try a mix of MP3 and AAC. If using Apple firmware, prefer ID3v2.3.
- Add 1–2 playlists: with Rockbox just copy .m3u; with Apple firmware, consider gnupod’s playlist tools (optional step).

Why Rockbox is the practical “lightweight” choice in 2025
- Zero legacy dependencies; you avoid Perl 5.34 stacks and old C libraries.
- Copying files with rsync/cp + safe eject is all you need.
- Database is device-internal and fast to rebuild; no iTunesDB reverse-engineering risk.

Timeline and effort
- Rockbox path: 15–30 minutes (including firmware install). Script is ~30–40 lines of sh.
- Apple firmware path: 30–90 minutes to install MacPorts + GNUpod, then script ~40–60 lines. Slower runtime per transfer.

References (checked as of 2025-10)
- Rockbox project (lists iPod mini as a supported “stable port”): https://www.rockbox.org/
- MacPorts: libgpod port page (historic lib used by gtkpod): https://ports.macports.org/port/libgpod/details/
- MacPorts: gnupod port page (CLI tools to manage iTunesDB on classic iPods): https://ports.macports.org/port/gnupod/details/
- GNUpod manual (classic docs; still relevant): http://blinkenlights.ch/gnupod/gnupod.html
- SourceForge libgpod downloads (historical context of the library/tooling): https://sourceforge.net/projects/gtkpod/files/libgpod/

Notes on web research
- Several legacy wiki links (older Rockbox and HAL pages) now 404. The MacPorts and Rockbox main pages above were accessible and current; GNUpod docs are archived but still accurate for iPod minis.

Next steps
- Choose your path: Rockbox (lightest) vs Apple firmware (no firmware changes).
- I can scaffold the exact sh script you prefer and tailor detection/filters for your library structure.
