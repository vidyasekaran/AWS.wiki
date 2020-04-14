Question 5: A popular augmented reality (AR) mobile game is heavily using a RESTful API which is hosted in AWS. The API uses Amazon API Gateway and a DynamoDB table with a preconfigured read and write capacity. Based on your systems monitoring, the DynamoDB table begins to throttle requests during high peak loads which causes the slow performance of the game.  Which of the following can you do to improve the performance of your app?  
A) Integrate an Application Load Balancer with your DynamoDB table. 
B) Add the DynamoDB table to an Auto Scaling Group.  C) Use DynamoDB Auto Scaling  D) Create an SQS queue in front of the DynamoDB table. 

Answer to Q5: C Go back to Question 5 DynamoDB auto scaling uses the AWS Application Auto Scaling service to dynamically adjust provisioned throughput capacity on your behalf, in response to actual traffic patterns. This enables a table or a global secondary index to increase its provisioned read and write capacity to handle sudden increases in traffic, without throttling. When the workload decreases, Application Auto Scaling decreases the throughput so that you don't pay for unused provisioned capacity. 

Option C is the best answer. DynamoDB Auto Scaling uses the AWS Application Auto Scaling service to dynamically adjust provisioned throughput capacity on your behalf. 

Option A is incorrect because an Application Load Balancer is not suitable to be used with DynamoDB and in addition, this will not increase the throughput of your DynamoDB table. 

Option B is incorrect because you usually put EC2 instances on an Auto Scaling Group, and not a DynamoDB table. 

Option D is incorrect because this is not a design principle for high throughput DynamoDB table. Using SQS is for handling queuing and polling the request. This will not increase the throughput of DynamoDB which is required in this situation. Read more at: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/AutoScaling.html