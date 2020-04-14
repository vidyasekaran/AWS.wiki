Question 12: Which of the following is incorrect with regards to Private IP addresses? 

A) In Amazon EC2 classic, the private IP addresses are only returned to Amazon EC2 when the instance is stopped or terminated

B) In Amazon VPC, an instance retains its private IP addresses when the instance is stopped.              
C) In Amazon VPC, an instance does NOT retain its private IP addresses when the instance is stopped.              
D) In Amazon EC2 classic, the private IP address is associated exclusively with the instance for its lifetime Check Answer to Q12

Answer to Q12: C Go back to Question 12 The following is true with regards to Private IP addressing. For instances launched in a VPC, a private IPv4 address remains associated with the network interface when the instance is stopped and restarted, and is released when the instance is terminated. For instances launched in EC2-Classic, we release the private IPv4 address when the instance is stopped or terminated. If you restart your stopped instance, it receives a new private IPv4 address. For more information on IP addressing, please refer to the below link: http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html Go back to Question 12
