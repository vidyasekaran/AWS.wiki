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


