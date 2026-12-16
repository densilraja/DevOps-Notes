# DevOps Notes

My notes from learning DevOps basics on AWS: Linux administration on an EC2 Ubuntu server,
Docker commands, and load balancing.

## Contents

| File | What's inside |
| --- | --- |
| [Docker Commands.txt](Docker%20Commands.txt) | About 55 Docker commands in a table, each with a one-line description: images, containers, logs, `exec`, copying files in and out, `commit`, tagging and pushing to Docker Hub, cleanup |
| [Linux Commands.txt](Linux%20Commands.txt) | A recorded terminal session on an Ubuntu EC2 instance: files and directories, permissions (`chmod`, `chown`), processes (`ps`, `top`, `kill`), disk and memory (`df`, `du`, `free`, `lsblk`), networking (`ifconfig`, `ss`, `netstat`, `ping`, `traceroute`, `nslookup`, `curl`), package management with `apt`, and installing Nginx and Apache Tomcat |
| [EC2 & Docker Load Balancer.png](EC2%20%26%20Docker%20Load%20Balancer.png) | Comparison of an AWS load balancer (traffic across EC2 instances) and a Docker load balancer such as NGINX (traffic across containers), with a side-by-side table |
| [Load Balancer.png](Load%20Balancer.png) | AWS request flow: Route 53, Application Load Balancer, target group with health checks, Auto Scaling group and launch template |

## Topics covered

- Linux file system, users and permissions
- Process, disk, memory and network troubleshooting
- Installing and running web servers (Nginx, Tomcat) on EC2
- Docker images and containers, and publishing images to Docker Hub
- Load balancing on AWS (ALB, target groups, Auto Scaling) and with containers (NGINX, HAProxy, Traefik)

## Related projects

- [Spring_Deploy_EC2_VPC_Jenkins](https://github.com/densilraja/Spring_Deploy_EC2_VPC_Jenkins): a Spring Boot app deployed in a custom VPC with a Jenkins pipeline
- [spring_deploy_EC2_RDS](https://github.com/densilraja/spring_deploy_EC2_RDS): a Spring Boot app on EC2 with Amazon RDS
- [war-Static-Webpage](https://github.com/densilraja/war-Static-Webpage): a Maven WAR used for Tomcat deployment practice
