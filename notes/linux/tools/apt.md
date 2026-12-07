# APT

## What APT needs to Use a Repo?

A repository only works if `apt` knows two things:

1. Where it is: Information specified at `/etc/apt/sources.list.d/` files.
2. Wether to trust it or not: A GPG singing key, so apt can verify that the packages
   haven't tampered with.

Use `add-apt-repository` (native) and `extrepo` (third-party) for managing repositories.
