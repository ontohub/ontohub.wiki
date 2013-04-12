
This is our current branching scheme:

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

Ressources:
* http://blogpro.toutantic.net/2012/01/02/another-git-branching-model/

