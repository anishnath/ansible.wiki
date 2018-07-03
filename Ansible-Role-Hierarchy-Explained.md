Ref : [Ansible Roles](https://8gwifi.org)
# Ansible Role Hierarchy Explained 

Ansible supports property hierarchy, the ansible variable can be overwritten if the following condition mataches

### Typical Order of Execution is 

* If roles/roletest/tasks/main.yml exists, tasks listed therein will be added to the play
* If roles/roletest/handlers/main.yml exists, handlers listed therein will be added to the play
* If roles/roletest/vars/main.yml exists, variables listed therein will be added to the play
* If roles/roletest/defaults/main.yml exists, variables listed therein will be added to the play
* If roles/roletest/meta/main.yml exists, any role dependencies listed therein will be added to the list of roles

Lets Begin the Test 

```
[ansible@controller roles]$ cat roletest/defaults/main.yml 
first: coming default main
[ansible@controller roles]$ cat roletest/vars/main.yml 
first: 'coming from vars main'
[ansible@controller roles]$ 
```

The tasks/main.yml file 
```
[ansible@controller roles]$ cat roletest/tasks/main.yml 
---
  - debug:
      msg: "{{first}}"
```

The Role Test Playbook 
```
[ansible@controller opt]$ cat roletest.yml 
- hosts: localhost
  vars:
     - first: "Coming from Main"
  roles:
     - { role: roletest }
```

Running the playbook, In the first example the **first** variable is loaded from the **roletest/vars/main.yml** file
```
[ansible@controller opt]$ ansible-playbook roletest.yml 
TASK [roletest : debug] *****************************************************************************************
ok: [localhost] => {
    "msg": "coming from vars main"
}

PLAY RECAP ******************************************************************************************************
localhost                  : ok=2    changed=0    unreachable=0    failed=0 
```

Now remove this variable **first** from the **roletest/vars/main.yml** file and re-run the playbook 

This time variable is picked from **roletest/defualt/main.yml**

```
TASK [roletest : debug] *****************************************************************************************
ok: [localhost] => {
    "msg": "coming default main"
}
```

## Overriding Property 

create variable **first** in the **group_vars/all.yml ** and re-run the Playbook 
```
[ansible@controller opt]$ cat group_vars/all.yml 
first: "Inside groupvar"
```

On the Playbook run this property is overridden 

```
TASK [roletest : debug] *****************************************************************************************
ok: [localhost] => {
    "msg": "coming from groupvar"
}
```

### Placing This property in the Inventory Hosts 
```
[local]
localhost first="Coming from Inventroy"
```
Run the Ansible Playbook you will be notice inventory property is given with max priority
```
TASK [roletest : debug] *****************************************************************************************
ok: [localhost] => {
    "msg": "Coming from the Inventory"
}
```

### overriding all property 
In this example we will be passing the variable in the Ansible main 

```
[ansible@controller opt]$ cat roletest.yml 
- hosts: localhost
  vars:
     - first: "Coming from Main run"
  roles:
     - { role: roletest }
```

After running the Playbook, this sensible variable **first** has picked up the Max priority 
```
TASK [roletest : debug] *****************************************************************************************
ok: [localhost] => {
    "msg": "Coming from Main run"
}
```
