Ideas as to what to learn for aws solution architect associate

I agree with CJ: knowing S3 (in different usage scenarios), ELB, SQS, CloudFormation (a basic understanding), AutoScaling, EC2 and IAM is key to pass the exam. Before sitting for the certification, I’d also try to focus on:

The difference in use cases between Simple Workflow (SWF), Simple Queue Services (SQS), and Simple Notification Services (SNS).
How to use various EBS volume configurations and snapshots to optimize I/O performance and data durability.
How to configure and troubleshoot a VPC inside and out (including basic IP subnetting). Note that VPC is one of the more complex components of AWS and you cannot pass this exam without knowing how it works.
Knowledge of Content Delivery Networks (CDN).
Understanding of Relational Database Management System (RDBMS) and NoSQL.

—————————————————————————————-

Aws solution architect cheat sheet and other important links
https://portal.tutorialsdojo.com/all-courses/?catid=42


used dolphined course and mock test from John Bonso
purchased Jon Bonso and Neal Davis) 

Just passed the exam with 900+ thanks to these tests. I used the course by Stephane Maarek which was excellent. Then I did each practice exam only once and mostly got just around 70. No need to redo the exams to get a better score as now you would be answering from memory of the correct answer. Even 60 is ok don't worry, key thing is to read through the explanations of the questions you got wrong but also those you get right will really help. Finally I read the cheat sheets on ....https://tutorialsdojo.com/aws-cheat-sheets/ .... just before the exam and that was it. Thanks again Jon.

course by Stephane Maarek ON aws is good

Reading faqs for ec2 start from networking and security
https://aws.amazon.com/ec2/faqs/

How to prepare for aws sol associate 
https://youtu.be/ywHFXfuJoSU

Create these services in aws and refer aws doc to know about all attributes, also learn faqs.
Cloud front,workspace,directory services,lambda,keens is,cloud formation,ebs,cloudtrail,glacier,sns,sqs,ami ami snapshot,rds, apigateway,elastic cache,ec2,elb,autoscaling,s3, I am, userdata,cloudwatch,Vpc.

Deploy containers using ecs andfargate
https://youtu.be/w-nEmKwfrx8

Knowledge India tube group

ecs elastic container service in simple terms Ec2 hosted and fargate comparision

https://youtu.be/pOal0uCrEaA

We have eks or we can go for ecs. 2 deployment models available. Ec2 hosted and fargate.

————————————————————————-

Ecs part1 | ecs cluster demo | task | task definition | ec2 hosted ecs cluster
https://youtu.be/oyWOkGPgaM0


Install Jenkins in aws
https://youtu.be/ieyuZDloaJE

——————-
Iam offers following features

1. Centralized control of your aws account.
2. Shared Access to your AWS account.
3. Granular permissions.
4. Identify Federation (including active directories, facebook, linkedin etc).
5. Multifactor Authentication (username, password and special code) to login.
6. provide temp access for user/devices and service where necessary.
7. Allows you to setup your own password rotation policy.
8. integrates with many different AWS services.
9. Supports PCI/DSS compliance. (if you get credit card they need to support this).

Key Terminology for IAM

1. Users - End users such as people, employees of an organization etc.
2. Groups - A collection of user. each user in the group will inherit the permissions of the group.
3. Policies - policies are made up of documents, called policy documents. These documents are in a format
called JSON and they give permissions as to what a user/group/role is able to do.
4. Roles - you create roles and then assign them to AWS/resources. (allow one aws service can use another one).

In iam i have created 

User  : vidguru and provided "AdministrationAccess", downloaded the credentials in aws_solutionarchitect\AWS_Console
and mail sent to vidguru1008@gmail.com and vidguru@rediffmail.com.


What you have learnt so far?

1. IAM is universal. it doesnot apply to regions at this time.
2. The "root account" is simply the account created when first setup your AWS account. It has complete Admin access.
3. New Users have NO permissions when first created.
4. new users are asigned access key id and secret access keys when first created.
5. These are not the same as a password. You cannot use the access key id and secret access keys to login into console.
You can use this to access via the APIs and Command line, however.
6. You only get to view these once. If you lose them, you have to regenerate them. so save them in a secure location.
7. Always setup multifactor authentication on your root account. (google authenticator needed).
8. you can create and customise your own password rotation policies.


Deploy war in aws thru beanstalk
https://youtu.be/ul1tJErDEkE
