# Using AWS WAF

## Objective
This project shows how to put a web application firewall in front of a web server in AWS. I built a VPC with public subnets, an internet gateway, and a route table, then launched an EC2 web server behind an Application Load Balancer. I used AWS WAF to block my own IP address, changed the rule to a CAPTCHA challenge, and turned on logging to CloudWatch Logs. Filtering traffic before it reaches an application helps protect public web services.

## Skills Learned
- Building a VPC with public subnets in two Availability Zones
- Connecting a VPC to the internet with an internet gateway and route table
- Launching an EC2 web server and checking it from a browser
- Setting up a target group and an internet-facing Application Load Balancer
- Creating an IP set and a web ACL in AWS WAF to block traffic
- Testing a CAPTCHA action and sending WAF logs to CloudWatch Logs

## Tools Used
- AWS Management Console
- Amazon VPC
- Amazon EC2
- Elastic Load Balancing (Application Load Balancer and target groups)
- AWS WAF
- Amazon CloudWatch Logs

## Steps

### Step 1: Creating a VPC
I created a VPC so my lab resources would have their own private network. I opened the VPC dashboard and clicked Create VPC, then chose VPC only. I named it sid-lab5-vpc and set the IPv4 CIDR block to 10.0.0.0/16. After it was created, I opened the VPC details page to check the name and CIDR block.

![Ref 1: VPC dashboard in the US East (N. Virginia) region. Shows the Create VPC button.](images/ref1.png)
*Ref 1: VPC dashboard in the US East (N. Virginia) region. Shows the Create VPC button.*

![Ref 2: Create VPC form. Shows VPC only selected, the name sid-lab5-vpc, and the 10.0.0.0/16 CIDR block.](images/ref2.png)
*Ref 2: Create VPC form. Shows VPC only selected, the name sid-lab5-vpc, and the 10.0.0.0/16 CIDR block.*

![Ref 3: VPC details page for sid-lab5-vpc. Shows the VPC after it was created.](images/ref3.png)
*Ref 3: VPC details page for sid-lab5-vpc. Shows the VPC after it was created.*

### Step 2: Creating an Internet Gateway
I created an internet gateway so my VPC could connect to the internet. I opened Internet gateways, clicked Create internet gateway, and named it sid-lab5-igw. The new gateway was detached, so I used Actions, then Attach to VPC, and selected sid-lab5-vpc. After I clicked Attach internet gateway, the gateway showed as attached.

![Ref 4: Internet gateways page before creating one. Shows that no internet gateways exist yet.](images/ref4.png)
*Ref 4: Internet gateways page before creating one. Shows that no internet gateways exist yet.*

![Ref 5: Create internet gateway form. Shows the name sid-lab5-igw.](images/ref5.png)
*Ref 5: Create internet gateway form. Shows the name sid-lab5-igw.*

![Ref 6: Internet gateway details page. Shows sid-lab5-igw in the Detached state.](images/ref6.png)
*Ref 6: Internet gateway details page. Shows sid-lab5-igw in the Detached state.*

![Ref 7: Attach to VPC page. Shows sid-lab5-vpc selected.](images/ref7.png)
*Ref 7: Attach to VPC page. Shows sid-lab5-vpc selected.*

![Ref 8: Internet gateway details page. Shows the success message and the state as Attached.](images/ref8.png)
*Ref 8: Internet gateway details page. Shows the success message and the state as Attached.*

### Step 3: Creating Subnets
I created two public subnets in different Availability Zones. I opened Subnets, clicked Create subnet, and selected sid-lab5-vpc. The first subnet was sid-lab5-public-subnet-1a in us-east-1a with 10.0.1.0/24. I added a second subnet, sid-lab5-public-subnet-1b, in us-east-1b with 10.0.2.0/24, and then created both.

![Ref 9: Subnets page before creating subnets. Shows that no subnets exist yet.](images/ref9.png)
*Ref 9: Subnets page before creating subnets. Shows that no subnets exist yet.*

![Ref 10: Create subnet form. Shows the first subnet, sid-lab5-public-subnet-1a, in us-east-1a.](images/ref10.png)
*Ref 10: Create subnet form. Shows the first subnet, sid-lab5-public-subnet-1a, in us-east-1a.*

![Ref 11: Create subnet form. Shows the second subnet added to the form.](images/ref11.png)
*Ref 11: Create subnet form. Shows the second subnet added to the form.*

![Ref 12: Subnets list. Shows the success message and both new subnets.](images/ref12.png)
*Ref 12: Subnets list. Shows the success message and both new subnets.*

