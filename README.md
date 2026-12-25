RHEL 10 & K3s Kubernetes Lab
Project Overview
This project demonstrates my hands-on learning and practical experience with Linux system administration and Kubernetes.
I built a Kubernetes lab using Red Hat Enterprise Linux 10 and K3s inside a VirtualBox virtual machine. I deployed an Nginx application, exposed it through a Kubernetes NodePort Service, and tested connectivity.
Technologies Used

    Red Hat Enterprise Linux 10.3
    K3s Kubernetes
    Docker-compatible container workflow (containerd)
    Nginx
    VirtualBox
    Git and GitHub
    SELinux and firewalld

Lab Environment

    CPU: 4 cores
    RAM: 9.5 GB
    Disk: 50 GB
    Operating System: RHEL 10.3

What I Practised

    Linux user and group management
    File permissions and ownership
    Package management with DNF
    Linux services and systemd
    Kernel modules
    SELinux and firewall basics
    Installing and configuring K3s
    Kubernetes nodes, Pods and Deployments
    Exposing applications using NodePort Services
    Troubleshooting Kubernetes image pull errors
    Using Git and GitHub to manage project files

Deployment
I deployed an Nginx application using a Kubernetes Deployment.
The application was exposed using a NodePort Service and tested with curl.
Example commands:

kubectl create deployment web-demo --image=nginx:alpine

kubectl expose deployment web-demo --type=NodePort --port=80

kubectl get nodes
kubectl get pods
kubectl get services

Troubleshooting Experience
During deployment, I encountered an image pull error caused by a typo in the container image name.
Incorrect image:
nginx:apline
Correct image:
nginx:alpine
I corrected the image and used Kubernetes rollout and Pod status commands to check the deployment.
What I Learned
This project helped me develop practical Linux administration and Kubernetes skills, understand how applications are deployed in a cluster, and gain experience troubleshooting real configuration issues.
Future Improvements

    Deploy additional applications.
    Create Kubernetes YAML manifests.
    Add persistent storage.
    Explore Kubernetes Ingress.
    Practise monitoring and logging.
    Automate deployment tasks.

Author
GitHub: Astrozaki122
