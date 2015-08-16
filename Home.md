The original deployments of the dwca-reader-clj project were to https://clojars.org/repo/dwca-reader-clj/. A new repo (https://clojars.org/repo/dwca-reader2-clj/) was made by @tucotuco because there were no group permissions created allowing deployment into that repo. The new repo was deployed with dependencies on the release version 1.20 of the GBIF dwca-reader (http://repository.gbif.org/#nexus-search;gav~org.gbif~dwca-reader~~~~kw,versionexpand), as the earlier SNAPSHOT version disappeared.

## Deploying to clojars

Following are two resources that were essential to set up lein, gpg, and clojars for deployment:

http://bendb.com/how-to-deploy-to-clojars/

http://thornydev.blogspot.fr/2013/03/signing-and-promoting-your-clojure.html