### Step 4: Creating a Route Table
I created a route table so my public subnets could send traffic to the internet. I named it sid-lab5-public-RT and linked it to sid-lab5-vpc. Next, I edited the subnet associations and selected both public subnets. Then I added a route for 0.0.0.0/0 that points to sid-lab5-igw and saved my changes.

![Ref 13: Route tables list before creating one. Shows the existing default route table.](images/ref13.png)
*Ref 13: Route tables list before creating one. Shows the existing default route table.*

![Ref 14: Create route table form. Shows the name sid-lab5-public-RT and the VPC selected.](images/ref14.png)
*Ref 14: Create route table form. Shows the name sid-lab5-public-RT and the VPC selected.*

![Ref 15: Route table details page. Shows only the local route.](images/ref15.png)
*Ref 15: Route table details page. Shows only the local route.*

![Ref 16: Subnet associations tab before changes. Shows no explicit subnet associations.](images/ref16.png)
*Ref 16: Subnet associations tab before changes. Shows no explicit subnet associations.*

![Ref 17: Edit subnet associations page. Shows no subnets selected.](images/ref17.png)
*Ref 17: Edit subnet associations page. Shows no subnets selected.*

![Ref 18: Edit subnet associations page. Shows both public subnets selected.](images/ref18.png)
*Ref 18: Edit subnet associations page. Shows both public subnets selected.*

![Ref 19: Route table details page. Shows the success message after the subnet associations were saved.](images/ref19.png)
*Ref 19: Route table details page. Shows the success message after the subnet associations were saved.*

![Ref 20: Subnet associations tab. Shows both public subnets associated.](images/ref20.png)
*Ref 20: Subnet associations tab. Shows both public subnets associated.*

![Ref 21: Edit routes page. Shows the 0.0.0.0/0 route pointing to the internet gateway.](images/ref21.png)
*Ref 21: Edit routes page. Shows the 0.0.0.0/0 route pointing to the internet gateway.*

![Ref 22: Routes tab. Shows the local route and the internet gateway route.](images/ref22.png)
*Ref 22: Routes tab. Shows the local route and the internet gateway route.*

### Step 5: Creating an EC2 Instance
I launched an Ubuntu Server instance named sid-lab5-ec2. I created a new key pair called sid-lab5-ec2-key and placed the instance in sid-lab5-vpc, in a public subnet, with auto-assign public IP turned on. For the firewall, I created a security group with SSH and HTTP rules. I pasted the setup script into User data so the server would install Apache and show a page with its details. After launch, I waited until the instance was Running with both status checks passing, then opened its public IP address in a browser to confirm the web page loaded.

![Ref 23: EC2 home page in the US East (N. Virginia) region. Shows the Launch instance button.](images/ref23.png)
*Ref 23: EC2 home page in the US East (N. Virginia) region. Shows the Launch instance button.*

![Ref 24: Launch an instance page. Shows the name sid-lab5-ec2 and the Ubuntu AMI selected.](images/ref24.png)
*Ref 24: Launch an instance page. Shows the name sid-lab5-ec2 and the Ubuntu AMI selected.*

![Ref 25: Instance type, key pair, and network settings. Shows t3.micro and the sid-lab5-ec2-key key pair.](images/ref25.png)
*Ref 25: Instance type, key pair, and network settings. Shows t3.micro and the sid-lab5-ec2-key key pair.*

![Ref 26: Firewall section. Shows the SSH and HTTP security group rules.](images/ref26.png)
*Ref 26: Firewall section. Shows the SSH and HTTP security group rules.*

![Ref 27: Advanced details section. Shows the setup script pasted into User data.](images/ref27.png)
*Ref 27: Advanced details section. Shows the setup script pasted into User data.*

![Ref 28: Launch success page. Shows the success message for the new instance.](images/ref28.png)
*Ref 28: Launch success page. Shows the success message for the new instance.*

![Ref 29: Instance details page. Shows the instance state as Running.](images/ref29.png)
*Ref 29: Instance details page. Shows the instance state as Running.*

