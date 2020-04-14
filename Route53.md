
1. You are an IT Consultant for an advertising company and are currently working on a proof of concept project that automatically provides SEO analytics for their clients. Your company has a VPC in AWS that operates in dual-stack mode in which IPv4 and IPv6 communication is allowed. You deployed the application to an Auto Scaling group of EC2 instances with an Application Load Balancer in front that evenly distributes the incoming traffic. You are ready to go live but you need to point your domain name (tutorialsdojo.com) to the Application Load Balancer.    In Route 53, which record types will you use to point the DNS name of the Application Load Balancer? (Choose 2) 

A) Non-Alias with a type “A” record set 
B) Alias with a type “AAAA” record set 
C) Alias with a type “CNAME” record set
D) Alias with a type “A” record set E) Alias with a type of “MX” record set

Options B and D are correct. To route domain traffic to an ELB load balancer, use Amazon Route 53 to create an alias record that points to your load balancer. An alias record is a Route 53 extension to DNS. It's similar to a CNAME record, but you can create an alias record both for the root domain, such as techrad.io, and for subdomains, such as portal.techrad.io. (You can create CNAME records only for subdomains.) To enable IPv6 resolution, you would need to create a second resource record, techrad.io ALIAS AAAA -> myelb.us-west-2.elb.amazonnaws.com, this is assuming your Elastic Load Balancer has IPv6 support.

Option C is incorrect because you can't create a CNAME record at the zone apex. For example, if you register the DNS name techrad.io, the zone apex is techrad.io. Option E is incorrect because an MX record is primarily used for mail servers. It includes a priority number and a domain name, for example: 10 mailserver.techrad.io.

2. A client is hosting their company website on a cluster of web servers that are behind a public-facing load balancer. The client also uses Amazon Route 53 to manage their public DNS.    How should the client configure the DNS zone apex record to point to the load balancer? 
A) Create an A record pointing to the IP address of the load balancer. 
B) Create a CNAME record pointing to the load balancer DNS name. 
C) Create an alias for CNAME record to the load balancer DNS name. 
D) Create an A record aliased to the load balancer DNS name.

Answer to Q7: D Go back to Question 7 Route 53's DNS implementation connects user requests to infrastructure running inside (and outside) of Amazon Web Services (AWS). For example, if you have multiple web servers running on EC2 instances behind an Elastic Load Balancing load balancer, Route 53 will route all traffic addressed to your website (e.g. www.techrad.io) to the load balancer DNS name (e.g. elbmywebsite123.elb.amazonaws.com).

 Additionally, Route 53 supports the alias resource record set, which lets you map your zone apex (e.g. techrad.io) DNS name to your load balancer DNS name. IP addresses associated with Elastic Load Balancing can change at any time due to scaling or software updates. Route 53 responds to each request for an Alias resource record set with one IP address for the load balancer. 

Option A is incorrect. You should be using an Alias record pointing to the DNS name of the load balancer since the IP address of the load balancer can change at any time. 
Option B and 3 are incorrect because CNAME records cannot be created for your zone apex. You should create an alias record at the top node of a DNS namespace which is also known as the zone apex. For example, if you register the DNS name techrad.io, the zone apex is techrad.io. You can't create a CNAME record directly for techrad.io, but you can create an alias record for techrad.io that routes traffic to www.techrad.io.

Question 16: You are working as a Junior Solutions Architect where you are responsible in enhancing the availability and durability of the database instances in your VPC.  Your company has a Multi-AZ RDS instance in the ap-northeast-1 region. If a storage volume on the primary instance fails in a Multi-AZ deployment, Amazon RDS automatically initiates a failover to the up-to-date standby instance.    In case of a failover, which record in Route 53 is changed? A) CAA B) CNAME C) TXT D) MX

Answer to Q16: B Go back to Question 16 Failover is automatically handled by Amazon RDS so that you can resume database operations as quickly as possible without administrative intervention. When failing over, Amazon RDS simply flips the canonical name record (CNAME) in Route53 for your DB instance to point at the standby, which in turn is promoted to become the new primary.
