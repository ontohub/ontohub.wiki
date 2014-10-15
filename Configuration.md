# Serverside

We have 3 Server.

ontohub.org is according to the branch ontohub.org. It is our most stable system.

The second server is staging.ontohub.org. It is the representation of the branch with the same name.
This represents the development state on staging so there are more new features than on ontohub.org but maybe with more bugs.

develop.ontohub.org is the 3rd server. On this we test our feature branches in on a webserver. The state is according to the branch of the same name. There you get the newest features first and but because we are testing some features there might be more bugs on this server than on the other 2.

## Crontabs

the crontab of the user ontohub on the server are looking on our servers like this:

ontohub.org

```
# m h  dom mon dow   command

RAILS_ENV=production
SHELL=/usr/local/rvm/bin/rvm-shell

15 */6  * * *   ~/current/script/rails runner 'SidetiqWorker.new.perform'
```

staging.ontohub.org and develop.ontohub.org

```
# m h  dom mon dow   command

RAILS_ENV=production
SHELL=/usr/local/rvm/bin/rvm-shell

0 *  * * *  ~/current/script/rails runner 'SidetiqWorker.new.perform'

*/2 *  * * *  ~/update_ontohub.sh
```

# Ontohubside

The configuration on the Ontohub application side is to make on a few yaml files.

## ontohub.org

### settings.yaml


```YAML
#
# Project configuration
#
# Environment specific settings can be overridden in:
# /config/settings/<environment>.yml
#

# Name of the installation
name: 'Ontohub'

# Hostname of the installation
hostname: ontohub.org

# Optional asset host for delivery of static files (css, images, javascripts)
# asset_host: assets.example.com

# Sender address for outgoing mail
email: noreply@ontohub.org

# Mail delivery
# http://guides.rubyonrails.org/action_mailer_basics.html#action-mailer-configuration
action_mailer:
  delivery_method: sendmail

# The number of days a user can access
# the website without confirming his account.
allow_unconfirmed_access_for_days: 3

# Limits for displaying file contents and diffs
max_read_filesize: 524_288
max_combined_diff_size: 1_048_576

# Timeout for ontology parsing jobs in hours
ontology_parse_timeout: 6

# Footer links and texts
footer:
  - text: © 2012-2014 Universität Magdeburg and Universität Bremen
  - text: GNU AGPL 3.0
    href: http://www.gnu.org/licenses/agpl-3.0.html
  - text: GitHub
    href: https://github.com/ontohub/ontohub
  - text: About
    href: http://about.ontohub.org

# Delivery of exceptions, disabled by default
exception_notifier:
  enabled: false
  email_prefix: "[ontohub exception]"
  sender_address: "exceptions@ontohub.org"
  exception_recipients:
    - ontohub-exceptions-l@ovgu.de

git:
  verify_url: http://localhost/
  default_branch: 'master'

allowed_iri_schemes:
  - http
  - https
  - file
  - gopher
  - urn

display_head_commit: false
display_symbols_tab: false

external_repository_name: 'External'
fallback_commit_user: 'ontohub_system'
fallback_commit_email: 'ontohub_system@ontohub.org'

format_selection: false

# Possible values for metadata, adapted from OMV
formality_levels:
  - name: vocabulary
    description: "list of words"
  - name: terminology
    description: "list of concepts with definitions"
  - name: taxonomy
    description: "terminology with subsumption hierarchy"
  - name: axiomatization
    description: "ontology with axioms beyond a pure subsumption hierarchy"
    # number of axioms per concept can be displayed

license_models:
  - name: Apple Public Source License (APSL)
    url: http://www.opensource.apple.com/license/apsl/
  - name: Open Software License (OSL)
    url: http://opensource.org/licenses/OSL-3.0
  - name: General Public License (GPL)
    url: http://www.gnu.org/licenses/gpl.html
  - name: IBM Public License (IBM PL)
    url: http://opensource.org/licenses/IPL-1.0
  - name: Common Public License (CPL)
    url: http://www.eclipse.org/legal/cpl-v10.html
  - name: Lesser General Public License (LGPL)
    url: https://www.gnu.org/licenses/lgpl.html
  - name: INTEL Open Source License (INTEL OSL)
    url: http://opensource.org/licenses/Intel
  - name: Modified BSD License (mBSD)
    url: http://opensource.org/licenses/BSD-3-Clause
  - name: Academic Free License (AFL)
    url: http://opensource.org/licenses/AFL-3.0

ontology_types:
  - name: Upper Level Ontology
    description: describes general, domain-independent concepts e.g. space, time
    documentation: http://www.example.com
  - name: Core Ontology
    description: "describes the most important concepts in a specific domain (also: mid-level ontology)"
    documentation: http://www.example.com
  - name: Domain Ontology
    description: describes some domain of the world
    documentation: http://www.example.com
  - name: Application Ontology
    description: describes some domain in an application-dependent manner
    documentation: http://www.example.com

tasks:
  - name: SearchTask
    description: the task characterizes how ontologies are used to refine common keywordbased search algorithms using domain knowledge in form of subsumption relations. Ontology-driven search is usually performed automatically by means of reasoning services handling particular aspects of an ontology representation language.
  - name: AnnotationTask
    description: the ontology is used as a controlled vocabulary to annotate Semantic Web resources. This task includes the usage of a semantically rich ontology for representing arbitrarily complex annotation statements on these resources. The task can be performed manually or (semi-)automatically.
  - name: QueryRewritingTask
    description: complementary to the query formulation dimension, this task applies ontologies to semantically optimize query expressions by means of the domain knowledge (constraints, subsumption relations etc.) The task can be interpreted as a particular art of filtering information. The task is performed automatically; however, it assumes the availability of patterns describing the transformations at query level.
  - name: FilteringTask
    description: the task describes at a very general level how ontologies are applied to refine the solution space of a certain problem, such as information retrieval or personalization. The task is targeted at being performed semi-automatically or automatically.
  - name: IntegrationTask
    description: the task characterizes how ontologies provide an integrating environment, an inter-lingua, for information repositories or software tools. In this scenario the ontology is applied (semi-)automatically to merge between heterogeneous data pools in the same or in adjacent domains.
  - name: QueryFormulationTask
    description: the ontology is used in information retrieval settings as a controlled vocabulary for representing user queries. Usually the task is performed automatically in that the concepts of the ontology is are listed in a query formulation front-end in order to allow users to specifies their queries.
  - name: MediationTask
    description: the ontology is built to reduce the ambiguities between communicating human or machine agents. It can act as a normative model which formally and clearly defines the meaning of the terms employed in agent interactions. In the context of programmed agents, the task is envisioned to be performed automatically.
  - name: ConfigurationTask
    description: the ontology is designed to provide a controlled and unambiguous means to represent valid configuration profiles in application systems. As the aim of the ontology is to support the operationalization of particular system-related processes; this task is performed automatically in that the ontology is processed in an automatic manner by means of reasoners or APIs.
  - name: PersonalizationTask
    description: the ontology is used mainly for providing personalized access to information resources. Individual user preferences w.r.t. particular application settings are formally specified by means of an ontology, which, in conjunction with appropriate reasoning services, can be directly integrated to a personalization component for filtering purposes. The usage of ontologies in personalization tasks might be carried out in various forms, from a direct involvement of the user who manually specifies ontological concepts which optimally describe his preferences, to the ontological modelling of user profiles.
  - name: IndexingTask
    description: in this scenario, the goal of the ontology is to provide a clearly defined classification and browsing structure for the information items in a repository. Again, the task can be performed manually by domain experts or as part of an application in an automatic or semi-automatic way.
  - name: MatchingTask
    description: the goal of matching is to establish links between semantically similar data items in information repositories. In contrast to the previous task, matching does not include the production of a shared final schema/ontology as a result of aggregating the matched source elements to common elements. W.r.t. the automatization level the range varies from manual to fully-automatical execution.
```

