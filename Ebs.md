Question 3: You are running an instance store-based instance. You shut down and then start the instance. You then notice that the data which you have saved earlier is no longer available. What might be the cause of this? 

Choose the correct answer from the options below: 
A) The volume was not big enough to handle all the processing data 
B) The EC2 instance was using EBS backed root volumes, which are ephemeral and only live for the life of the instance             
C) The EC2 instance was using instance store volumes, which are ephemeral and only live for the life of the instance              
D) The instance might have been compromised

Answer to Q3: C 

The data in an instance store persists only during the lifetime of its associated instance. If an instance reboots (intentionally or unintentionally), data in the instance store persists. However, data in the instance store is lost

2. Question 9: You have launched a new enterprise application with a web server and a database. You are using a large EC2 Instance with one 500 GB EBS volume to host a relational database. Upon checking the performance, it shows that write throughput to the database needs to be improved.    Which of the following is the most suitable configuration to help you achieve this requirement? (Choose 2)

A) Set up a standard RAID 0 configuration with two EBS Volumes B) Re-launch the instance with a Paravirtual (PV) AMI and enable Enhanced Networking C) Use a standard RAID 1 configuration with two EBS Volumes D) Set up the EC2 instance in a placement group E) Increase the size of the EC2 Instance

Answer to Q9: A,E Go back to Question 9 The goal here is to increase the write performance of the database hosted in an EC2 instance. You can achieve this by either setting up a standard RAID 0 configuration or simply by increasing the size of the EC2 instance. Some EC2 instance types can drive more I/O throughput than what you can provision for a single EBS volume. You can join multiple gp2, io1, st1, or sc1 volumes together in a RAID 0 configuration to use the available bandwidth for these instances. With Amazon EBS, you can use any of the standard RAID configurations that you can use with a traditional bare metal server, if that particular RAID configuration is supported by the operating system for your instance. This is because all RAID is accomplished at the software level. For greater I/O performance than you can achieve with a single volume, RAID 0 can stripe multiple volumes together; for on-instance redundancy, RAID 1 can mirror two volumes together. Take note that HVM AMIs are required to take advantage of enhanced networking and GPU processing. In order to pass through instructions to specialized network and GPU devices, the OS needs to be able to have access to the native hardware platform which the HVM virtualization provides.  
Option B is incorrect because although the Enhanced Networking feature can provide higher I/O performance and lower CPU utilization to your EC2 instance, you must use an HVM AMI instead of PV AMI. 
Option C is incorrect because the main use case for RAID 1 is to provide mirroring, redundancy, and fault-tolerance. RAID 0 is a more suitable option for providing faster read and write operations, compared with RAID 1. Option D is incorrect because the placement groups feature is primarily used for inter-instance communication.

