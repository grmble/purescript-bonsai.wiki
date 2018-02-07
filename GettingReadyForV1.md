# purescript-bonsai

* Finish the issues in the (v0.7 milestone)[https://github.com/grmble/purescript-bonsai/milestone/4]

# Demo programs

* Should mention that they won't compile for v0.6
* Polish forms-demo some more, so it can be used in the project page

# Project Page

* Layout from https://purecss.io/layouts/marketing/
* Feature Forms Demo
* Link to Docs, but mention V1.0 Beta
* Bonsai Logo?

# Project Split

* (The Great Package Split of 2018)[https://github.com/grmble/purescript-bonsai/issues/34]

The projects should reference each other by github bower links, no publishing at this point.

READMEs should mention v1.0-beta, no pursuit links

Maybe `purescript-bonsai-events` for event handlers?  Would allow `purescript-bonsai-html` without dependency on `purescript-bonsai`.

Maybe `purescript-bonsai-storage` for Storage API?

# Use, Test, Document

* v1.0-beta branch of `purescript-bonsai-docs`.  Note that these must not be merged into master
  before being reasonably complete - a push to master publishes to Read-the-docs.
* Command playground to experiment with Cmd combinators?

# Release V1.0

For all projects:

* Remove Beta-Info from README, make sure Pursuit Info is up to date
* Update all github dependency links to release versions
* Publish

## Docs

* Remove Beta-Stuff
* Push `purescript-bonsai-docs` to master, this will publish to read the docs


## Project Page

* Remove v1.0-beta Info, link to new `purescript-bonsai-docs`

Demo Projects

* Update `purescript-bonsai-todo`, `purescript-bonsai-forms`, `purescript-bonsai-forms-demo`