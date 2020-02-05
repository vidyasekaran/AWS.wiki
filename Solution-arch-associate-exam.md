Study plan

1. Completed whiz labs training session.
2. Completed few whizlabs practise tests.
3. Aws sol arch book Anthony sequrra book completed

Part I: Domain 1: Design Resilient Architectures completed below
————————————————————————————————————————————————————————————————-

 Chapter 1 The Fundamentals of AWS
             Advantages of Cloud Technologies,
             An Overview of Key AWS Services

 Chapter 2 Designing Resilient Storage
             Designing Resilient S3 Services,
             Designing Resilient EBS Services,
             Designing Resilient EFS Services, 
             Designing Resilient Glacier Services

Chapter 3 Designing Decoupling Mechanisms
             Advantages of Decoupled Designs,
             Synchronous Decoupling,
             Asynchronous Decoupling

Chapter 4 Designing a Multitier Infrastructure
             Single­Tier Architectures,
             Multitier Architectures,
             The Classic Three­Tier Architecture

Chapter 5 Designing High Availability Architectures

2. High Availability Compute
3. High Availability Application Services
4. High Availability Database Services
5. High Availability Networking Services
6. High Availability Storage Services
7. High Availability Security Services
8. High Availability Monitoring Services
————————-

Domain 2: Define Performant Architectures 24% completed.
———————————————————————————————————————————————————————-

Completed below

Chapter 6 Choosing Performant Storage
Chapter 7 Choosing Performant Databases
Chapter 8 Improving Performance with Caching
Chapter 9 Designing for Elasticity

Part III: Domain 3: Specify Secure Applications and Architectures (26%) which includes below chapters
————————————————————————————————————————————————————————————————————————————————————————————————————-

Chapter 10 Securing Application Tiers
Chapter 11 Securing Data
Chapter 12 Networking Infrastructure for a Single VPC Application

——————————————————————————-

Domain 4: Design Cost­ Optimized Architectures 10% completed
————————————————————————————————————————————

Chapter 13 Cost­Optimized Storage
Chapter 14 Cost­Optimized Compute


Domain 5: Define Operationally Excellent Architectures 6% need to start






————————————————————————————————————————————

Domain 1: Design Resilient Architectures 34% completed in book.

Domain 2: Define Performant Architectures 24% completed.

Domain 3: Specify Secure Applications and Architectures 26% Completed in book.

Domain 4: Design Cost-Optimized Architectures 10% 

Domain 5: Define Operationally Excellent Architectures 6% 

TOTAL 100%


—————————————————————————++———-


S3

1. By Default encryption is not enabled.
2. Transfer acceleration is suspended by default.
3. Bucket policy does not exist by default. We can restrict bucket access through bucket policy.
4. By default versioning is disabled.

S3 bucket properties

1. Server access logging - provides detailed record for request being made to your buckets.
2. Object level logging - maintain object level api activity by using cloud trail data events.
3. Versioning 
4. Static website hosting
5. Tags - with aws cost allocation, you can annotate for use of a bucket.
6. Events - enable s3 bucket events to send notification messages to destination whenever events occur.

1. S3 provides eventual consistency for overwrite puts and deletes.
2. You can perform delete operation from console cli programmatically from any region as long as you have 
access to perform.
3. Does not keep a Copy unless you have versioning enabled and have multiple versions of the  deleted objects.
4.delete operation removes null object and insert a delete marker which becomes current version of the object.

5. S3 allows read after write consistency for puts and if get or head is used before object is created it uses eventual consistency.
6. Amazon Efs provides read after write consistency.
7. S3 to be accessed by api but admin to access via console we can use aws file gateway.
8. Cache volume gateway you can retain frequently accessed object locally take incremental backups called snapshots in aws s3 this data is encrypted by server side encryption logic however you cannot access this data via s3 console  or s3 api.
9. Stored volumes helps to store entire on premise data which is primary and store periodic backups s3 used during disaster recovery.
10. U have a file in s3 which others need to access, generate presigned url with expiry date and share it in mail.
11. S3 provides eventual consistency for puts and delete.

Which are the statements are true about s3
Read after write for puts of new object and eventual consistency before object is put and delete for read and write.

Start from question 13

2 types of meta data available - system meta data and user defined meta data.
Object creation date is aws controlled and storage class, server having server side encryption enabled are user defined metadata (amz-meta-object..)

Bucket user defined deny policy is not allowing log delivery group to write in the bucket.
By enabling logging on the bucket enables logging on the source bucket and adds grant in the target buckets acl, granting write permission to log delivery group.

When you authenticate user to upload document in s3 you should add configuration in s3 bucket cors to allow put request from web application url.

Aws offers eventual consistency to puts and delete in all region, since put IA automic you wont get intermediate partial or corrupt data.

Total volume and number of objects you store in s3 are unlimited, however Individual Amazon s3 objects You can store from 0 to 5 tb. Largest object using put can be from 0 to 5 gb, for objects size greater than 100 mb customer should consider using multipart upload capability.

For once in a while access you use standard-1a start from 20.

Versioning enabled on s3 bucket remember the new version getting added on nth day prior which a older version was in place so we need to calculate charges for those older version for the gb occupied.

Calculate the byte hours I.e  bytes * n days * 24 hours.

To restore s3 version you need to delete the delete marker on the object.

Deleting a s3 bucket thru api does not delete the object instead it sets the delete marker on it.So you will be charged for the same.

To permanently delete an object we need to delete the objects version Id.

For cross region replication requires versioning to be enabled both on source and destination buckets.








