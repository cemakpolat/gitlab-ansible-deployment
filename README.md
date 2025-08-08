# GitLab Ansible Deployment

This project deploys GitLab on a single VM using Ansible code. It provides deploy, clean and backup features.

To deploy the project:

```ansible-playbook -i inventory.ini gitlab-playbook.yml```

To backup

```ansible-playbook -i inventory.ini gitlab-backup.yml```

To clean all

```ansible-playbook -i inventory.ini gitlab-cleanup.yml```

