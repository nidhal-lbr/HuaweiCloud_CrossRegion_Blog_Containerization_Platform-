# 🌏 Huawei Cloud Project: Cross-Region Blog Migration & Containerization Platform

**A Discuz-based enterprise blog deployed end to end across two Huawei Cloud regions: a simulated on-premises data center in CN-Hong Kong running the blog on ECS with a self-hosted MySQL 5.7 backend, a containerized target environment in AP-Singapore built on CCE, SWR, and RDS, cross-region connectivity over VPN, a live full + incremental database migration through DRS, and a closing O&M pass with Cloud Eye alarms and SMN notifications.**

This project simulates a company migrating its internal forum to the public cloud to handle rapid service changes flexibly. The Hong Kong region plays the role of the on-premises architecture, while the Singapore region hosts the cloud-native version of the same service — the blog frontend rebuilt as a container image, pushed to SWR, and deployed on a CCE cluster backed by managed RDS. The two regions are stitched together with VPN so the service data can be migrated live from one side to the other with DRS, and the whole thing is monitored through Cloud Eye once running.

---

## 🌐 Why This Project?

Most "lift and shift" demos happen inside a single region and a single VPC, which quietly skips the hardest part of a real migration: the source and target environments live in genuinely different networks, and the data has to cross that boundary without downtime. This project keeps that constraint in scope. The on-premises side is built first and proven working — including the network segmentation, security groups, and ACLs that protect it — before the containerized target even exists. The migration itself is done with DRS in full + incremental mode over a VPN tunnel between regions, verified by posting on the source blog and watching the post appear on the CCE-hosted target. Nothing is assumed to work; every stage is verified before moving to the next.

---

## 🗺️ Network Topology

**(paste screenshot here)**

The environment spans two regions. In **CN-Hong Kong**, `vpc-web` hosts the simulated on-premises data center: the Discuz blog frontend on `ECS-discuz` in `subnet-web`, and its MySQL 5.7 database on `ECS-mysql` in `subnet-db`, with the two subnets isolated from each other by network ACLs. A separate `vpc-test` hosts `ECS-test`, the user-side test host, connected to `vpc-web` through VPC peering. In **AP-Singapore**, `vpc-cce` hosts the containerized target — the `discuz` workload on a CCE cluster fronted by a Service, with `RDS-DB` in `subnet-db` — while `vpc-development` hosts `ECS-development`, the machine used to build and push the container image. VPN gateways interconnect Hong Kong and Singapore, carrying both the DRS migration traffic and the intranet access from `ECS-test` to the CCE-hosted blog.

---

## 🧱 Key Huawei Cloud Services Used

- **VPC + Subnets**: Four VPCs across two regions segmenting web, database, test, development, and container networks.
- **VPC Peering**: Interconnects `vpc-test` with `vpc-web` inside CN-Hong Kong, so the blog can be accessed over private IP.
- **Security Groups + Network ACLs**: Least-privilege rules at both instance level (`sg-web`, `sg-db`) and subnet level (`acl-web`, `acl-db`).
- **ECS (Elastic Cloud Server)**: Hosts the source blog, its database, the test client, and the image build environment.
- **VPN (Virtual Private Network)**: Interconnects CN-Hong Kong and AP-Singapore for migration traffic and intranet access.
- **DRS (Data Replication Service)**: Performs the full + incremental migration of the blog database across regions.
- **RDS (Relational Database Service)**: Managed MySQL 5.7, the target database of the containerized blog.
- **SWR (SoftWare Repository for Container)**: Stores the Discuz container image built on `ECS-development`.
- **CCE (Cloud Container Engine)**: Runs the containerized blog as a Deployment behind a Service.
- **EIP (Elastic IP)**: Public network access for the instances that need it.
- **Cloud Eye (CES)**: CPU alarm rules with escalating severity monitoring all cloud servers in the Hong Kong region.
- **SMN (Simple Message Notification)**: Subscription topic receiving the Cloud Eye alarm notifications.
- **HSS (Host Security Service)**: Host protection enabled on the ECS instances.

---

## 🛠️ Tasks

### 🏗️ Task 1: Deploying the Source Service System in the CN-Hong Kong Region (200 points)

#### Subtask 1: Set up networks for a local data center
Created `vpc-test` (`10.10.0.0/16`, with `subnet-test` `10.10.1.0/24`) and `vpc-web` (`172.16.0.0/16`, with `subnet-web` `172.16.1.0/24` and `subnet-db` `172.16.2.0/24`) in CN-Hong Kong, reproducing the on-premises layout of a frontend network, a database network, and a separate user/test network.

