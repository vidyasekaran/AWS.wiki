  accessKey: AKIASLXIG3EUQD4TPKXO
  secretKey: OsbMPK5WT6AaavFCeIs6XukAML1/95f4Eu/4LcXz
https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-s3.html


Creating, listing, and deleting Amazon S3 buckets

https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-s3-buckets.html

Work with Amazon S3 objects

https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-s3-objects.html


I)  S3

1.Uploading and Delete files to AWS S3 Bucket using Spring Boot

https://medium.com/oril/uploading-files-to-aws-s3-bucket-using-spring-boot-483fcb6f8646

git : https://github.com/IhorSokolyk/SpringBootS3Bucket
Local source code : D:\workspace\SpringBootS3Bucket-master

application.properties

amazonProperties:

  endpointUrl: https://vidyas-bucket.s3.region.amazonaws.com

  accessKey: 

  secretKey: 

 @Value("${amazonProperties.endpointUrl}")
 private String endpointUrl;

 @Value("${amazonProperties.bucketName}")
 private String bucketName;

 @Value("${amazonProperties.accessKey}")
 private String accessKey;

 @Value("${amazonProperties.secretKey}")
 private String secretKey;

 @Value("${amazonProperties.region}")
 private String region;


Reference : https://www.baeldung.com/aws-s3-java


@GetMapping("/list")
public void retrieveFile() {
this.amazonClient.listAndPrintFilesInS3();
}

 public void listAndPrintFilesInS3()
    {
 
    	ListObjectsRequest listObjectsRequest = new ListObjectsRequest().withBucketName(bucketName);
               // .withPrefix("16107");

    	final ObjectListing objectListing = s3client.listObjects(listObjectsRequest);

    	
    	ArrayList<S3ObjectSummary> s3Objects = (ArrayList<S3ObjectSummary>) objectListing.getObjectSummaries();
    	
        for (Iterator iterator = s3Objects.iterator(); iterator.hasNext();) 
         {
			S3ObjectSummary s3ObjectSummary = (S3ObjectSummary) iterator.next();
			System.out.println("Filename :"+s3ObjectSummary.getKey());
			
			fetchAndPrint(s3ObjectSummary.getKey());	
		}
    }
    
    public void fetchAndPrint(String fileName) {
    	
    	try (

				final S3Object s3Object = s3client.getObject(bucketName, fileName);

				final InputStreamReader streamReader = new InputStreamReader(s3Object.getObjectContent(),
						StandardCharsets.UTF_8);

				final BufferedReader reader = new BufferedReader(streamReader)) {

			Collection<String> fileLine = reader.lines().collect(Collectors.toSet());

			for (Iterator iterator = fileLine.iterator(); iterator.hasNext();) 
{
				String string = (String) iterator.next();

				System.out.println("Line :" + string);

			}

		} catch (final IOException e) {

		}
    	
    }


@GetMapping("/retrieve/{fileName}")
public void retrieveFile(@PathVariable String fileName) {
    	
    	 this.amazonClient.retrieveFile(fileName);
    }


public void retrieveFile(String fileName) {

String fileName1 = fileName + ".txt";

try (

final S3Object s3Object = s3client.getObject(bucketName, fileName1);

final InputStreamReader streamReader = new InputStreamReader(s3Object.getObjectContent(),StandardCharsets.UTF_8);

final BufferedReader reader = new BufferedReader(streamReader)) {

Collection<String> fileLine = reader.lines().collect(Collectors.toSet());

for (Iterator iterator = fileLine.iterator(); iterator.hasNext();) {

String string = (String) iterator.next();

System.out.println("Line :" + string);

}

} catch (final IOException e) {

}
}





II) RDS MYSQL DB

Follwed below steps with its code provided set up in local : D:\workspace\spring-boot-jpa setup in D:\workspace\Microservice.  

Need to setup Mysql in RDS and modify url details in application.properties and deploy it in ElasticBeanstalk in AWS. follow
https://arnoldgalovics.com/deploying-a-simple-spring-boot-with-mysql-app-to-aws-using-elastic-beanstalk/
https://examples.javacodegeeks.com/enterprise-java/spring/boot/spring-boot-jpa-mysql-example/

Local source code : D:\workspace\spring-boot-jpa
git : https://github.com/galovics/aws-elasticbeanstalk-spring-boot
FileZilla was used to move files from local to aws ec2

Used below to deployed microservices which accesses mysql in aws ec2 and hit using postman and it was sucess.
https://www.javacodegeeks.com/2019/10/deploy-spring-boot-application-aws-ec2-instance.html


III)  Deploy Dynomobd springboot application using AWS ElasticBeanStalk and person crud operations

https://medium.com/@javatechie
https://www.youtube.com/watch?v=E0-P978Yqdw
https://github.com/Java-Techie-jt/springboot-dynamodb-example


