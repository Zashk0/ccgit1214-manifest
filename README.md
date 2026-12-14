# Retired test fixture (ccgit1214)

This repository held one harmless Kubernetes manifest used by a Google Cloud
bug-hunt run (`ccgit1214`) to test whether a Config Controller instance created
with a `gitEndpoint` would sync caller-authored manifests.

**Result: the API accepted `gitEndpoint` at create, but dropped it, and the
field is immutable on update. Nothing was ever synced from this repository.**

The manifests have been removed. The repository is archived and inert.
