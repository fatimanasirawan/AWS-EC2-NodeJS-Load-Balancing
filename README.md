# AWS EC2 Node.js Load Balancing

A hands-on AWS networking and deployment lab demonstrating how an
internet-facing Application Load Balancer (ALB) can route HTTP requests
to two Node.js application servers running on private EC2 instances.

> **Project type:** Learning / practical lab\
> **Cloud platform:** Amazon Web Services (AWS)\
> **Application:** Basic Node.js HTTP server\
> **Status:** Implemented and tested through the ALB DNS endpoint

------------------------------------------------------------------------

## Table of Contents

-   [Project Overview](#project-overview)
-   [Architecture](#architecture)
-   [AWS Resources](#aws-resources)
-   [Network Configuration](#network-configuration)
-   [Security Group Rules](#security-group-rules)
-   [Node.js Application](#nodejs-application)
-   [Deployment and Configuration](#deployment-and-configuration)
-   [Verification and Testing](#verification-and-testing)
-   [Screenshots](#screenshots)
-   [What I Learned](#what-i-learned)
-   [Cleanup and Cost Considerations](#cleanup-and-cost-considerations)
-   [Important Security Notes](#important-security-notes)

------------------------------------------------------------------------

## Project Overview

The objective of this lab was to build a basic AWS network and deploy
two Node.js servers in private subnets. A public Application Load
Balancer receives HTTP requests and forwards them to the registered
backend instances.

A Jump Server (bastion host) in a public subnet provides SSH access to
the private EC2 instances. A NAT Gateway allows instances in the private
subnets to initiate outbound internet connections, for example to
install operating-system packages, without assigning them public IP
addresses.

### Main objectives

-   Create a custom Virtual Private Cloud (VPC).
-   Configure two public subnets and two private subnets.
-   Configure an Internet Gateway, NAT Gateway, and route tables.
-   Launch a Jump Server in a public subnet.
-   Launch two Node.js EC2 instances in private subnets.
-   Configure security groups to control access.
-   Create an Application Load Balancer and target group.
-   Verify that both backend instances are healthy and can respond
    through the ALB.

## Architecture

The lab uses the following traffic flow:

``` text
                         Internet users
                               |
                         HTTP (Port 80)
                               |
                  Application Load Balancer
                     /                 \
             Public Subnet 1       Public Subnet 2
                     \                 /
                      \               /
                       Target Group
                       /           \
              HTTP : 3000       HTTP : 3000
                   /                 \
          Node.js Server 1      Node.js Server 2
          Private Subnet 1      Private Subnet 2
```

Administrative and outbound network paths:

``` text
Administrator
     |
     | SSH (Port 22)
     v
Jump Server (Public Subnet)
     |
     | SSH to private IP
     v
Private Node.js EC2 instances


Private EC2 instances
     |
     | Outbound internet traffic
     v
NAT Gateway (Public Subnet)
     |
     v
Internet Gateway
     |
   Internet
```

The Node.js instances do not need public IPv4 addresses. The ALB
communicates with them over the VPC's private network.

## AWS Resources

  -----------------------------------------------------------------------
  Resource                Name used in this lab   Purpose
  ----------------------- ----------------------- -----------------------
  VPC                     `LoadBalancing-VPC`     Isolated AWS network

  Internet Gateway        `LoadBalancing-IGW`     Internet connectivity
                                                  for public-subnet
                                                  resources

  Public route table      `Public-RT`             Routes internet-bound
                                                  traffic to the Internet
                                                  Gateway

  NAT Gateway             `LoadBalancing-NAT`     Allows private
                                                  instances to initiate
                                                  outbound internet
                                                  connections

  Private route table     `Private-RT`            Routes internet-bound
                                                  traffic from private
                                                  subnets through NAT

  Jump Server             `Jump-Server`           Administrative SSH
                                                  entry point

  Backend instance 1      `Node-Server-1`         First Node.js
                                                  application server

  Backend instance 2      `Node-Server-2`         Second Node.js
                                                  application server

  Target group            `Node-Servers-TG`       Registers the two
                                                  backend instances

  Application Load        `Node-App-ALB`          Receives HTTP requests
  Balancer                                        and forwards them to
                                                  healthy targets
  -----------------------------------------------------------------------

## Network Configuration

The example addressing plan used for this lab:

  Network component   CIDR block
  ------------------- ----------------
  VPC                 `10.0.0.0/16`
  Public Subnet 1     `10.0.1.0/24`
  Public Subnet 2     `10.0.2.0/24`
  Private Subnet 1    `10.0.11.0/24`
  Private Subnet 2    `10.0.12.0/24`

The two public subnets and two private subnets are placed across two
Availability Zones in the same AWS Region.

### Routing

**Public route table (`Public-RT`)**

  Destination     Target
  --------------- ------------------
  `10.0.0.0/16`   Local
  `0.0.0.0/0`     Internet Gateway

Associated with both public subnets.

**Private route table (`Private-RT`)**

  Destination     Target
  --------------- -------------
  `10.0.0.0/16`   Local
  `0.0.0.0/0`     NAT Gateway

Associated with both private subnets.

> This lab uses one NAT Gateway to keep the demonstration architecture
> simple. A single NAT Gateway is not a highly available production
> design: an Availability Zone issue can affect outbound connectivity,
> and cross-AZ traffic may incur additional charges. A production design
> should evaluate NAT Gateways per AZ or other appropriate egress
> architectures.

## Security Group Rules

Security groups act as virtual firewalls for the associated AWS
resources.

  Security group     Inbound type     Port Allowed source
  ------------------ -------------- ------ -----------------------------------
  `Jump-Server-SG`   SSH                22 Administrator's current public IP
  `ALB-SG`           HTTP               80 `0.0.0.0/0`
  `Node-Server-SG`   SSH                22 `Jump-Server-SG`
  `Node-Server-SG`   Custom TCP       3000 `ALB-SG`

Default outbound rules were retained for this lab.

The backend security group permits SSH from the Jump Server security
group and application traffic from the ALB security group. SSH is not
opened to the entire internet on the private instances.

## Node.js Application

Each private EC2 instance runs a small HTTP server that responds with
its own hostname. This makes it possible to identify which backend
handled a request.

### `application/server.js`

``` javascript
const http = require("http");
const os = require("os");

const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain" });
  res.end("Hello from Node.js server: " + os.hostname());
});

server.listen(3000, "0.0.0.0", () => {
  console.log("Node.js server listening on port 3000");
});
```

The server listens on port `3000` and on `0.0.0.0`, allowing it to
accept connections through the instance's network interface, including
requests forwarded by the ALB.

## Deployment and Configuration

The EC2 instances were configured with Ubuntu Server. The Node.js
runtime and application were installed on each private instance.

### 1. Install Node.js and npm

On each private Node.js instance:

``` bash
sudo apt update
sudo apt install -y nodejs npm

node -v
npm -v
```

### 2. Create the application directory

``` bash
mkdir -p /home/ubuntu/node-app
cd /home/ubuntu/node-app
```

### 3. Create `server.js`

Create the file and add the application code shown above:

``` bash
nano server.js
```

### 4. Start the application

For this lab demonstration:

``` bash
nohup node /home/ubuntu/node-app/server.js \
  > /home/ubuntu/node-app.log 2>&1 &
```

### 5. Verify the process and listening port

``` bash
ps aux | grep '[n]ode'
sudo ss -lntp | grep ':3000'
```

### 6. Test locally on each instance

``` bash
curl http://localhost:3000
```

Expected response format:

``` text
Hello from Node.js server: <instance-hostname>
```

The hostname differs between the two EC2 instances.

> The `nohup` command is used here for a simple lab. For production
> workloads, use a service manager such as systemd or an appropriate
> process supervisor, and configure application logging, monitoring, and
> restart behavior.

## Deployment and Configuration of the Load Balancer

### Target group

The target group was configured with:

-   Target type: Instances
-   Protocol: HTTP
-   Port: `3000`
-   VPC: `LoadBalancing-VPC`
-   Health check protocol: HTTP
-   Health check path: `/`
-   Registered targets: `Node-Server-1` and `Node-Server-2`, both on
    port `3000`

### Application Load Balancer

The Application Load Balancer was configured with:

-   Name: `Node-App-ALB`
-   Scheme: Internet-facing
-   IP address type: IPv4
-   VPC: `LoadBalancing-VPC`
-   Subnets: both public subnets
-   Security group: `ALB-SG`
-   Listener: HTTP on port `80`
-   Default forwarding action: `Node-Servers-TG`

## Verification and Testing

The deployment was checked at multiple levels.

### Backend instance checks

Run these commands on each Node.js instance:

``` bash
node -v
ls -la /home/ubuntu/node-app
ps aux | grep '[n]ode'
sudo ss -lntp | grep ':3000'
curl http://localhost:3000
```

### Target group health

In the AWS Console:

1.  Open **EC2 → Target Groups**.
2.  Select `Node-Servers-TG`.
3.  Open the **Targets** tab.
4.  Confirm that both registered instances report **Healthy**.

### Test through the ALB

1.  Open **EC2 → Load Balancers**.
2.  Select `Node-App-ALB`.
3.  Copy its DNS name.
4.  Open the following address in a browser:

``` text
http://<your-load-balancer-dns-name>
```

The response should identify the hostname of the backend Node.js
instance.

Refresh the page and observe the responses. Requests can be served by
either healthy target. The load balancer does not guarantee that every
pair of requests will alternate exactly between the two instances.

## Screenshots

Add your own screenshots to the `screenshots/` folder and use the
filenames below. Remove or rename any entries that you do not include.

  ------------------------------------------------------------------------------------
  Screenshot              Suggested filename                   What it should
                                                               demonstrate
  ----------------------- ------------------------------------ -----------------------
  VPC details             `01-vpc.png`                         VPC name and CIDR

  Subnets                 `02-subnets.png`                     Two public and two
                                                               private subnets

  Routes and NAT          `03-network-routing.png`             Public/private routes
                                                               and NAT Gateway

  EC2 instances           `04-ec2-instances.png`               Jump Server and two
                                                               private Node.js
                                                               instances

  Target group            `05-target-group-healthy.png`        Both backend targets
                                                               healthy

  Load balancer           `06-application-load-balancer.png`   ALB state, listener,
                                                               and scheme

  Node.js verification    `07-node-servers.png`                Application process and
                                                               local curl responses

  ALB browser test        `08-load-balancing-test.png`         Response received
                                                               through ALB DNS
  ------------------------------------------------------------------------------------

Example Markdown to display a screenshot:

``` markdown
![Target group showing healthy instances](screenshots/05-target-group-healthy.png)
```

## What I Learned

Through this practical lab, I gained hands-on experience with:

-   Creating and configuring an AWS VPC and subnets.
-   Understanding the difference between public and private subnets.
-   Configuring Internet Gateway, NAT Gateway, and route tables.
-   Launching EC2 instances in specific subnets.
-   Connecting to private EC2 instances through a Jump Server using SSH.
-   Installing and running a Node.js application on Ubuntu.
-   Configuring security groups for controlled network access.
-   Registering EC2 instances in an ALB target group.
-   Using health checks to verify backend availability.
-   Testing application access through an ALB DNS endpoint.

## Cleanup and Cost Considerations

AWS resources used in this lab may incur charges, including:

-   EC2 instances and attached EBS storage.
-   NAT Gateway usage and data processing.
-   Application Load Balancer usage.
-   Elastic IP / public IPv4 address charges, where applicable.
-   Data transfer.

When the lab is no longer needed, review the resources in the AWS
Console and delete them in a safe order. For example:

1.  Delete the Application Load Balancer.
2.  Delete the target group after it is no longer in use.
3.  Delete the NAT Gateway and wait for deletion to complete.
4.  Release any Elastic IP allocated solely for the lab.
5.  Terminate the EC2 instances.
6.  Delete unused route tables, security groups, subnets, Internet
    Gateway, and VPC after checking dependencies.

Check the current AWS billing dashboard and pricing for your account and
Region. Do not assume that resources are free.

## Important Security Notes

-   Never commit `.pem` private keys, passwords, access tokens, or AWS
    credentials.
-   Do not publish AWS account IDs or sensitive console details.
-   Restrict SSH access to trusted IP addresses and security-group
    sources.
-   Keep the Node.js instances private; do not assign public IP
    addresses just to make SSH access easier.
-   Use HTTPS, managed secrets, least-privilege IAM roles, monitoring,
    and a production process manager for real deployments.

------------------------------------------------------------------------

## Repository Structure

``` text
AWS-EC2-NodeJS-Load-Balancing/
│
├── README.md
├── application/
│   └── server.js
├── architecture/
│   └── architecture-diagram.png
└── screenshots/
    ├── 01-vpc.png
    ├── 02-subnets.png
    ├── 03-network-routing.png
    ├── 04-ec2-instances.png
    ├── 05-target-group-healthy.png
    ├── 06-application-load-balancer.png
    ├── 07-node-servers.png
    └── 08-load-balancing-test.png
```

*This repository documents a learning lab. Adapt the configuration,
availability, security, and operational practices before using a similar
architecture for production.*
