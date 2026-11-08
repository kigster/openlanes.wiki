<!-- generated-by: bin/wiki-gen -->

# Agents and Execution

_Agent definitions, the CLI adapters they run through, and one agent invocation from spawn to after-check._

**Up:** [Architecture](Architecture)

**In this section:** [OpenLanes::Agents](OpenLanes-Agents) · [OpenLanes::Adapters](OpenLanes-Adapters) · [OpenLanes::Execution](OpenLanes-Execution) · [OpenLanes::Spawner](OpenLanes-Spawner) · [OpenLanes::Supervision](OpenLanes-Supervision) · [OpenLanes::Arbitration](OpenLanes-Arbitration) · [OpenLanes::Clock](OpenLanes-Clock)

______________________________________________________________________

| Namespace                                         | Summary                                                                                                                                                                                                                                           |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`OpenLanes::Agents`](OpenLanes-Agents)           | The specialists: their definitions in `agents/*.md`, the registry that loads and filters them, and the roster that reports on them.                                                                                                               |
| [`OpenLanes::Adapters`](OpenLanes-Adapters)       | The coding agents a plan can be handed to: `claude`, `codex`, `pi`, `grok` and `gemini`.                                                                                                                                                          |
| [`OpenLanes::Execution`](OpenLanes-Execution)     | One agent invocation: the child process, its clock, the control file it polls, and the transcript it streams back.                                                                                                                                |
| [`OpenLanes::Spawner`](OpenLanes-Spawner)         | The one place a child process is started, so a spec can start none.                                                                                                                                                                               |
| [`OpenLanes::Supervision`](OpenLanes-Supervision) | The factory's processes (S1–S5 in docs/decisions/decisions-on-factory-start-stop.md): a supervisor that keeps the engine and the web up, the PID file and title each process gives itself, and the checks every reader makes before it trusts or… |
| [`OpenLanes::Arbitration`](OpenLanes-Arbitration) | `arbitrator` (M7, M8, M9): a read-only agent that rules on the rejection cap, appeals, backend-coder-versus-frontend-coder disputes and `review-passed` verdicts at `mvp`.                                                                        |
| [`OpenLanes::Clock`](OpenLanes-Clock)             | A time source, so a spec can move time instead of waiting for it.                                                                                                                                                                                 |
