# OpenOrbitLab | NTN core

The 5G standalone core and SA tester are pinned Git submodules. The public core export comes from the same source revision as the FRMCS integration checkout. Initialize the two direct dependencies with `git submodule update --init`. DPDK is an optional nested dependency for user-plane builds.

```sh
(cd components/mmt-studio-5g6g-ha && go test ./infra/timers ./platform/config)
cd components/mmt-studio-sa-tester
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
PYTHONPATH="$PWD/libs/pycrate:$PWD/libs:$PWD" python -m pytest -q tests
```

Use Linux, Go 1.25.11, Python 3.12, a C compiler and SCTP development headers. The public tester covers offline protocol checks and includes a registration benchmark for a provisioned AMF. The full satellite test suite is linked on the [integration branch](https://github.com/openOrbitLab/deployment/tree/integration).

[Download the Linux lab](https://github.com/openOrbitLab/deployment/releases/latest)
