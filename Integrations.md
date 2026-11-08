<!-- generated-by: bin/wiki-gen -->

# Integrations

_Git, GitHub, Linear, the web control room, the apps a plan builds, and project setup._

**Up:** [Architecture](Architecture)

**In this section:** [OpenLanes::Vcs](OpenLanes-Vcs) · [OpenLanes::Linear](OpenLanes-Linear) · [OpenLanes::Web](OpenLanes-Web) · [OpenLanes::Apps](OpenLanes-Apps) · [OpenLanes::Setup](OpenLanes-Setup) · [OpenLanes::Skills](OpenLanes-Skills)

______________________________________________________________________

| Namespace                               | Summary                                                                                                                                                                                                                                           |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`OpenLanes::Vcs`](OpenLanes-Vcs)       | Git and GitHub: a checkout per plan, pushing a branch, and reading pull requests.                                                                                                                                                                 |
| [`OpenLanes::Linear`](OpenLanes-Linear) | `.plans` as Linear projects and issues. The folders already are a tracker: a number, a state, a set of pull requests and a document saying why.                                                                                                   |
| [`OpenLanes::Web`](OpenLanes-Web)       | The control room's API server (plan 004, W3, W7): Sinatra on a threaded Puma, bound to 127.0.0.1.                                                                                                                                                 |
| [`OpenLanes::Apps`](OpenLanes-Apps)     | The app a plan builds, run on this machine (plan 012, M12, M13): the processes `.openlanes.yml` declares under `app:`, started in order on ports from 11100, kept ready, restarted when their files change, and shown in the control room's Prev… |
| [`OpenLanes::Setup`](OpenLanes-Setup)   | Gets a machine ready to run the factory (plan 035): the tools in the gem's `Brewfile`, then what brew cannot install.                                                                                                                             |
| [`OpenLanes::Skills`](OpenLanes-Skills) | The agent skills that ship inside the gem, under `skills/`, and the copy that puts them where a coding agent looks for them.                                                                                                                      |
