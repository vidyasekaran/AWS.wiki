Udemy practise exam 1

1. Rearchitecting your prod env to stateless. State services u wud use.
Right - elastic cache, dynamodb ,rds 
Wrong - elb as it’s used to develop stateful services.

2. Some one is trying to get access to vpc. Recommendations?
Make use of os level logging tools iptables, log events to cloud watch or s3.
Setup flow log for group of instances and forward them to s3 or CloudWatch.

VPC Flow Logs is a feature that enables you to capture information about the IP traffic going to and from network interfaces in your VPC. Flow log data can be published to Amazon CloudWatch Logs or Amazon S3. After you've created a flow log, you can retrieve and view its data in the chosen destination.

3. How public is address is managed in the instance session 
It is not managed in the instance instead it is a network address translation applied on private in address.


 4. After selecting righ ebs volume type what other can be done to increase performance.

Period of low use take snapshot of HDd based volumes.
Select right ec2 tone optimised for the Selected ebs volume type.
Strip volume together in raid 0 configuration.


5. Public subnet within vpc is the one entry in routing table that uses internet gateway.


Nat Gateway setup allowing  Ec2 instance in pvt subnet to access internet to pull updates.

1. Make sure natgateway is in public subnet and its "route" is pointing to internet gateway.
2. Make sure your private gateway's route table default "route" pointing to natgateway.

Cluster Placement Groups Advantage and use (help improve the performance of your applications by placing Ec2 instance physically close to each other)

https://www.quora.com/What-is-the-purpose-of-using-placement-groups-in-AWS

AWS first released placements groups (currently called Cluster Placement Groups) to help improve the performance of your applications. Cluster Placement groups helps launch bunch on EC2 instances close to each other physical within the same AZ . Being close physically and within the same AZ helps it take advantage of high speed connectivity to provide low latency, high throughput access. This can really work well for applications exchanging lot of data and can provide high performance with collocation.

6. About sqs- sqs uses multiple host and each host holds only a portion of all the messages. Messages were not delivered in the order it is generated. If someone abandons the message It is offered in the queue again, in order 
To ensure no message is lost a message will persist in the sqs queue it is proceessed successful. 
With a standard queue delivered at least once and fifo delivery is not guaranteed 

7. Which of the following gives 11 * 9 s durability.
Standard, standard infrequent access, one zone infrequent access.
Reduced redundancy alone doesn’t provide 11*9s durability so answer that contains it is not correct.
Ed 

8. You have ebs volume attached to ec2 and you must ensure data is encrypted which of the below option allow.

Use native data encryption tools such as windows bitlocker.
Use 3rd party volume encryption tools.
Ebs volumes Adan be encrypted but they are not encrypted by default. SSL certificates will only be useful to encrypt data in transit. 


9. You have sensitive autoscaling group and you expect it to scale in during holiday season, which is in different regions, from different ami, different 
CPU and memory utilisation, all running in different days. Which instance is the 1st to shutdown. 

The instance in az-c with oldest launch configuration will terminate first.

10. Spread placement group can only have 7 running instances per availability zone.


11. In performance related question find the bottleneck.
Elastic cache, CloudFront can help improve performance, changing autoscaling policies will not help improve performance as the perf issue is due to dB instead of front end. 

Provisioned IOPS won’t help here.

12. How to prevent accidental data loss in s3.
Enable s3 versioning and Mfa delete on the bucket.


13. DB supported by aws.
Aurora, oracle, Maria, MySQL, Postgres.

14. Using direct connect u connected your on premise with vpc. However u r not able to connect to on premise from aws ec2.

U have no roots connecting your vpc to on premise data center. You need to add this route to the routing table and enable propagation on virtual private gateway.

15. You store pdf in rds user base increased and so it’s taking very long time to access pdfs how to fix this without code change.

A. caching content is not always effective you need to find next best.
B. Evaluate rds dB risk and benefit associated with rds upgrade. 
C. Create rds read replicas and additional web instances across all availabilty zones.


16. Valid dynamo dB header attributes.
Content type, x-Amz-target,x-amz-date,host.

