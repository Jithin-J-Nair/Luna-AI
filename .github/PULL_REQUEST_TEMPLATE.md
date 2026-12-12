## Summary

<!-- One focused change. Link the issue you opened or claimed. -->

Related issue:

## What changed

## Local checks

This repository has no test suite, linter, or CI workflow. List the commands you actually ran.

- [ ] `python -m py_compile` on each Python file I changed
- [ ] Audio diagnostic, when the change touches devices or capture: `python list_audio_devices.py` and `python mic_test.py` or `python speaker_test.py`
- [ ] `python luna_voice_test.py`, when the change touches that script
- [ ] `py -3.12 luna_orchestrator.py` or `start_luna.bat`, when the change touches the orchestrator or the launcher
- [ ] Browser check of `luna_hud.html` against `ws://localhost:8765`, when the change touches the HUD

Commands and results:

## Checklist

- [ ] I opened or claimed an issue before this PR, or this is a typo / formatting / one-line documentation correction
- [ ] This PR is one focused change
- [ ] Commit messages follow Conventional Commits
- [ ] Branch name is `type/short-description`
- [ ] The code was checked with the commands this repo has, and I wrote the results above
- [ ] No new dependency, or the dependency was discussed in the issue first
- [ ] No secrets, credentials, reference recordings, or personal data
- [ ] No generated or bulk AI-written code that I have not reviewed line by line
- [ ] I left `luna_orchestrator_backup.py` unchanged, unless the issue says otherwise
- [ ] I understand a maintainer must review this PR before merge, and that PRs which ignore these rules may be closed
