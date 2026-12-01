# Technical Notes

## Assignment 2 - Docker and GitHub

### Biggest Docker problem

After installing Docker Desktop, `docker version` showed the client but could not connect to the Docker Engine. I opened Docker Desktop, waited until it displayed `Engine running`, and ran `docker version` again.

This time it showed both the client and server. I then built the image, started the container with Docker Compose, and confirmed that it was healthy and that `/health` returned `{"status":"ok"}`.

### Most important Git and GitHub lesson

My first push returned HTTP 403 because Git used a different GitHub account. I updated the remote URL to specify the repository owner's account, signed in through the browser, and successfully pushed `main`.

I learned to check which account Git uses when a push is denied.

## Assignment 3 - Deployment Challenges

### VPS provider selection

I initially tried Azure for Students. My academic status was verified, but the free subscription was not approved. I also tried Oracle Cloud before successfully creating an AWS Free Plan account with $100 in credits.

### SSH connection timeout

My first SSH connection to the AWS EC2 instance failed with a connection timeout on port 22.

The security group was restricted to my previous public IP address. My internet IP address had changed, so I updated the inbound SSH rule using the My IP option.

I verified the server fingerprint and successfully connected using my private SSH key.

### Docker Buildx issue

The first Docker build failed because the Buildx component was missing. The legacy builder did not support the `--progress` option.

I installed the missing component using:

```bash
sudo apt install -y docker-buildx
```

After that, the Docker image was built successfully without changing the original Dockerfile.

### Public application access

The container was running and healthy, but port 8000 was not initially open to the internet.

I added an inbound TCP rule for port 8000 in the AWS security group while keeping SSH restricted to my IP address.

I opened the application in my browser, added sample tasks, and successfully marked a task as completed.

### Lessons learned

I learned how to configure a cloud VPS, connect using SSH, troubleshoot network access, install Docker tools, and deploy an application using a Docker container with persistent storage.