17. Sqs short polling return empty response, long polling does not return a response until a message comes in 

18. Ec2 instance in dedicated hosting which of the following modes u r able to transition between stopping the instance and starting it again?

Dedicated and host.

19. Visibility timeout in sqs message in fifo.

12 hours.

20. You need to ensure that application in custom vpc can communicate back to on premise data center.
Csa practise test 1

3. Unpredictable upload of 3 gb files and metadata to be extracted and sometime 
No file upload for many hours and several concurrent uploads too. Which arch is best for this. You can do this either by site to site vpn or direct connect. It will be using internal up address range so you need to make sure it do not overlap.

21. You need to create identical copy of prod For dr purposes which among below component you need not recreate as it is a available globally universal across the console.

Route53, Iam.
Ec2 keypair,security groups and elb are region specific.


22. You are migrating and you have set up 15 users in iam what are further steps.
Generate passwords for each user and give these passwords to system admin. 
Have each user Set up mfa once they login into aws console.


23. Moving user data from disk to s3 each user data to be stored in folders and ad to authenticate what are subsequent steps?

Create iam role.
Create federation proxy or identity provider.
Use aws security token to create temp token.



24. When you design dynamo dB u need to take care of how to handle stale data and avoid paying for high provisioned throughput for infrequently used data and how to design portioned key to distribute io across portion and avoid bottleneck. 

So insert a calculated hash in front of date time value in the partition key to force dynamo dB to use partition in parallel.
Store file in s3 and use s3 event notification to invoke lambda function for file processing.

25. Interns deleting s3 how to prevent this accidental data loss. what to do.

Enable versioning and enable mfa delete on bucket.
Access s3 using signed url is incorrect here..

26. Nat gateway perf Improvement.

If the proxy server is in public then it may not able to handle network throughput so make it large if it’s in private increase nat instance to gateway.

 
27. Using s3 without filegateway in front wud be major impact to users Ina shared document pools. Lifecycle mgmt and infrequent access storage is available both to s3 and efs however using efs with windows is not supported. Filegateway does not support Iscsi in the client side.

28. Remember CloudWatch default metrics memory usage is not shows you will need to go for custom CloudWatch metrics.

In shared model you can see instance but how much memory used cannot be seen, in case of cpu u can see how much cpu used but cannot see for what for you are using.

29 using direct connect and connecting from on premise to corporate network in vpc b . You are peering vpc a and vpc b, in vpc b you establish internet gateway connection and direct connect. Will vpc a be able to connect to internet.

Vpc peering does not support edge to edge routing. Vpc peering only route traffic between source and destination vpc.


30. strategies for dynamo dB perf.

Partition dB across multiple nodes.
Store data in solid state disks.
Dynamo dB uses parallel processing to achieve performance. You visualise each partition as independent dB server of fixed size. Each responsible for defined block of data. It is called sharing in dB term. No mention of read replicas or EBS–Optimized but specific about Ssd. Caching in front of dynamo dB is an option but it is not inherent to Ddb.

31. Valid s3 data encryption options.

Sse c, ssekms,
Client lib such amazon s3 encryption client.
Server side encryption sse s3.

32. Valid route53 routing policies.

Simple,latency, weighted.

2 reasons for popularity of public clouds.
No deal of collateral damage of failed experiments.
No upfront commitment and can try new ideas.

33. Which aws service allow native encryption of data.
S3, efs, ebs.

Wrong elastic cache for memcached.


5. Scenarios to be considered for elastic beanstalk 

Web app using rds.
Capacity provisioning and load balancing of website.
We can distribute traffic to multiple targets ec2, containers, in addresses and lambda functions.
Can handle varying load in single or multi az.


Not suited for long running process ec2 is better choice.

8. 2 tier prod env. Webserver in public subnet and dB in pvt. 3 party team to maintain dB server.

Best solution is to deploy bastion host in public subnet.

Incorrect

Nat instance is to allow internet access for pet subnet but u cannot ssh from Internet to private subnet.
Even bastion host in private host is incorrect as users will not be able to access it.

