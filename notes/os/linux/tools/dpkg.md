# dpkg

## pre-remove

Before deleting the package's files, `dpkg` runs a cleanup script called `prerm`. Part
of the script is stopping the package's background program.
