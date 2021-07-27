<img src="https://img.shields.io/badge/STATUS-WORK IN PROGRESS-orange?style=flat-square">

## Requirement
* SBC Host: Debian 10 buster.
* Your machine is running on Mac or any Linux distribution (Optional)

## Get start

download the LibreSBC repository source code.
```bash
git clone --depth 1 --branch <tag_name> https://github.com/hnimminh/libresbc.git
```

## Methods
There are multiple methods to install LibreSBC, choose the best one you familiar to:
### Ansible (**recommended**)

### Bash Script

### Docker

### Template Image (specific for cloud infra)


```
cd libresbc/build/ansible
anisble-playbook -i inventories/production playbook/deployment.yml
```