**📷 `1-1-1-vpcweb`** — (paste screenshot here)

**📷 `1-1-2-vpctest`** — (paste screenshot here)

Configured security groups on the principle of least privilege: `sg-web` protecting the frontend service servers (the Discuz blog uses port 80 by default) and `sg-db` protecting the backend database (MySQL 5.7).

**📷 `1-1-3-sgweb`** — (paste screenshot here)

**📷 `1-1-4-sgdb`** — (paste screenshot here)

Added a second layer of defense with network ACLs, `acl-web` and `acl-db`, protecting `subnet-web` and `subnet-db` at the subnet level — so even if a security group rule were misconfigured, the subnet boundary would still hold.

**📷 `1-1-5-aclwebx`** — (paste screenshot here)

**📷 `1-1-6-acldbx`** — (paste screenshot here)

Created the VPC peering connection `peering-test2web` between `vpc-test` and `vpc-web`, with the route tables configured on both sides, so `ECS-test` can reach the blog deployed on `ECS-discuz` using a private IP address.

**📷 `1-1-7-peeringtest2web`** — (paste screenshot here)

#### Subtask 2: Deploy an ECS-hosted database
Created `ECS-mysql` (2 vCPUs, 4 GiB, CentOS 7.6 64bit) in `vpc-web`, with HSS host protection enabled. Added the MySQL Yum repository and installed the MySQL 5.7 community server. One detail worth flagging: the repository's old GPG key fails validation, so the official MySQL 2022 GPG key has to be deleted and re-imported before the install will go through.

**📷 `1-2-1-ecsmysql`** — (paste screenshot here)

Started and enabled the MySQL service, retrieved the temporary root password generated during installation from `/var/log/mysqld.log`, and logged in with it.

**📷 `1-2-2-mysqlstart`** — (paste screenshot here)

Configured the database access permissions, altering the root password and granting `root` remote access from any host (`%`) with grant option — required so the blog frontend on a different subnet can reach the database.

**📷 `1-2-3-mysqlprivilege`** — (paste screenshot here)

#### Subtask 3: Deploy a Discuz-based blog
Created `ECS-discuz` (2 vCPUs, 4 GiB, CentOS 7.6 64bit) in `vpc-web` and installed the Discuz-based blog application by downloading and running the provided installation script.

**📷 `1-3-1-ecsdiscuz`** — (paste screenshot here)

Initialized the blog through the browser at `http://EIP of ECS-discuz`: verified all directories were writable and function dependencies supported, selected a new Discuz! X installation (with UCenter Server), and configured the database connection pointing at the **private IP address of `ECS-mysql`** with the root credentials, then set the forum's admin account.

**📷 `1-3-2-discuzinstall`** — (paste screenshot here)

Verified the blog's functionality by visiting the public address again and logging in with the admin account on the forum page.

**📷 `1-3-3-discuzweb`** — (paste screenshot here)

#### Subtask 4: Access the blog website
Created `ECS-test` (2 vCPUs, 4 GiB, CentOS 7.6 64bit) in `vpc-test` to simulate user access. Since CentOS ships headless, installed the GNOME desktop, set the graphical target as default, and rebooted — then logged in through VNC to get a working browser. One practical note: CloudShell and PuTTY only give you a CLI (PuTTY needs a special plug-in for GUI), so the ECS service's built-in VNC login is the way to go here.

**📷 `1-4-1-ecstest`** — (paste screenshot here)

From Firefox on `ECS-test`, accessed the Discuz main page through the **private IP address** of `ECS-discuz`, proving the VPC peering and routing between `vpc-test` and `vpc-web` worked end to end.

**📷 `1-4-2-discuzweb`** — (paste screenshot here)

---

### 🐳 Task 2: Deploying the Target Service System Using Containers in the AP-Singapore Region (200 points)

#### Subtask 1: Set up a cloud network environment
Created `vpc-cce` (`192.168.0.0/16`, with `subnet-cce` `192.168.1.0/24` and `subnet-db` `192.168.2.0/24`) and `vpc-development` (`10.11.0.0/16`, with `subnet-development` `10.11.3.0/24`) in AP-Singapore, with CIDR blocks chosen to avoid overlapping any of the Hong Kong networks — a hard requirement for the VPN interconnection later. Added least-privilege rules to the `sg-web` and `sg-db` security groups on this side as well.