10. Cloud formation drift deduction is used to check any config changed in live instance, however if the values are not shown “explicitly set the property values which can be same as default values.


12. Web app connecting to rds MySQL dB instance running in vpc with default acl. Web server to be accessed from ssl and dB to be accessible from public subset.

Create web server security group that allows http port 443 inbound traffic from anywhere 0.0.0.0.0/0 and apply it to web servers.

For dB create security group that allows MySQL port 3306 inbound and Specify the source as the web server security group.


23. Photo website unpredictable traffic for which auto scaling of multiple instance in place you need to optimise storage cost but no compromise on latency and image to be downloaded instantly.

Use s3 intelligent tie ring storage class. This has 2 class of storage frequent and infrequent access it moves data between these tiers which will help save money.

Wrong

Onezone1a no protection in case of az failure and suitable for infrequently accessed data.

Standard ia storage for infrequent access data and retrieval charges are applicable. No projection of data being accessed result in higher charges.

Standard storage - operational overhead to setup storage class analytics and move object between several classes. Also since no projection of data access result in costly.


24. Shared hosting of containers for several customers on amazon ecs. Container to use several aws services no access for different containers of customers. 

Solution is setup Iam roles for tasks.


Session data to be stored for web app.

Solution

Dynomodb nosql millisecond  latency document and key value store model.
elastic cache which is a web service that provides in memory data store in cloud. 

29. Ebs volume to support 180000 IOPS - EBS–Provisioned IOPS Ssd. 


Increase in visibility timeout of 60s this will hide messages from other consumers for 60s.

32. Which aws service can be hosted and scaled in which ngnix load balancer used.

Ec2, beanstalk.


33. Upload numerous images to s3 for optimum perf.

Use sequential Id for prefix.
Random prefixes won’t Increase performance.
Hexadecimal hash for suffix and sequential I’d for suffix won’t increase performance.

34. Get source address that accesses resources in private  subnet vpc flow logs can be used.

Aws trusted advisor for Observing best practises by inspecting aws environment 
To save money, improve system performance, reliably and closing security gaps. 

36. 2 tier web app under go numerous dB schema change, acid compliant, no downtime for dB change.

Aws Aurora.


38. Encrypt data in redshift.

Use aws kms customer default master key.
Use hardware security module to manage top level encryption keys.

40. Ec2 batch processing require max throughput fo 500 mibs 
EBS  throughput optimised hdd.

Provisioned is having high IOPS more than 16000 IOPS, GP Ssd supports upto 16000 IOPS. 
Throughput HDd and cold support 500 and 250 IOPS respectively. 

42. Apply need to migrate from nat instance to nategateway.
Migrate from nat instance to nat gateway and host it in public subnet.

Host dB application to support  Resource intensive read writes.

EBS provisioned IOPS is best as IOPS is 16000 and go up to 64 k

48. Ebs snapshot to backup EBS volumes for bcp and snapshot to be made available in another region. 
Create a snapshot and copy it in another region.

49. To monitor api activities use cloud trail. CloudWatch metrics for metrics to be monitored and setup alarm activity to send out notification when the metrics reaches the threshold limit.

Cloud trail is a webservice records api service and delivers log files to s3 bucket. The recorded information includes user identity,start time of api call,
Source is address, request and response elements.

When you use cloud watch metrics for elb you will get number of read request and latency out of the box.


50. Monitor api activity in all region and audit needs to be applied for future regions as well. 
Ensure one cloud trail is enabled for all regions.

52. Ec2 instance in pvt subnet to access s3 bucket ensure traffic doesn’t traverse to internet. 

Use vpc endpoint.


54. Expect lot of traffic in next 2 weeks in case of natural disaster during this time.  How do u reduce disruption.

Route request to another instance using route53.

55. Host static website for domain named mycompany.com 

Use route53 with static website in s3. 
Enter dns records from route53 in the domain registrar. 

62. Use docker container to process critical and non critical data. How cost effectively u impl this.

Use ecs for orchestration and a combination of spot for non critical and reserved instances for critical data for Underlying instances.


