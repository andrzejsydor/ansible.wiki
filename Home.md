Welcome to the ansible wiki!

`http://docs.ansible.com/ansible/latest/intro_installation.html`

***
Getting started:

`http://docs.ansible.com/ansible/latest/intro_getting_started.html`

***
Ansible Galaxy:

`https://galaxy.ansible.com`

***
**Run Ansible on localhost:**

`vim /etc/ansible/hosts`

insert:

`[targets]`

`localhost ansible_connection=local`

**Run 'adhoc' command:**

`ansible-playbook helloworld.yml`

**Run 'playbook':**

`ansible all -m shell -a 'echo hello world’`