IV) AWS SQS Queue creation and send message to queue from springboot app.
https://www.youtube.com/watch?v=q3zo3YREfJI
https://github.com/Java-Techie-jt/springboot-aws-sqs

V) AWS SNS - create a sns topic in aws and create email subscribtion - confirm it and send notification from springboot application.
https://www.youtube.com/watch?v=lF7Ba4-8ER4
https://github.com/Java-Techie-jt/springboot-aws-sns

VI) Install Jenkins in windows and started - Setup CICD from my git - https://github.com/vidyasekaran/springboot-aws.git

1. Configured a single job to pickup the git code and build as on when it is commited.
2. Created pipleline by creating each job and setup a pipleline. 2 jobs were setup one to build,install and 2nd one to test the code.

3. Done- Building Docker Images using Jenkins step by step https://www.youtube.com/watch?v=mszE-OCI2V4&list=PLVz2XdJiJQxwS0BZUHX34ocLTJtRGSQzN&index=4

3 plugins need to be added in jenkins - CloudBees Docker Build and Publish, Docker Build and Publish (to integrate with docker) amd docker build step

https://github.com/Java-Techie-jt/docker-jenkins-integration-sample/

Fist time commit 

git init
git status
git add *
git commit -m "first commit"
git remote add origin https://github.com/vidyasekaran/springboot-aws.git
git push -u origin master


Resources refered

https://github.com/Java-Techie-jt

Installed Generic package war from https://www.jenkins.io/download/
https://www.youtube.com/watch?v=Nw3UohhcPO0&list=PLVz2XdJiJQxwS0BZUHX34ocLTJtRGSQzN
C:\Program Files\Java\jdk-12.0.2\bin>java -jar C:\Users\shant\Downloads\jenkins.war --enable-future-java

Access jenkins in local : http://localhost:8080/
admin user : guru/guru



IV) ECS Setup through AWS Management Console

Udemy course : AWS ECS & Farget Master Class - Docker on AWS (by Gerd Koenig  & Stephane Maarek) - Follow along these sections and you will finally create ECS clusters resource etc using cloudformation. 

Section 3 : ECS Quick Start (manual creation of ECS container thru wizard, later sections do this thru cloudformation)
a. creating ecsuser in iam and nginx webserver in EC2.

Section 5 : ECS Cluster setup

18. ECS Cluster Setup via AWS Management Console

1. Setting up EC2 based ECS Cluster 

NOTE:- Remember both clusters are exchangable even if you have created  ECS as launch type as EC2  later on you can run task and services in fargate.

Create AWS components as below.

In a VPC we have 2 subnets in different A-Zs in an auto scaling group.

How do you create a ECS Cluster

1. ECS Cluster is a logical grouping of EC2 instances.
2. EC2 instances run the ECS Agent (Docker Container).
3. ECS Agents registers the instance to ECS Cluster.
4. the EC2 instance run a special AMI, made specifically for ECS.


ECS Cluster + Iam setup

To get started with ECS you need a cluster, we are going to see 3 ways of creating ECS cluster - but all yield same result.
We will setup IAM roles.

1. We are going to create an EC2 instance with a special AMI to create ECS Agent (which is docker container).
2. We are going to Ec2 instance profile to this EC2 ECS Agent - reason is to enable 

                            a. To register ECS Agent with ECS Service 
                            b. ECS Agent to sent Logs to Cloud Watch.
                            c. Get images from ECR Service.

3. Once the ECS Agent is fully functional we are going to run tasks A,B,C etc

ECS Task A on EC2 instance (Need to assign ECS Task Role A- enable to run its own API example : put objects in S3. 
ECS Task B on EC2 instance (Need to assign ECS Task Role B- which invoke a service on another EC2 instance).


Architecture for lab (We are using cloud formation template to create the infrastructure)

A VPC having  2 public EC2 instances in different availablity zones and ECS installed on both of them.

Bun in Production we the architecture will be  2 public EC2 instances having NAT Gateway and ALB and 2 private subnet having ECS cluster.
NAT used to patch the ECS softwares from internet and ALB for users to access services.


For ECS using EC2 launch types we need create roles for below purpose if not created it is automatically created.

WE now created all these Elastic Container Service roles which in IAM under - Create Role - Elastic Container Service

a. EC2Role - allows ECS agent to communicate with ECS and ECR.
b. ECSRole - authorizes ECS to manage resources on our behalf.
c. ECSTaskExecutionRole - Role attached to ECS tasks.
d. AutoScalingRole - to allow autoscaling to inspect stats and adjust scalable targets.


We now create VPC - Subnets - Internet Gateway


OAUTH2 & Spring boot
https://www.youtube.com/watch?v=D2FuRIL95kk

You can login hacker rank using oauth2 - https://www.hackerrank.com/onboarding/username
Grant authorization to access via git hub.




