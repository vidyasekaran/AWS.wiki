Question 3: You are running an instance store-based instance. You shut down and then start the instance. You then notice that the data which you have saved earlier is no longer available. What might be the cause of this? 

Choose the correct answer from the options below: 
A) The volume was not big enough to handle all the processing data 
B) The EC2 instance was using EBS backed root volumes, which are ephemeral and only live for the life of the instance             
C) The EC2 instance was using instance store volumes, which are ephemeral and only live for the life of the instance              
D) The instance might have been compromised

Answer to Q3: C 

The data in an instance store persists only during the lifetime of its associated instance. If an instance reboots (intentionally or unintentionally), data in the instance store persists. However, data in the instance store is lost