### Environment specific overwrites
#### production

```YAML
hostname: "ontohub.org"
exception_notifier:
  enabled: false

git:
  user: 'git'
  group: 'git'
  verify_url: https://ontohub.org/
```

#### development

```YAML
hostname: "localhost:3000"

git:
  verify_url: http://localhost:3000/

display_head_commit: true
```

#### test

```YAML
hostname: example.com
email: noreply@example.com
action_mailer:
  delivery_method: :test
```

## staging.ontohub.org

### settings.yaml

**only the changes will displayed here**

```YAML
# Name of the installation
name: "MyOntohub"

# Hostname of the installation
hostname: staging.ontohub.org

# Optional asset host for delivery of static files (css, images, javascripts)
# asset_host: assets.example.com

# Sender address for outgoing mail
email: noreply@staging.ontohub.org

...

# Footer links and texts
footer:
  - text: Imprint
    href: http://about.ontohub.org/
  - text: Source Code
    href: https://github.com/ontohub/ontohub

...

exception_notifier:
  enabled: false
  email_prefix: "[ontohub staging exception]"
  sender_address: "exceptions@ontohub.org"
  exception_recipients:
    - exception-recipient@example.com

```

### Environment specific overwrites

####production

```YAML 
hostname: "staging.ontohub.org"

display_head_commit: true

git:
  user: git
  group: ontohub
```
#### development

```YAML
hostname: "staging.ontohub.org"

display_head_commit: true

git:
  user: git
  group: ontohub
```

#### test
this is the same on all three machines

## develop.ontohub.org

### settings.yaml

```YAML
# Name of the installation
name: "MyOntohub"

# Hostname of the installation
hostname: example.com

# Optional asset host for delivery of static files (css, images, javascripts)
# asset_host: assets.example.com

# Sender address for outgoing mail
email: noreply@example.com

...

# Footer links and texts
footer:
  - text: Foo Institute
  - text: About
    href: http://about.example.com

...

exception_notifier:
  enabled: false
  email_prefix: "[ontohub exception]"
  sender_address: "exceptions@example.com"
  exception_recipients:
    - exception-recipient@example.com
```

### Environment specific overwrites

#### production

```YAML
hostname: develop.ontohub.org

exception_notifier:
  enabled: false

git:
  user: git
  group: ontohub

display_head_commit: true
```

#### development

```YAML
hostname: develop.ontohub.org

exception_notifier:
  enabled: false

git:
  user: git
  group: ontohub

display_head_commit: true
```

#### test

**the same as the others test environment above**