Question 4: The company that you are working for has instructed you to create a cost-effective cloud solution for their online movie ticketing service. Your team has designed a solution of using a fleet of Spot EC2 instances to host the new ticketing web application. You requested a spot instance at a maximum price of $0.06/hr which has been fulfilled

immediately. After 45 minutes, the spot price increased to $0.08/hr and then your instance was terminated by AWS.    What was the total EC2 compute cost of running your spot instances?  

A) 0.06 B) 0.08 C) 0.07 D) 0.00

Answer to Q4: A Go back to Question 4 In this scenario, you don't need to pay at all hence, Option A is correct. If your Spot instance is terminated or stopped by Amazon EC2 in the first instance hour, you will not be charged for that usage. However, if you terminate the instance yourself, you will be charged to the nearest second. If the Spot instance is terminated or stopped by Amazon EC2 in any subsequent hour, you will be charged for your usage to the nearest second. If you are running on Windows and you terminate the instance yourself, you will be charged for an entire hour.

Question 6: You are responsible for running a global news website hosted in a fleet of EC2 Instances. Lately, the load on the website has increased which resulted to slower response time for the site visitors. This issue impacts the revenue of the company as some readers tend to leave the site if it does not load after 10 seconds.    Which of the below services in AWS can be used to solve this problem? (Choose 2) 
A) Use AWS CloudFront with website as the custom origin. 
B) For better read throughput, use AWS Storage Gateway to distribute the content across multiple regions. 
C) Use Amazon ElastiCache for the website's in-memory data store or cache. 
D) Deploy the website to all regions in different VPCs for faster processing.

Answer to Q6: A,C Go back to Question 6 The global news website has a problem with latency considering that there are a lot of readers of the site from all parts of the globe. In this scenario, you can use a content delivery network (CDN) which is a geographically distributed group of servers which work together to provide fast delivery of Internet content. And since this is a news website, most of its data are read-only, which can be cached to improve the read throughput and avoid the repetitive requests from the server. In AWS, Amazon CloudFront is the global content delivery network (CDN) service that you can use and for web caching, Amazon ElastiCache is the suitable service. Hence, the answers here are Options A and C.

Option B is incorrect as AWS Storage Gateway is used for storage. 
Option D is incorrect as this would be costly and totally unnecessary considering that you can use Amazon CloudFront and ElastiCache to improve the performance of the website.

Question 10 : Following advice from your consultant, you have configured your VPC to use Dedicated hosting tenancy. A subsequent change to your application has rendered the performance gains from dedicated tenancy superfluous, and you would now like to recoup some of these greater costs. How do you revert to Default hosting tenancy? ​ 
A) Use the AWS CLI to modify the Instance Placement attribute of each instance and the VPC tenancy attribute of the VPC 
B) Nothing - it is not possible to move from a dedicated tenancy to a default tenancy
C) Create AMIs of all your instances. Create a new VPC with Default as the hosting tenancy attribute and use them to create new instances using Default tenancy. 
D) Create AMIs of all your instances and use them to create new instances using Default hosting.
Answer a) 
Once a VPC is set to Dedicated hosting, it can be changed back to default hosting via the CLI, SDK or API. Note that this will not change hosting settings for existing instances, only future ones. Existing instances can be changed via CLI, SDK or API but need to be in a stopped state to do so Go back to Question 10

Question 13: You have two On-Demand EC2 instances inside your Virtual Private Cloud in the same Availability Zone but are deployed to different subnets. One EC2 instance is running a database and the other EC2 instance a web application that connects with the database. You want to ensure that these two instances can communicate with each other for your system to work properly. What are the things you must check so that these EC2 instances can communicate inside the VPC? (Choose 2) 
A) Check the Network ACL if it allows communication between the two subnets. 
B) Check if both instances are the same instance class. 
C) Check if the default route is set to a NAT instance or Internet Gateway (IGW) for them to communicate.
D) Check if all security groups are set to allow the application host to communicate to the database on the right port and protocol. 
E) Ensure that the EC2 instances are in the same Placement Group. Check Answer to Q13

Answer to Q13: A,D Go back to Question 13 First, the Network ACL should be properly set to allow communication between the two subnets. The security group should also be properly configured so that your web server can communicate with the database server. Hence, Options A and D are the correct answers: 1. Check if all security groups are set to allow the application host to communicate to the database on the right port and protocol. 2. Check the Network ACL if it allows communication between the two subnets. Option B is incorrect because the EC2 instances do not need to be of the same class in order to communicate with each other. Option C is incorrect because an Internet gateway is primarily used to communicate to the Internet.