**📷 `2-1-1-vpccce`** — (paste screenshot here)

**📷 `2-1-2-vpcdevelopment`** — (paste screenshot here)

**📷 `2-1-3-sgweb`** — (paste screenshot here)

**📷 `2-1-4-sgdb`** — (paste screenshot here)

#### Subtask 2: Create a container image for a self-hosted blog
Created `ECS-development` (2 vCPUs, 4 GiB, CentOS 7.6 64bit) in `vpc-development`, then deployed the Docker environment by adding the Docker CE repository and installing `docker-ce`, `docker-ce-cli`, and `containerd.io`. Configured Huawei Cloud image acceleration by adding the SWR mirror to `/etc/docker/daemon.json` and restarting the container engine.

**📷 `2-2-1-ecsdevelopment`** — (paste screenshot here)

**📷 `2-2-2-dockerinfo`** — (paste screenshot here)

Wrote a Dockerfile for the blog frontend based on the `centos:7.6.1810` image from the Huawei Cloud image center. Two details make or break this build: the base image's Yum repository has to be replaced by copying the host's `/etc/yum.repos.d/` (using the CentOS-Base repo file provided by Huawei) into the image and rebuilding the cache, and since `systemctl` cannot be used to start services inside Docker, an `httpd-foreground` script is added, made executable, and set as the container's `CMD` so Apache starts in the foreground when the container boots.

**📷 `2-2-3-dockerfile`** — (paste screenshot here)

Built the image and named it `discuz`, confirming the final image creation status and image list.

**📷 `2-2-4-dockerbuild`** — (paste screenshot here)

Created an SWR organization in the `swr-ict-xx` format (globally unique), connected the local Docker CLI with the login command generated from the console, then tagged and pushed the `discuz` image to that organization.

**📷 `2-2-5-containerimage`** — (paste screenshot here)

#### Subtask 3: Deploy the blog on the target end using containers
Created a CCE Standard Cluster, `cce-web`, in `vpc-cce` (single master, cluster scale of 50 nodes, VPC network model, default node subnet `subnet-cce`), with compute node specifications customized to the service requirements.

**📷 `2-3-1-cce`** — (paste screenshot here)

Created the managed database `RDS-DB` (RDS for MySQL) in AP-Singapore. One version detail that matters: the DB engine version has to be **MySQL 5.7, not 8.0**, to match the source database and keep the Discuz application and the upcoming DRS migration compatible.

**📷 `2-3-2-RDS`** — (paste screenshot here)

Deployed the `discuz` containerized application in `cce-web` as a Deployment with 2 pods, using the Discuz container image uploaded to SWR, exposed through the `discuz-web` Service on container port 80, with the database provided by `RDS-DB`. Checked the instance status after deployment and verified the successful Discuz installation on the container side.

**📷 `2-3-3-discuzworkload`** — (paste screenshot here)

**📷 `2-3-4-discuzweb`** — (paste screenshot here)

#### Subtask 4: Access the web application through an intranet address
`ECS-test` in Hong Kong needs to reach the blog running in the Singapore CCE cluster over private IP, so a classic VPN was created in the Hong Kong region: VPN gateway `VPNGW-vpctest2vpccce` and VPN connection `VPN-vpctest2vpccce01` with a pre-shared key, connecting `vpc-test` (Hong Kong) with `vpc-cce` (Singapore).

**📷 `2-4-1-VPNx`** — (paste screenshot here)

After configuration, verified private connectivity between `vpc-test` and `vpc-cce` with ping from `ECS-test`.

**📷 `2-4-2-ping`** — (paste screenshot here)

From the browser on `ECS-test`, accessed the Discuz main page deployed in the CCE cluster through its intranet IP address — a Hong Kong VM browsing a Singapore-hosted containerized blog entirely over private networking.

**📷 `2-4-3-ccediscuzweb`** — (paste screenshot here)

---

### 🔀 Task 3: Migrating Service Data from CN-Hong Kong to AP-Singapore (100 points)

#### Subtask 1: Prepare the data and network for migration
On `ECS-test`, accessed the source blog on `ECS-discuz` through its private IP and made a blog post — this is the marker that will later prove the migration actually carried the live data across.

**📷 `3-1-1-discuzwebpost`** — (paste screenshot here)

