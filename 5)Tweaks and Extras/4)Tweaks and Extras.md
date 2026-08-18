# Tweaks and Extras

## Different custom Proton and their versions

There are multiple custom Proton versions forked from the original Valve
Proton. Some of the popular ones are GE-Proton, Proton-CachyOS, and Proton-EM.

### Proton-GE

GE-Proton is a Proton fork by a developer named GloriousEggroll; it is a
custom build upon the latest bleeding-edge Proton Experimental.

Things it contains that Valve's Proton currently does not (from the GE-Proton
GitHub):

1. Additional media foundation patches for better video playback support
2. AMD FSR patches added directly to fullscreen hack that can be toggled with
   `WINE_FULLSCREEN_FSR=1`
3. NVIDIA CUDA support for PhysX and NVAPI
4. Raw input mouse support
5. 'protonfixes' system -- this is an automated system that applies per-game
   fixes (such as winetricks changes, environment variables, Easy Anti-Cheat
   workarounds, overrides, etc.)
6. Various upstream Wine patches backported
7. Various wine-staging patches applied as they become needed
8. NTSync enablement if the kernel supports it.

Repository: <https://github.com/gloriouseggroll/proton-ge-custom>

### Proton-CachyOS
Proton-CachyOS is a Proton fork by the CachyOS team; it often incorporates
GE changes with additional performance optimizations.

### Proton-EM
Proton-EM stays closer to upstream with fresh components than Proton-GE,
which has game-specific patches.

For most users, Proton-GE and Valve's Proton are the recommended Proton
builds.

## General tweaks

## Prime-render-offload

## Game-scope
