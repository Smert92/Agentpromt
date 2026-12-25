# Game Acceptance / QA Prompt

Test the game as a player and as an engineer.

Check:
- project installs, builds and launches from documented steps
- no critical console/build errors
- core gameplay loop can be completed
- all menus and controls work
- input focus, pause/resume and restart behave correctly
- camera modes transition cleanly
- physics do not tunnel, jitter excessively or launch the vehicle unexpectedly
- terrain collision and surface behavior are reasonable
- graphics settings apply and persist if persistence is implemented
- low-quality fallback works on unsupported hardware
- resolution/HDR claims match actual runtime capabilities
- loading, missing assets and failure states are handled

Create a concise test report. Mark each item PASS, FAIL, BLOCKED or NOT TESTED. Never fabricate results.
