# @solidora/_shared-spec
Internal use only

Golden values shared by every language port of the solidora providers. Each scope has its own folder and its own `version` per file:

- [`random/`](random/): PRNG word streams for the random providers.

A language repository pins one commit of this repository and reads only its own scope's files.
