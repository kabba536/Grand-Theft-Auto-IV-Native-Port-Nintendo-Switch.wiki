GTA IV (Xbox 360, USA, title update 8) runs natively on a Nintendo Switch as a homebrew NRO, at 20–30 fps in most places with the 25 fps profile. It is a private, non-commercial project: you need your own copy of the game, and no game files are part of it.
The Switch port — the platform layer, the renderer work, the audio work, the performance work and the profiles — was built and tested by the author named above. The approach follows the Need for Speed: Most Wanted Switch port by StevensND, whose measured notes on Horizon, NVK and recompiled code guided many decisions.

• No emulation. The game's PowerPC code is statically recompiled to C++ and compiled for the Switch's ARM CPU. Its GPU commands are read and drawn again with Vulkan, without imitating the Xbox 360 GPU.
• Target hardware: Switch v1 (Erista, 2017), docked. Measured at 1785 / 768 / 1600 MHz (CPU / GPU / memory); the goal is to run well without overclocking.
• Status: playable. The city runs at 12–18 fps while driving and on foot; interiors and the pier run at about 28 fps. Work continues on CPU cost while driving and on one heavy hospital interior.

How it works
The port has three parts:
1. The recompiled game. The Xbox 360 PowerPC code is translated to C++ and compiled for the Switch's ARM CPU. Game logic and streaming run on cores 0–2. The render thread runs the game's Direct3D layer, and its GPU commands are captured as they are written. The XAudio2 audio thread has core 3 to itself.
2. The native renderer. The captured commands go to an assembler thread, which orders the frame, and then to a recorder thread, which turns it into Vulkan commands. Both run one priority step above the game threads. The NVK driver sends the work to the Switch's GM20B GPU, and FSR 1 scales the image up for the TV.
3. Audio. XMA sound is decoded with FFmpeg on its own thread, mixed, and sent to the console's audio output at 48 kHz stereo.
Nothing is emulated: there is no PowerPC interpreter and no imitation of the Xbox 360 GPU or its EDRAM.


Each build fixed what the console logs showed was broken or slowest; newest first. Builds v11–v13 are compiled but not yet measured on the console.

Build | What changed | Problem it solved

v13 | The renderer records a GPU pass profile on its own the first time the GPU is the limit; profiles v2 (shorter view distance, more traffic, more streaming memory) | The hospital interior ran at 9.6 fps even at 640x360, cause unknown; distant buildings cost CPU; textures near the player loaded late

v12 | Direct calls between 98,519 game functions; guest memory without volatile, with a compiler barrier on each of 24,290 loops | CPU cost of the recompiled code, the limit while driving

v11 | Game, renderer and GPU work in parallel (one frame ahead, queue of 3); textures in shared 32 MB blocks; all resolves drawn on the 3D engine; shader compiler tuned for the Switch's memory latency | While driving every stage waited for the one before it; resolves cost 19 ms of a 76 ms GPU frame
25 fps profile | 640x360 with FSR 1, no FXAA, fewer shadow cascades and reflection updates | The GPU took ~76 ms a frame in the city; the city went from 6–13 to 12–18 fps, interiors to ~28

v10 | Renderer threads one priority step above the game threads | They queued behind game threads on Horizon's time-sliced priority

v9 | Texture lock reuse; far clip limit | Repeated texture readbacks; the far plane drew the whole city

v8 | XMA audio decoded on its own thread | Sound cutting out with many sounds at once; now no underruns

v6 | The audio thread prefers core 3 but may move; priority 44 | Pinning it to core 3 only starved it, and the game froze

v5 | Core 3 opened to the game through a patched hbloader (core mask 0xF) | The audio thread took ~85 % of a core shared with the game

v3–v4 | Shadows and sound brought back | Missing shadows; broken sound

v2 | Memory limits fixed | The game ran out of memory

First builds | NVK shader compiler fix; identity texture swizzles; shadow update every frame | Black screen with sound (every pipeline failed to compile); skin and taxis drawn blue; shadows shaking

Known issues

• Driving in the city stays under 20 fps. The CPU is the limit there; v12 is the main attack on it.
• One hospital interior drops to ~10 fps. The GPU is the limit even at 640x360, so the cost does not scale with resolution; v13 records a pass profile there to find it.
• Textures near the player can load late. The 25 fps profile v2 gives streaming more memory and draws less of the far city.
• Low traffic in the performance profiles (0.45 of the console's in the 25 fps profile): a CPU trade-off.
• 640x360 looks soft on a TV, even with FSR 1 sharpening.
• Untested changes: v11–v13 are compiled but not yet measured. Guest memory without volatile (v12) can freeze the game if a wait in the game code is not a loop; it can be turned off with -DGTA4NX_GUEST_NONVOLATILE=OFF.
• First start after a driver change stutters for a few minutes while the shaders are compiled again.
• Launching: start from the Homebrew Menu; the home-menu icon (forwarder) shows an error. Core 3 needs the patched hbl.nsp in atmosphere/.

Credits
The Switch port is the author's work; it stands on these open-source projects.
• StevensND — the Need for Speed: Most Wanted Switch port, the main inspiration and reference for this one.
• ReXGlue — the Xbox 360 recompilation toolkit and runtime.
• danfromtico and NaGaa95 — mesa-switch, the NVK Vulkan driver for Horizon.
• ChanseyIsTheBest — the Sonic Adventure 2 Switch port notes (thread priorities, non-volatile guest memory).
• switchbrew, devkitPro and FFmpeg — libnx, the toolchain, and audio decoding.