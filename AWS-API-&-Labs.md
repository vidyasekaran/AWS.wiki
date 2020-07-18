S3

1.Uploading and Delete files to AWS S3 Bucket using Spring Boot

https://medium.com/oril/uploading-files-to-aws-s3-bucket-using-spring-boot-483fcb6f8646

git : https://github.com/IhorSokolyk/SpringBootS3Bucket
Local source code : D:\workspace\SpringBootS3Bucket-master


RDS MYSQL DB


Follwed below steps with its code provided set up in local : D:\workspace\spring-boot-jpa setup in D:\workspace\Microservice.  

Need to setup Mysql in RDS and modify url details in application.properties and deploy it in ElasticBeanstalk in AWS. follow
https://arnoldgalovics.com/deploying-a-simple-spring-boot-with-mysql-app-to-aws-using-elastic-beanstalk/
https://examples.javacodegeeks.com/enterprise-java/spring/boot/spring-boot-jpa-mysql-example/

Local source code : D:\workspace\spring-boot-jpa
git : https://github.com/galovics/aws-elasticbeanstalk-spring-boot
FileZilla was used to move files from local to aws ec2

Used below to deployed microservices which accesses mysql in aws ec2 and hit using postman and it was sucess.
https://www.javacodegeeks.com/2019/10/deploy-spring-boot-application-aws-ec2-instance.html


ECS Setup through AWS Management Console

Udemy course : AWS ECS & Farget Master Class - Docker on AWS (by Gerd Koenig  & Stephane Maarek)

Section 5 : ECS Cluster setup

18. ECS Cluster Setup via AWS Management Console