![Ref 30: Browser window. Shows the Apache default page at the instance's public IP address.](images/ref30.png)
*Ref 30: Browser window. Shows the Apache default page at the instance's public IP address.*

![Ref 31: Browser window. Shows the Apache default page at the instance's public IP address, checked again.](images/ref31.png)
*Ref 31: Browser window. Shows the Apache default page at the instance's public IP address, checked again.*

### Step 6: Creating a Target Group
I created a target group named sid-lab5-ec2-tg for instances in sid-lab5-vpc, using HTTP on port 80. On the register targets page, I selected sid-lab5-ec2 and added it as pending. I checked that it appeared under Review targets before creating the group. After I created it, the group showed one registered target.

![Ref 32: Target groups page before creating one. Shows that no target groups exist yet.](images/ref32.png)
*Ref 32: Target groups page before creating one. Shows that no target groups exist yet.*

![Ref 33: Create target group form. Shows the name sid-lab5-ec2-tg and the VPC selected.](images/ref33.png)
*Ref 33: Create target group form. Shows the name sid-lab5-ec2-tg and the VPC selected.*

![Ref 34: Register targets page. Shows sid-lab5-ec2 selected.](images/ref34.png)
*Ref 34: Register targets page. Shows sid-lab5-ec2 selected.*

![Ref 35: Review targets section. Shows the instance as pending.](images/ref35.png)
*Ref 35: Review targets section. Shows the instance as pending.*

![Ref 36: Review and create page. Shows the target group settings before creation.](images/ref36.png)
*Ref 36: Review and create page. Shows the target group settings before creation.*

![Ref 37: Target group details page. Shows sid-lab5-ec2-tg after it was created.](images/ref37.png)
*Ref 37: Target group details page. Shows sid-lab5-ec2-tg after it was created.*

### Step 7: Creating a Load Balancer
I created an internet-facing Application Load Balancer named sid-lab5-lb in sid-lab5-vpc, and I mapped both public subnets. I created a new security group named sid-lab5-ssh-http-sg, then added it to the load balancer. I set the listener to HTTP on port 80 and forwarded it to sid-lab5-ec2-tg. After the load balancer became Active, I opened its DNS name in a browser, but the page timed out. I checked the security group and found that the HTTP rule was missing, so I added it.

![Ref 38: Load balancers page before creating one. Shows that no load balancers exist yet.](images/ref38.png)
*Ref 38: Load balancers page before creating one. Shows that no load balancers exist yet.*

![Ref 39: Create Application Load Balancer page. Shows the name sid-lab5-lb and the internet-facing scheme.](images/ref39.png)
*Ref 39: Create Application Load Balancer page. Shows the name sid-lab5-lb and the internet-facing scheme.*

![Ref 40: Network mapping section. Shows both public subnets selected.](images/ref40.png)
*Ref 40: Network mapping section. Shows both public subnets selected.*

![Ref 41: Create security group page. Shows the name sid-lab5-ssh-http-sg and its inbound rules.](images/ref41.png)
*Ref 41: Create security group page. Shows the name sid-lab5-ssh-http-sg and its inbound rules.*

![Ref 42: Review summary. Shows the load balancer settings before creation.](images/ref42.png)
*Ref 42: Review summary. Shows the load balancer settings before creation.*

![Ref 43: Load balancer details page. Shows sid-lab5-lb in the Provisioning state.](images/ref43.png)
*Ref 43: Load balancer details page. Shows sid-lab5-lb in the Provisioning state.*

![Ref 44: Load balancer details page. Shows the Active state and the HTTP:80 listener marked Not reachable.](images/ref44.png)
*Ref 44: Load balancer details page. Shows the Active state and the HTTP:80 listener marked Not reachable.*

![Ref 45: Browser window. Shows a timeout error at the load balancer's DNS name.](images/ref45.png)
*Ref 45: Browser window. Shows a timeout error at the load balancer's DNS name.*

![Ref 46: Security group details page. Shows two inbound rules after the HTTP rule was added.](images/ref46.png)
*Ref 46: Security group details page. Shows two inbound rules after the HTTP rule was added.*

### Step 8: Creating the WAF
I created an IP set named sid-lab5-myip in US East using IPv4. I entered my own public IP address with /32 at the end, so the rule would apply only to my computer. Next, I created a protection pack (web ACL) named sid-lab5-aws-waf for regional resources in US East. I selected sid-lab5-lb as the resource to protect and added a rule named sid-block-myip, which blocks requests from the IP set. I left the rest of the wizard at its defaults.

![Ref 47: AWS WAF home page. Shows the WAF & Shield navigation.](images/ref47.png)
*Ref 47: AWS WAF home page. Shows the WAF & Shield navigation.*

![Ref 48: Create IP set form. Shows the name sid-lab5-myip and the Regional scope.](images/ref48.png)
*Ref 48: Create IP set form. Shows the name sid-lab5-myip and the Regional scope.*

![Ref 49: Create protection pack page. Shows sid-lab5-lb under Select resources to protect and the sid-block-myip rule.](images/ref49.png)
*Ref 49: Create protection pack page. Shows sid-lab5-lb under Select resources to protect and the sid-block-myip rule.*

![Ref 50: Name and describe section. Shows the logging options at the bottom of the wizard.](images/ref50.png)
*Ref 50: Name and describe section. Shows the logging options at the bottom of the wizard.*

![Ref 51: IP set details page. Shows sid-lab5-myip with my public IP address and the /32 range.](images/ref51.png)
*Ref 51: IP set details page. Shows sid-lab5-myip with my public IP address and the /32 range.*

### Step 9: Verifying the Working of WAF
I opened the load balancer's DNS name in a new tab. At first, the Apache page loaded instead of a block, because the IP set did not match my public IP address yet. I fixed the IP set, and then the same address returned 403 Forbidden. That showed WAF was blocking my IP. Next, I changed the rule action to CAPTCHA. When I refreshed the page, I saw the "Let's confirm you are human" check. I solved the puzzle, and the Apache page loaded.

![Ref 52: Browser window. Shows the Apache page loading through the load balancer before the rule matched my IP address.](images/ref52.png)
*Ref 52: Browser window. Shows the Apache page loading through the load balancer before the rule matched my IP address.*

![Ref 53: Browser window. Shows the 403 Forbidden page from the load balancer's DNS name.](images/ref53.png)
*Ref 53: Browser window. Shows the 403 Forbidden page from the load balancer's DNS name.*

![Ref 54: Browser window. Shows the "Let's confirm you are human" page for the CAPTCHA action.](images/ref54.png)
*Ref 54: Browser window. Shows the "Let's confirm you are human" page for the CAPTCHA action.*

![Ref 55: CAPTCHA puzzle. Shows the image tiles to select.](images/ref55.png)
*Ref 55: CAPTCHA puzzle. Shows the image tiles to select.*

![Ref 56: Browser window. Shows the Apache page after I solved the CAPTCHA.](images/ref56.png)
*Ref 56: Browser window. Shows the Apache page after I solved the CAPTCHA.*

### Step 10: Creating CloudWatch Logs
I created a log group in CloudWatch named aws-waf-logs-lab5. AWS requires WAF log group names to start with aws-waf-logs, so I used that prefix. The new group appeared in the Log groups list, and I opened its details page to confirm it.

![Ref 57: Log groups list. Shows aws-waf-logs-lab5 after it was created.](images/ref57.png)
*Ref 57: Log groups list. Shows aws-waf-logs-lab5 after it was created.*

![Ref 58: Log group details page. Shows the details for aws-waf-logs-lab5.](images/ref58.png)
*Ref 58: Log group details page. Shows the details for aws-waf-logs-lab5.*

### Step 11: Attaching and Viewing CloudWatch Logs to the WAF
I turned on logging for the web ACL. I clicked Enable in the Logging section and chose Amazon CloudWatch Logs as the destination. Then I selected the aws-waf-logs-lab5 log group. The redacted fields for HTTP method, URI path, and query string were already checked, so I saved the settings. After I saved, I saw a success message. Finally, I opened the log group and checked its log streams to see the requests WAF had recorded.

![Ref 59: Configure logging page. Shows that no logging destination is selected yet.](images/ref59.png)
*Ref 59: Configure logging page. Shows that no logging destination is selected yet.*

![Ref 60: Configure logging destination panel. Shows aws-waf-logs-lab5 selected and the redacted fields checked.](images/ref60.png)
*Ref 60: Configure logging destination panel. Shows aws-waf-logs-lab5 selected and the redacted fields checked.*

![Ref 61: Configure logging page. Shows the success message after logging was configured.](images/ref61.png)
*Ref 61: Configure logging page. Shows the success message after logging was configured.*

![Ref 62: Log streams tab for aws-waf-logs-lab5. Shows a log stream with recorded events.](images/ref62.png)
*Ref 62: Log streams tab for aws-waf-logs-lab5. Shows a log stream with recorded events.*

### Conclusion
In this lab, I built a web setup in AWS, starting with a VPC, an internet gateway, two public subnets, and a route table. I launched an EC2 instance, placed it behind a target group and an Application Load Balancer, and protected the load balancer with AWS WAF. My rule blocked my own IP address, which returned 403 Forbidden, and I tested the CAPTCHA action as well. I also turned on logging to CloudWatch so I could see the requests WAF recorded. This lab showed me how WAF can filter traffic before it reaches an application, and how logs help me check what it is doing.
