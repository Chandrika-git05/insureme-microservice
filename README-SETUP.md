# Post-push setup (on Jenkins EC2)

1. Ensure Jenkins user has an SSH key and that private key is placed at /var/lib/jenkins/.ssh/id_rsa and has correct permissions (600).
2. Ensure the public key is added to the authorized_keys of ubuntu user on 172.31.74.177.
3. Install community.docker collection and required apt packages for Ansible to manage Docker:
   - ansible-galaxy collection install community.docker
4. Add DockerHub credentials in Jenkins (ID: dockerhub-id)
5. Create Pipeline job in Jenkins and point to this repo. Configure webhook from GitHub (push events).
6. Make sure Jenkins user is in docker group: sudo usermod -aG docker jenkins && sudo systemctl restart jenkins

After that, push to master and Jenkins will run the pipeline automatically.