64. Using 5 instances and use route 53 to route to random healthy web servers 

Multivalue answer - route53 to respond to dns queries with upto 8 healthy records selected at random.

Wrong 
Simple routing policy for a single resource.

Latency - resources in multiple locations and you want to route traffic to resources that provide best latency.

Weighted - route to multiple resources in proportion you specify.

CSA Practise test 2

Q4. you company has set of Ec2 instances, you will need to monitor the states of the instances and record each state change. which step is right one?

a. Use cloud watch logs to store the state change of the instances. (use cloudwatch logs you can collect,store, view and search logs from AWS and non AWS resources.

b. Create Cloud watch alarm that monitors an amazon Ec2 instance. (Cloudwatch alarms can be used to trigger notification for any metrics. Alarms can go to autoscaling, EC2 actions (stop,terminate, recover or reboot) and SNS notifications.

wrong

I had choosen AWS LAmbda which cannot be used for monitoring.


Q6. you have a VPC in paris and you have 3 subnets in 3 AZ's each AZ has a Ec2 instance. you are setting up ELB for 2 of the subnets? now how many private IPS you will be used by your ELB at the initial launch of ELB?

Whenever we launch an ELB , the ELB service will create a node in each subnet (Private IPs are assigned for these nodes).

Q7. you are using Dynamodb and whenever an item is modified in Dynamodb an immediate entry to be made in the application. how can this be accomplished?
a. Use dynamodb streams to monitor change in the dynamodb.
b. Trigger lambda function whenever modifications occurs in dynamodb.

Wrong

Cloudwatch to monitor for dynamodb and notify event to application.


Q16. difference between cognito identity pool and federated identy providers
Both used to authenticate users not service. both are independent of one another.

Q17. you have nat gateway defined for your private ec2 instances. how wud you accomplish high availablity.
Define another nat gateway in another AZ region.

wrong
create another natgateway and place it behind ELB.
create nat gateway in another region.
use autoscaling groups to scale nat gateway.


Q18. you have Ec2 instance running in multi AZ you have NAT GATWAY defined for private instance and you want to make this highly available? how could this be accomplished?

Right:  Create another Natgateway in another AZ.
wrong: use autoscaling group to scale this NAT Gateway.

Q23. you have set of Ec2 instances running behind ELB serving web application all you need to do is to replace failing
vm which one will be used for health checking and dns failover features?

1. use route53 health checks to monitor the endpoints. (route53 can be used for any service to get accessed via internet.
this is ideal to monitor endpoint. you can enable health check for ip or dns and also specify regular internal to check


Q31. Ec2 instances launced via autoscaling group in AWS, you notice Ec2 instances are not scaling on demand. which check
should be done to ensure scaling occurs as expected?

Right: 

a. Ensure right metrics are used to trigger scale out.
b. check your scaling polices to see whether more than one policy is triggered by the event.

wrong
ensure load balancer used
ensure autoscaling health checks are being used.

Q32. you have RDS running in pvt subnet with default ACL , webserver to be accessed over SSL and DB to be accessed only by webserver in public subnet. as an architect what is your recommendation?

Ensure webserver security group allows mysql port 3306 inbound traffice from anywhere (0.0.0.0/0).

Q36. Select correct reg kms.
A. Data encrypted at rest.

B. Only kms generated keys can be used to encrypted or decrypted. ( this is wrong. Data can be encrypted by aws keys or keys provided by your company).
C. Data is encrypted when it is in s3 while in transit ssl can be used. 

38. Redshift cluster in aws you should ensure all traffic does not go through internet.
Enable amazon redshift enhanced routing. 

Q39. a company has hyper v and vms and they want to migrate to AWS. what tool to use?
right: AWS server migration service.

wrong:
aws migration tools
db migration utility
aws config tools.

Q42. a company has set of resources hosted in AWS. ALL API activity to be monitored what service to be used?

Right: AWS CloudTrail to monitor all API activity.

Wrong:
VPC Flow Logs
AWS Trusted Advisor
AWS Inspector.

Q 43. you are planning to use docker on your EC2 instances,these instances will be launched in a VPC and will require access to ECR and S3 to download docker images. you have public and private subnets to launch EC2 instances. what would be helpful to ensure container orchestration traffic stays with in VPC?

right:

Use a gateway VPC endpoint to download images from S3 bucket.
Use private link to connect to amazon ECS for control plane connectivity and ECR for downloading the docker images.

Note: gateway vpc endpoint provides secure access to s3 and dynamo dB without routing via internet. When gateway endpoint is created vpc endpoint is created along with the addition of s3 prefix in routing table pointing to vpcendpoint. 

Note: aws private link provides secure private access to various aws services by adding elastic network interface within a vpc. Aws creates local regional dns entry which resolves to local is address assigned to eni.

Q44. company uses redshift in AWS , redshift cluster is to be used in cost effective manner ? what would you consider cost effective?
Ensure unnecessary manual snapshots of the cluster are deleted.

Q47. company has data hosted in onprem - running out of storage space. what allows easy extension of their data infra in AWS?
use gateway cached volumes.


CSA Practise test 3

Q 6. Read replicas provide a complementary availability mechanism to amazon RDS Multi AZ Deployments. We can promote a read replica if the source DB instance fails. You can replicate db instance across aws regions as a part of your DR Strategy.This strategy complements synchronous replication, auto failure detection, and failover provided with multi AZ deployments.

Q 11. If you want to point your Route 53 DNS provider to a cloudfront distribution - create a alias record which points to cloudfront distribution.

Q13. IF a nat instance becomes a bottleneck use nat gateway instead to comm to internet.
Q 15. Elastic BeanStalk can be used to host docker instances can choose our own platform, language, dependencies that are not supported by other platforms and it restarts the process automatically.

Q16. Instance in private subnet if need to access S3 document and does not allow traffic to access internet we can consider using VPC endpoint which enables you to connect your VPC to supported AWS Services and VPC endpoint services powered by privatelink without internetgateway, nat, vpn or aws direct connection. Instances in your VPC does not require public IP address. Traffic wont leave your VPC and other services doesnot leave the network. 

Q 17. If a AWS service can tolerate failures and these instances are required only till the backlog is reduced. In such as scenario can go for spot instances. 

Q19. If some one links our photos present in S3 - Remove public read access and use Signed URLS with expiry date.

Q 22. EC2 instance is running and support an application in a US region and you need to quickly provision the resource in another region 
- Create EBS snapshot and then copy them to destination region.
- Create AMIs for the underlying instance and copy them to destination region.

Q 24. S3 is highly durable storage storing for audio and text files 

Q 26. A companies on premise infra need to extend it to AWS cloud and ensure communication between 2 via internet.
What should be setup in the on premise side? 

Create a VPN connection between on premise and AWS. ( A VPN, or Virtual Private Network, allows you to create a secure connection to another network over the Internet).

Incorrect answers..

a. VPC Peering is networking connection between 2 VPC's that enables traffice btw them using ipv4 and ipv6.
b. Virtual pvt gateway is the VPC side of VPN connection. we can use custom gateway on onpremise location.
c. AWS direct connect - AWS Direct Connect is a cloud service solution that makes it easy to establish a dedicated network connection from your premises to AWS

Q 27. To build Microservices architecture in AWS Cloud. you can use Lambda, ECS and API gateway.

AWS Config is incorrect as it is a service that enables you to assess, audit, and evaluate the configurations of your AWS resources. Config continuously monitors and records your AWS resource configurations and allows you to automate the evaluation of recorded configurations against desired configurations.


Q 30. If you have a fixed plan to use a service for say 2 to 3 years then go for Reserved Instances. but you should be commited to pay for either 1 year or 3 years.

Q32. You are using cloudfront distribution to distribute content from S3 bucket. It is required that only particular users get access to certain content. how to acommplish?
- Create cloudfront signed URLs and distribute it to the users.

IAM related policies etc are wrong answers.

Q33. You create VPC and setup EC2 instances in the subnet. To ensure EC2 instances are accesible from internet -
attach Internet Gateway to VPC and add route destination as 0.0.0.0./0 and target as igw-id to the route table.

Q34. A small company running windows os only leveraging amazon workspaces and amazon workmail, you want fully managed solution to set policies and provide user management what is the minimum required AWS Directory would you recomment?

- Simple AD for limited functionality and compatibility with desired application. you can use simple ad as a standalone app in cloud ( Simple AD is a microservices active directory compatible with amazon AWS Directory service).

Amazon WorkSpaces is a fully managed desktop computing service in the cloud that allows its customers to provide cloud-based desktops to their end-users. Through this the end users can access the documents, applications, and resources using devices of their choice such as laptops, iPad, Kindle Fire, or Android tablets.

Amazon WorkMail is a secure, managed business email and calendar service with support for existing desktop and mobile email client applications. Amazon WorkMail gives users the ability to seamlessly access their email, contacts, and calendars using the client application of their choice, including Microsoft Outlook, native iOS and Android email applications, any client application supporting the IMAP protocol, or directly through a web browser.

Q35. Your company planned to store confidential documents in S3 you need to make these documents available in another geo location.
- Enable cross region replication for s3 bucket. Cross region replication is used for following reasons
- Cross region replication enables replication data between distant AWS regions.

Q36. You need stack based model in AWS, you need different stacks for production and development

Use AWS OPS Works to define different layers for your application.

AWS OpsWorks Stacks lets you manage applications and servers on AWS and on-premises. With OpsWorks Stacks, you can model your application as a stack containing different layers, such as load balancing, database, and application server. You can deploy and configure Amazon EC2 instances in each layer or connect other resources such as Amazon RDS databases. OpsWorks Stacks lets you set automatic scaling for your servers based on preset schedules or in response to changing traffic levels, and it uses lifecycle hooks to orchestrate changes as your environment scales. You run Chef recipes using Chef Solo, allowing you to automate tasks such as installing packages and programming languages or frameworks, configuring software, and more.

Q41. dev team want to install db and web servers in ec2 and pull the latest version of DB and Webservers when launched.
- Dev team to create and add script in the user data section when instance is launched.

Q42. you have few set of EC2 instances doing various tasks which of the following you add it to stack for reliablity?
SQS, SNS , cloudfront and ses.

You can add SQS to decouple systems, reliable and highly scalable solutions. It helps you decouple your microservices.

Q44. app deployed in 2 AZ need to be 100% up all times even if ELB, autoscaling fails. app to remain fully available even if any AZ goes down (ths states 100% availablity needed)

- you can deploy in 3 AZ with autoscaling, set to handle min 50% peak load per zone.

Q45. VPC need to be setup for company having both internet facing and internal facing and apps accessed over vpn.
apps must levage up to 3 AZs for HA. how many subnets you will need to create within your VPC to accomodate these requirements.

3 AZs per public and 3 pvt in each 3 of the AZs (one subnet per each AZ).


Q48. Import existing vms in cloud which services to use?
VM import/export.

Q53. you have EC2 servers in multiple AZs, a dev team deployed new app that need to be accessed via VPC. you need to 
provision connectivity between all these VPCs and make solution highly scalable and secure.

Correct - Multiple VPCs then (network load balancer + aws private link)

deploy network load balancer along with AWS privatelink to establish connectivity between vpcs in US-EAST1.
Incorrect 

VPC peering - only one client will be able to initiate request to server
VPN connectivity is not scalable..

Q55. You are adding a port to security group how much time will it take for it to effect?
Instantly.

Q57. Your company wants to use S3 bucket for web hosting - you are configuring multipe urls in CORs one of it is not able to access s3 bucket why?
url was not correctly added as orgin site 

Q58. file processing in S3 priority to be given for premium customers options?
2 SQS queues 1 for high priority messages and another for default priority. service to poll for high priority followed by low priority.

Q63. your deploying critical app in aws, you will need to ensure compliance and also need to monitor web apps log to identify malicious activity. you should use

correct

cloudwatch logs - monitor and access your logs from EC2 instances, aws cloudtrail and route53 , you can then retrieve associated log data from cloudwatch.

aws config -

cloudtrail - goverance, compliance, operational auditing and risk auditing, you can log and monitor continously and retain account activity related across aws. provides history of AWS account activity including action taken thru aws console, command line and aws service this simplifies security analysis, resource charge tracking and troubleshooting.

incorrect
vpc flow logs - capture traffice going to and from network interfaces in VPC can use this to troubleshooting why specific traffic is not hitting an instance.

Q64. DB server should not be accessible to internet but only download patches.
Setup db in pvt subnet conneting to internet via nat instance.

Q65. you have both prod and dev based instances running in your VPC, devlopers should not accessible prod servers which is best for this?
define tags to prod and dev servers and add Iam policy which allows access to specific tags.


CSA Practise test 5
--------------------

Global pharma firm having  head office in washington & branch offices in chicago & paris.
The firm has 2 tier intranet website deployed in US-East1 region & database servers 
deployed on-premise at head office. It has a direct connect link to VPC and it is connected
to chicago & paris via WAN links while each of these offices has separate internet links from 
local ISP.

Recently due to WAN issue it resulted in isolation of branch office from head office.

what is the cost effective backup solution?

- Using existing internet connection at chicago and paris, set up a VPN connection with 
us-east-1 VGW advertising prefixes via BGP. EGP ASN should be unique at these locations.
VGW at us-east-1 will re-advertise these prefixes to the washington office.

using aws vpn cloudhub. VGW can be used to connect multiple locations. Each location using 
existing internet link & customer routers will set up a VPN connection to VGW. BGP peering
will be configured between customer gateway router & VGW using unique BGP ASN at each
location. VGW will receive prefixes from each location & re-advertise to other peers. Direct
Connect links terminating on this VGW will also have connectivity with these locations via VGW.

Question2 

Application consists of EC2 instance hosting a web application. The Web app connects to 
AWS RDS database. What should be used to ensure that the database layer is highly available?

-> Enable multi AZ for the AWS RDS database. 
It seems for AuroDB only we have read replica feature for other DB its multi AZ for HA.

wrong
enable read replica
create another ec2 instance in another AZ and host a replica of db.
create another ec2 instance in antoher AZ and host a replica of webserver.

Q18. Developers are able to delete production based EC2 resources. What would you do to
help fix this?

Correct

A. Tag the production instances with production-identifying tag and add resource-level
permissions to the developers with an explicit deny on the terminate API call to instances
with production tag.

B. Create a separate AWS account and move the developers to that account.

Creating a separate AWS account for developers will help the organization to facilitate
the hightest level of resource and security isolation. 


Incorrect

you may feel MFA can be used by developer will means you are allowing developer to 
delete the production based resources if they MFA CODE which is not recommended.
MFA is additonal level of protection on top of username and password.

Q 21. web app hosted in 2 tier behind  application load balancers. a new app is developed 
for you which you need to analyze performance at each node.
you are suggesting AWS XRAY but you should reduce cost. options.

Correct
D. Sampling at low rate

InCorrect
A. Sampling at default rate - conservative approach as u can customize for lower rate.
B - Sampling at higher rate - incur additional cost.
C - filter expression narror down results from number of traces scanned during a defined period.
It will not affect the number of traces scanned.

A company wants to achieve redundacy for its EBS volumes hosted in AWS in most 
cost effective manner. how to achieve?

Correct
A. Nothing, since by default, EBS volumes are replicated within their Availablity Zones.

As per docs - Amazon EBS provides persistent block storage volumes to be used with Amazon EC2 
instances in the AWS cloud. Each amazon EBS volume is automatically replicated within its
AZ to protect you from component failure, offering high availablity and durability.
Amazon EBS volumes offer the consitent and low latency performance needed to run your workloads.
With Amazon EBS, you can scale your usage up or down within minutes - all while paying a low
price for only what you provision.

EBS volumes are designed for annual failure rate of b/w 0.1% to 0.2% which is 20 times more
reliable than typical disks which failue rate is 4%. 

Start from Q25.