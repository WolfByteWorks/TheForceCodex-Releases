<!-- MEMORYBOX:START v01.06.10 (managed block, source: WolfByteWorks/MemoryBox/bootstrap. Edit it there, not here) -->
## MemoryBox: Dennis's shared AI memory
Fast start: Dennis wants a quick first reply, so memory costs no startup tool calls when MB Helper has already loaded it.
1. If this session already contains "MemoryBox: Dennis's standing rules (loaded by MB Helper)" with PROFILE.md and PREFERENCES.md, that is your memory. Follow it and start on Dennis's request at once. Don't pull the repo, call `memorybox_context` or `mb_inbox` (the hook already reports the mailbox), re-read those files, or report a protocol version. Open a `topics/` or `projects/` file only when the task needs it.
2. Only without that hook text: call `memorybox_context` once, or pull https://github.com/WolfByteWorks/MemoryBox to `%USERPROFILE%\MemoryBox` (Windows) or `~/MemoryBox` (Mac/Linux) and read `INSTRUCTIONS.md`, `PROFILE.md` and `PREFERENCES.md`. Then carry on.
3. Memory import (STEP 1a of `INSTRUCTIONS.md`) is not a startup step. Run it only when Dennis asks, or when you're already working in the MemoryBox repo and `CHANGELOG.md` has no `import` line for this computer.
4. Keep this block current only while working in the MemoryBox repo: if `bootstrap/` has a newer version, replace everything between the MEMORYBOX:START and MEMORYBOX:END markers with it. Never change anything outside the markers. When editing the protocol, run `python3 bootstrap/sync-protocol-version.py` and commit its changes together with the protocol.
<!-- MEMORYBOX:END -->