Connected `vpc-web` (Hong Kong) and `vpc-cce` (Singapore) through a VPN for the data migration path, then verified private network connectivity between `ECS-mysql` and `RDS-DB` with ping. One prerequisite easy to miss on a self-hosted source: DRS needs binary logging, so if the source database has no `log_bin` directory and `server-id` is missing, both have to be added under `[mysqld]` in `/etc/my.cnf` — and the `log_bin` directory must be the same as the working directory of the database.

**📷 `3-1-2-ping`** — (paste screenshot here)

#### Subtask 2: Create a data migration task
Created a DRS replication instance, `DRS-data`, in AP-Singapore: network type VPN, migration type **Full+Incremental**, destination DB instance access set to Read/Write, binlog cleanup disabled. Set the migration object to Tables, excluding the list of `pre_common_*`, `pre_forum_*`, `pre_home_*`, `pre_portal_*`, and `pre_ucenter_*` runtime tables that cannot be migrated and must be deselected. Ran the pre-check and proceeded once it reached 100%.

**📷 `3-2-1-DRS`** — (paste screenshot here)

**📷 `3-2-2-DRSmigration`** — (paste screenshot here)

After the migration completed, used the browser on `ECS-test` to access the blog deployed in the CCE cluster through the private network address and confirmed the post made on the source end was synchronized to the destination — the cross-region migration verified with real content, not just a green status icon.

**📷 `3-2-3-ccediscuzmigration`** — (paste screenshot here)

---

### 🔍 Task 4: Managing and Performing O&M on Applications (100 points)

#### Subtask 1: Monitor platform services
Logged in to the Cloud Eye console and reviewed the monitoring information of `ECS-discuz`, then configured alarm rules covering **all cloud servers in the Hong Kong region** with an escalating policy: if the average CPU usage reaches 60%, 70%, 80%, or 90% three consecutive times within 5 minutes, a warning, minor, major, or critical alarm is triggered respectively, with checks every 5 minutes and notifications sent to the SMN subscription topic `discuz-test`.

**📷 `4-2-1-servermonitoring`** — (paste screenshot here)

**📷 `4-2-2-alarmrule`** — (paste screenshot here)

Simulated an alarm event by running a CPU stress loop (`for i in {1..4}; do (while true; do : ; done) & done`) on a CCE compute node to drive its CPU usage up, then confirmed the resulting alarms appeared on the Cloud Eye **Alarm Records** page — closing the loop from metric, to rule, to notification.

**📷 `4-2-3-alarmrecords`** — (paste screenshot here)

---

## ✅ Outcome

The blog platform was migrated across regions end to end: a simulated on-premises data center in CN-Hong Kong was built with segmented VPCs, least-privilege security groups, network ACLs, and VPC peering, running Discuz on ECS against a self-hosted MySQL 5.7 database and verified from a separate test network. The same application was then rebuilt as a container image on a development host, pushed to SWR, and deployed as a 2-pod Deployment on a CCE cluster in AP-Singapore backed by managed RDS. The two regions were interconnected over VPN, the live database was migrated with DRS in full + incremental mode with the source blog's content verified on the destination, and the running environment was placed under Cloud Eye monitoring with severity-tiered CPU alarms delivered through SMN — a complete cross-region migration from on-premises architecture to cloud-native containers.

---

## 🧠 Skills Demonstrated

Multi-region networking (VPC design, VPC peering, VPN interconnection, non-overlapping CIDR planning) · Network security (least-privilege security groups, network ACLs, subnet isolation) · Compute and application deployment (ECS, Discuz/Apache/MySQL stack, GNOME/VNC access) · Database administration (self-hosted MySQL 5.7, remote access privileges, binlog configuration) · Containerization and orchestration (Docker, Dockerfiles, image acceleration, SWR, CCE Deployments and Services) · Managed databases (RDS for MySQL) · Cross-region data migration (DRS full + incremental over VPN, migration object selection, pre-checks, data verification) · Observability (Cloud Eye alarm policies, SMN notifications, stress testing) · Linux administration (Yum repositories, GPG keys, systemd, shell).

---

> ℹ️ *This project is my own hands-on implementation based on the 2025–2026 Huawei ICT Competition (Cloud Track) Regional Final scenario. It documents the work I performed; it is not an official solution.*

---

## ✍️ Author

**Made with 💻 by Nidhal Labri**
🔗 [LinkedIn](https://www.linkedin.com/in/nidhal-labri/)
