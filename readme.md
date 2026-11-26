# Followed steps

## 1. Creation of ansible.cfg 
Goal : get a tailor-made Ansible configuration for Cloud-1, independant from the global Ansible configuration of the local machine.

## 2. Creation of inventory/hosts.ini
Goal : declare the machines and organize them in groups.

## 3. In ansible.cfg
- Declare the section "default" for general parameters
- Indicate in defaults parameters where the configuration should find its inventory (path to inventory)

## 4. Creation of playbook.yml
Goal : 
- to describe "plays", and each play has "tasks" : print messages (ansible.builtin.debug), create a file (ansible.builtin.file)...
- learn how to declare and use variables instead of simple values in tasks

## 5. Modification of inventory/hosts.ini
- Declare a group, add a machine to group and add how to communicate with said machine

## 6. Generate SSH key specific to this project to reach AWS
- use command: ssh-keygen -t ed25519 -f ~/.ssh/cloud1_ed25519 -C "cloud-1-aws"
- = command <algo> <place> <comment>


## 7. Create E2C instance in AWS console
- be careful with settings, images, ect...

## 8. Connect from local machine to AWS instance via SSH
ssh -i ~/.ssh/cloud1_ed25519 ubuntu@51.44.180.104
<command> <-i xxx : tells which private key to use> <username_created_by_Linux@public_ipv4_of_AWS_instance>
+ answer "yes" (entire word and not "y" only)

## 9. Check python version on the server
- Goal : Ansible needs python on the remote host to execute most of its modules (python --version)

## 10. Declare the AWS server to our invenrtory
- Goal : be able to test connectivity with AWS remote instance with 'ansible cloud_servers -m ansible.builtin.ping' command and use it again later

## 11. Test connectivity with server from ansible
- ansible cloud_servers -m ansible.builtin.ping
- show that ansible can read the inventory, connect via SSH, authenticate with ssh key, execute the remote python module, and get a result !!!
- We now have two machines communicating ; Fedora localhost with Ansible installed and Ubuntu 22.04 AWS instance

## 12. Install docker prerequisite, docker and unsterstand become:true (privilege mode on remote server)
- install ca-certificates, curl and gnupc as "sudo/admin" with become:true
- install official version of Docker with a GPG key : a key that allows us to check the uathneticity and integrity of the downloaded softwares

## 13. Structuration by creating roles
- In Ansible, a role is a set of files organized around a specific responsibility.
- By default, Ansible looks for roles in a directory called roles/, located near the playbook.

# Useful command

ansible-playbook playbook.yml --ask-vault-pass

ansible-inventory --list

ansible-inventory --graph

ansible local -m ansible.builtin.ping

ssh -i ~/.ssh/cloud1_ed25519 ubuntu@15.224.147.251
<command> <-i xxx : tells which private key to use> <username_created_by_Linux@public_ipv4_of_AWS_instance>
+ answer "yes" (entire word and not "y" only)

ansible cloud_servers -m ansible.builtin.ping

ansible-playbook playbook.yml --syntax-check

ansible cloud_servers -m ansible.builtin.command -a "stat -c '%a %n' /tmp/Cloud-1-test-2"

ansible cloud_servers -b -m command -a "docker --version"
ansible cloud_servers -b -m command -a "docker compose version"
ansible cloud_servers -b -m command -a "systemctl is-active docker"
(Quelques explications :
- cloud_servers : cible le groupe de ton serveur distant.
- -b : demande les privilèges administrateur (sudo).
- -m command : utilise le module Ansible qui exécute une commande.
- -a : indique la commande à exécuter sur le serveur.)

ansible cloud_servers -m ping

ansible cloud_servers -b -m stat -a "path=/opt/cloud-1"

ansible-vault view group_vars/cloud_servers/vault.yml
ansible-vault edit group_vars/cloud_servers/vault.yml
ansible-vault view group_vars/cloud_servers/vault.yml

openssl rand -base64 32 #to generate password

ansible-playbook playbook.yml --ask-vault-pass #to lauch ansible playbook with password to vault (for mariadb for instance)

sudo docker compose -f /opt/cloud-1/docker-compose.yml up -d

ansible cloud_servers -b -m command -a "ss -tulpn" --ask-vault-pass #see open ports

ansible-playbook playbook.yml --limit cloud2 --ask-vault-pass #for only second machine aliased as cloud2

ansible -i inventory/hosts.ini cloud1 -m ping #test de ping d'une VM

## Connect via SSH to Cloud3 machine (elastic IP):
ssh -t -i ~/.ssh/cloud1_ed25519 ubuntu@15.188.214.195

## Check for containers
cd ../../opt/cloud-1
sudo docker volume ls

## Docker named volumes

MariaDB data and WordPress files are stored in Docker-managed named volumes:
- `cloud1_mariadb_data`
- `cloud1_wordpress_data`

Each VM configured by this playbook creates its own volumes with these names.
The volumes persist across container replacement, but are not shared between VMs.

```sh
sudo docker volume ls
sudo docker volume inspect cloud1_mariadb_data
sudo docker volume inspect cloud1_wordpress_data
sudo docker inspect cloud-1-mariadb-1 --format '{{range .Mounts}}{{println .Type .Name .Source "->" .Destination}}{{end}}'
sudo docker inspect cloud-1-wordpress-1 --format '{{range .Mounts}}{{println .Type .Name .Source "->" .Destination}}{{end}}'
```