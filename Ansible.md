| Task | Command |
| -----| ------- |
| Adhoc Commands | ansible -i inventory -a '<UNIX_COMMAND>'  <br/> ansible -i inventory -m shell -a '<SHELL_COMMAND>' |
| Run playbook on default inventory | ansible-playbook playbook.yml |
| List hosts in the inventory | ansible-playbook playbook.yml --list-hosts|
| List available tags in the playbook | ansible-playbook playbook.yml --list-tags|
| One-step at a time:confirm each task before running  | ansible-playbook playbook.yml --step |
| Run playbook with parallel forks (default fork value: 5)| ansible-playbook playbook.yml -f <NUMBER> |
| Playbook syntax check | ansible-playbook playbook.yml --syntax-check |
| Run on given inventory | ansible-playbook -i inventory playbook.yml |
| Run on given host <br/> Note: Make sure to set hosts to all in playbook| ansible-playbook -i "hostname," playbook.yml |
| Run using given User ID and Password will be prompted | ansible-playbook playbook.yml -u \<USERID> -k |
| Run using given User ID | ansible-playbook playbook.yml -e 'ansible_user=\<USERID> |
| Limit hostname or groupnames in inventory | ansible-playbook playbook.yml --limit \<HOSTNAME/GROUPNAME> |
| Exclude hostname or groupnames in inventory | ansible-playbook playbook.yml --limit '!<HOSTNAME/GROUPNAME>' |
| Run only given Tags Tasks <br/> "always" tag run by default | ansible-playbook playbook.yml --tags tag1,tag2 |
| Skip given tasks | ansible-playbook playbook.yml --skip-tags tag1 |
| Run playbook with SUDO_USERID | ansible-playbook playbook.yml -u \<USERID> --become-user \<SUDO_USERID> -K |
| Vault password | ansible-playbook playbook.yml --ask-vault-pass <br/> ansible-playbook.yml --vault-password-file=\<PATH_TO_VALUT_PASS_FILE> |
| Config Check | ansible-config dump --only-changed |
| Inventory Check | ansible-inventory -i inventory --list |