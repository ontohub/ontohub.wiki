
This is our current branching scheme:

* **master** is the stable branch.
* **deployment** merges master and contains a generic capistrano confiration.
* **staging** merges the capistrano configuration and features that are ready to be tested.
* **ontohub.org**, **staging.ontohub.org** and **spaceportal.org** are public installations of Ontohub.


```
                                                               
                         +---------------+                     
                  +----- |    master     | ------+             
                  |      +---------------+       |             
                  |                              |             
                  v                              v             
          +--------------+                +-------------+     +--------------+
          |  deployment  | -------------> |   staging   | <-- | New Features |
          +--------------+                +-------------+     +--------------+
              |       |                          |             
              v       v                          v             
  +-------------+  +-----------------+  +---------------------+
  | ontohub.org |  | spaceportal.org |  | staging.ontohub.org |
  +-------------+  +-----------------+  +---------------------+
                                                               
```

Ressources:
* http://blogpro.toutantic.net/2012/01/02/another-git-branching-model/

