Question 4: The company that you are working for has instructed you to create a cost-effective cloud solution for their online movie ticketing service. Your team has designed a solution of using a fleet of Spot EC2 instances to host the new ticketing web application. You requested a spot instance at a maximum price of $0.06/hr which has been fulfilled

immediately. After 45 minutes, the spot price increased to $0.08/hr and then your instance was terminated by AWS.    What was the total EC2 compute cost of running your spot instances?  

A) 0.06 B) 0.08 C) 0.07 D) 0.00

Answer to Q4: A Go back to Question 4 In this scenario, you don't need to pay at all hence, Option A is correct. If your Spot instance is terminated or stopped by Amazon EC2 in the first instance hour, you will not be charged for that usage. However, if you terminate the instance yourself, you will be charged to the nearest second. If the Spot instance is terminated or stopped by Amazon EC2 in any subsequent hour, you will be charged for your usage to the nearest second. If you are running on Windows and you terminate the instance yourself, you will be charged for an entire hour.