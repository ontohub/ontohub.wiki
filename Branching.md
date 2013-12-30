1) According to our branching model, there must be three development branches:
* **master** for the stable version of the code
* **staging** for verifying the reediness of feature release
* **develop** for verifying if features of the current release conflict with each other

Everyone shall commit and push to the feature branch often. Everyone shall merge his/her feature branches into develop by Tuesday noon (but only if tests pass locally in the branch).

2) There must be two deployment branches:
* **ontohub.org** for the version currently deployed in the website
* **staging.ontohub.org** for the version currently deployed in the staging website
* **develop.ontohub.org** for the version currently deployed in the develop website

3) There must be one branch per issue. The name of the branch must be composed of an identifier and a description. The identifier must be the number of the issue in Github. The description must be an action that the final user should be enable to or disabled from doing and must be inspired in the title of the issue.

Hotfixes can be directly introduced into branches (staging). But we suggest to still create an issue-branch (without a github issue identifier) and to create a pull-request, which will be immediately merged by the author.

Overall-Schema:

* **GitHubIssueID-description_of_branch**

Examples
* **134-importing_hets_library**
* **122-deleting_ontologies**

4) Ressources:
* http://blogpro.toutantic.net/2012/01/02/another-git-branching-model/

5) This is our current branching scheme:

* **master** is the stable branch.
* **deployment** merges master contains a generic capistrano confiration.
* **staging** merges the master branch and feature branches that are ready to be tested.
* **ontohub.org**, **staging.ontohub.org** and **spaceportal.org** are public installations of Ontohub.

```
                                                               
          +--------------+                +-------------+     +--------------+
          |    master    | -------------> |   staging   | <-- | New Features |
          +--------------+                +-------------+     +--------------+
                  |                              |             
                  v                              |             
          +--------------+                       |             
          |  deployment  | ----------------+     |             
          +--------------+                 |     |             
              |       |                    |     |             
              v       v                    v     v             
  +-------------+  +-----------------+  +---------------------+
  | ontohub.org |  | spaceportal.org |  | staging.ontohub.org |
  +-------------+  +-----------------+  +---------------------+
                                                               
```
