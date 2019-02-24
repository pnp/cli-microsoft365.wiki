CLI exists over a year now. Over time we picked up some things that we could improve. Here is a list of things that we could consider. Most of them are breaking changes that would lead to a v2.0 of the CLI. At this stage, it's just a list of things that we could consider. Nothing specific is planned yet.

Legend:
- ❌: breaking change
- ✅: non-breaking change

Improvements:
- ❌ align short options across commands for consistency, eg. `-l, --listId` vs. `-i, --listId`
- ❌ review command naming: we have some deprecated names which we could clean up, but perhaps some command names can be shortened as well
- ✅ update documentation to consistently refer to SPSite and SPWeb as site collection and site (rather than site and subsite, subweb or anything alike)

Questions, comments, suggestions? Let's talk @ https://gitter.im/office365-cli/cli