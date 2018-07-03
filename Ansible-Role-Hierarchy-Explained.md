Ref : [Ansible Roles](https://8gwifi.org)
# Ansible Role Hierarchy Explained 

Ansible supports property hierarchy, the ansible variable can be overwritten if the following condition mataches

### Typical Order of Execution is 

* If roles/roletest/tasks/main.yml exists, tasks listed therein will be added to the play
* If roles/roletest/handlers/main.yml exists, handlers listed therein will be added to the play
* If roles/roletest/vars/main.yml exists, variables listed therein will be added to the play
* If roles/roletest/defaults/main.yml exists, variables listed therein will be added to the play
* If roles/roletest/meta/main.yml exists, any role dependencies listed therein will be added to the list of roles