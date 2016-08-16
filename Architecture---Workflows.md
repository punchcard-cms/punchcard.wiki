# Publishing Workflows

Holmes will have enforceable workflows that determine whether or not something is publish-able.

## Requirements

* Workflows determine if a given content revision is approved to be published
* Defines a user's path when entering data
  * Users of given roles can accept or reject current changes
  * Last state of workflow is published, all others unpublished
* Define roles to send to next stage of path
* All workflows inherit admin {{workflow}} role to allow users with {{owner}} role to assign admins who can delegate role access
* Inherit dashboard views for users of roles
* Load from included or NPM module
* Can enforce sunrise/sunset

## TODO

* Flesh out workflows requirements