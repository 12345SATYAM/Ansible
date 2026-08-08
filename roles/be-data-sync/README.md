##check for ansible error
ansible-lint .
ANSIBLE_ROLES_PATH="$PWD/roles" ansible-playbook playbooks/playbook-data-sync.yml --syntax-check

ANSIBLE_ROLES_PATH="$PWD/roles" ansible-playbook playbooks/playbook-data-sync.yml --list-tasks

ANSIBLE_ROLES_PATH="$PWD/roles" \
ansible-playbook playbooks/playbook-data-sync.yml \
--list-tasks --tags install

ANSIBLE_ROLES_PATH="$PWD/roles" \
ansible-playbook playbooks/playbook-data-sync.yml \
--list-tasks --tags deploy