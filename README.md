
# Hands-On ZPA Deployment: Zero Trust App Access with AWS, SAML IdP & App Connector

A hands-on implementation where I set up Zero Trust Network Access (ZTNA) using **Zscaler Private Access (ZPA)** to securely publish a private internal web server running on AWS without exposing any open inbound ports or public IP addresses.

---

## 📌 Architecture & Traffic Flow

```text
+---------------------------------------------------------------------------------------------------+
|                                            AMAZON VPC                                             |
|                                                                                                   |
|  +-------------------------------------+          +--------------------------------------------+  |
|  |     Private Subnet (App Tier)       |          |      Private Subnet (Connector Tier)       |  |
|  |                                     |          |                                            |  |
|  |  +-------------------------------+  |          |  +--------------------------------------+  |  |
|  |  |       EC2: NGINX Server       |  |          |  |       EC2: ZPA App Connector         |  |  |
|  |  |  • IP: 10.0.2.15              |  |          |  |  • IP: 10.0.1.20                     |  |  |
|  |  |  • Port: TCP 80               |  |          |  |  • Outbound TLS 443 only             |  |  |
|  |  |  • FQDN: app.internal.corp    |  |          |  |  • Provisioned via Enrollment Key    |  |  |
|  |  +---------------+---------------+  |          |  +-------------------+------------------+  |  |
|  +------------------|------------------+          +----------------------|---------------------+  |
|                     |                                                    |                        |
|                     +============= [ Private Subnet Route ] =============+                        |
|                                                                          |                        |
|                                                                          v (Outbound Only)        |
|                                                                +--------------------+             |
|                                                                |    NAT Gateway     |             |
+----------------------------------------------------------------|---------|----------|-------------+
                                                                           |
                                                                           v
+------------------------+      SAML 2.0 Auth Assertion          +--------------------+
|    SAML 2.0 Identity   | <===================================> | Zscaler ZPA Cloud  |
|     Provider (IdP)     |     (Group & User Claims Check)       | (Broker / Control) |
+------------------------+                                       +----------+---------+
            ^                                                               ^
            | 1. User Authenticates (SSO)                                   | 2. End-to-End Micro-Tunnel
            v                                                               v
+-------------------------------------------------------------------------------------+
|                  Zscaler Client Connector (Authenticated User Session)              |
+-------------------------------------------------------------------------------------+

```
### Core Architecture Logic

No Inbound Attack Surface: The App Connector only dials outbound over TLS (port 443) through the AWS NAT Gateway to the Zscaler Broker. No inbound firewall ports or public IPs are assigned to the backend.
Identity-First Access: Traffic is brokered only after successful SAML 2.0 authentication and authorization group checks.
### Granular Application Segmentation:
 Access is restricted specifically to app.internal.corp:80 rather than routing users onto the entire AWS VPC subnet.
### What I Built & Configured
AWS Networking: Deployed a custom VPC with multi-tier subnets, Route Tables, an Internet Gateway, and a NAT Gateway for secure outbound egress.
### Security Group Hardening:
App Connector SG: Allowed None on Inbound; allowed Outbound TCP 443 (to Zscaler cloud) and TCP 80 (to App tier).
NGINX App SG: Locked down Inbound TCP 80 to accept connections only originating from the App Connector's internal IP.
Internal DNS: Mapped internal domain name app.internal.corp to resolve internally across instances without public DNS exposure.
### SAML 2.0 IdP Integration:
 Configured an Identity Provider federation in ZPA to parse user identity and group memberships before granting application access.
### ZPA Policy Build:
Created the App Connector Group and assigned geographical and ### DNS settings.
Defined Server Groups and linked the backend NGINX server.
Configured Application Segments for app.internal.corp:80.
Wrote Access Policies restricting access exclusively to authenticated SAML engineering groups.
Configured Client Forwarding rules and Session Timeout policies (12h re-auth, 30m idle timeout).
### Practical Implementation Steps
1. NGINX Backend Server Setup (Private Subnet)
# Install and launch web service
sudo yum update -y
sudo yum install -y nginx
sudo systemctl enable --now nginx

### Deploy test web application

echo "<h1>ZPA Protected Internal Web Service</h1>" | sudo tee /usr/share/nginx/html/index.html

# Verify service is listening locally on port 80
ss -tulpn | grep :80
2. ZPA App Connector Deployment & Registration
# Install App Connector package on dedicated Linux instance
sudo yum install -y zpa-connector

# Stop service before injecting provisioning key
sudo systemctl stop zpa-connector

# Apply provisioning key generated from ZPA Admin Portal
sudo touch /opt/zscaler/var/provision_key
sudo chmod 600 /opt/zscaler/var/provision_key
echo "PASTE_ZPA_PROVISIONING_KEY_HERE" | sudo tee /opt/zscaler/var/provision_key

# Start service and register with Zscaler Cloud
sudo systemctl daemon-reload
sudo systemctl enable --now zpa-connector

# Verify connector registration and live broker connection
sudo systemctl status zpa-connector
tail -f /opt/zscaler/var/log/zpa-connector/zpa-connector.log
3. ZPA Admin Policy Matrix
Policy ComponentConfigured ObjectValues / Logic Applied
IdP ConfigurationEnterprise-SAML-IdPSAML 2.0 integration for user authentication & group attributes
App Connector GroupAWS-VPC-Connector-GroupHealth reporting enabled, local DNS resolution
Server GroupAWS-NGINX-Backend-GroupBound to SRV-NGINX-01 (10.0.2.15)
Application SegmentInternal-NGINX-AppFQDN: app.internal.corp, Port: TCP 80
Access PolicyAllow-Corporate-UsersAction: Allow IF User is in SAML Group Engineering
Timeout PolicyStandard-Workday-TimeoutRe-authentication: 12 Hours | Idle: 30 Mins
Client ForwardingZPA-Forwarding-RuleIntercept traffic and route through Zscaler Client Connector
Testing & Verification
Test 1: SAML Authenticated User Access (Expected: HTTP 200 via ZPA)
# From an endpoint authenticated via Zscaler Client Connector
curl -I [http://app.internal.corp](http://app.internal.corp)

Test 2: Direct Network Isolation Check (Expected: Request Times Out / Unreachable)
Test 3: Connector Outbound TLS Session Check
# Verify active outbound control connection to Zscaler Cloud Broker
ss -antp | grep 443

### Skills & Tools Demonstrated

Zero Trust & Identity: Zscaler Private Access (ZPA), SAML 2.0 IdP Integration, Identity-Based Access Control, App Connector Lifecycle, ZTNA Architecture, Zero Inbound Attack Surface.
Cloud & Networking: Amazon AWS (EC2, VPC, Route Tables, NAT Gateways, Security Groups), DNS Resolution, TCP/IP.
Systems & Web Services: Red Hat Enterprise Linux / Amazon Linux, NGINX Web Server, Systemd, Linux Service Troubleshooting.