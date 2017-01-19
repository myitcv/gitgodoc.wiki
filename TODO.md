* Support more than just Gitlab webhooks
* Make cross-platform; Linux-only now because of certain syscall attributes
* Support pruning of branches (and therefore shutting down of redundant `godoc` instances)
* Add commit ids to page footers
* Come up with a better approach than HTML re-writing of `href` and `src` attributes
* Tidy up code and complete inline TODOs
* Some sort of strategy for handling a git repo not being available when it comes to do something; backoff?
* Better support for detecting when godoc instance is available... retry backoff?
* Set aggressive no-cache headers
* Add license details for `godoc.org` files that have been used here
* Fix javascript errors