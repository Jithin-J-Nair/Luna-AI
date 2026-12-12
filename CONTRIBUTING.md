# Contributing to Luna

Active development continues in [Luna-AI-v5](https://github.com/Jithin-J-Nair/Luna-AI-v5). This repository is the original Windows voice pipeline. Focused fixes and documentation corrections are welcome. Read this file before you open a pull request.

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Rules

These rules are strict. Maintainers may close a pull request that ignores them. Every pull request needs maintainer review before it is merged.

1. **Open or claim an issue first.** For any non-trivial change, open an issue or comment on an existing one and wait until it is yours. A change is non-trivial when it touches Python, `luna_hud.html`, dependencies, or behavior. Typos, formatting, and one-line documentation corrections may skip the issue.
2. **One focused change per pull request.** Split unrelated edits.
3. **Conventional Commits.** Use a type, an optional scope, and a short imperative subject.

   `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`

   Example: `fix(audio): record the WASAPI device index in the mic test`
4. **Branch names.** `type/short-description`, lowercase and hyphenated, using the same type as the commit. Example: `fix/mic-device-index`.
5. **Build, lint, and test with the commands this repo actually has.** There is no test suite, no linter config, no package build, and no GitHub Actions workflow. Run the checks below on your machine and write the exact commands in the pull request. Claiming a check passed when you did not run it is grounds to close the PR.
6. **No new dependencies without discussion.** Ask in the issue before you add or bump a package. `requirements.txt` is the dependency list. Torch is installed separately, as that file comments.
7. **No secrets, credentials, or personal data.** Do not commit API keys, reference recordings of a real person, memory-cache dumps, or `.env` values. `LUNA_OBSIDIAN_API_KEY` stays in the environment. See [SECURITY.md](SECURITY.md) for vulnerabilities.
8. **No generated or bulk AI-dumped code without review.** If you used a tool to draft a change, review every line yourself before you open the PR. Unreviewed dumps will be closed.
9. **Edit `luna_orchestrator.py`, not the backup.** `luna_orchestrator_backup.py` is an older copy kept in the tree. Do not port a change into both files unless the issue says to.

## Local checks

Run these from the project directory, inside the `venv` created in the README when the check imports third-party packages.

| When you changed | Command |
| --- | --- |
| Any `.py` file | `python -m py_compile <file>` for each file you edited |
| Device selection | `python list_audio_devices.py`, then `python mic_test.py` or `python speaker_test.py` on a machine with that hardware |
| `luna_voice_test.py` | `python luna_voice_test.py` with Ollama serving `qwen3.5:4b` and the CustomVoice stack named in that file |
| `luna_orchestrator.py` or `start_luna.bat` | `py -3.12 luna_orchestrator.py` on Windows with the local models and paths in the README, or `start_luna.bat` after you set `LUNA_DIR` |
| `luna_hud.html` | Open the file in a browser. With the orchestrator running, confirm the page reaches `ws://localhost:8765`. |

`python -m py_compile` checks syntax only. It does not load CUDA, Ollama, or the microphone.

There is no separate lint command. Do not add a linter, formatter, or test runner in the same PR as a product change. Propose that in an issue first.

## Pull requests

Use the pull request template. Link the issue. List the commands you ran and what happened. Maintainer review is required before merge.

## Security

Report vulnerabilities through GitHub **Report a vulnerability**. Do not file them as public issues. Details are in [SECURITY.md](SECURITY.md).
