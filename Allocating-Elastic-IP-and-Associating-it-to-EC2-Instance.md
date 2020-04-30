Allocating Elastic IP and Associating it to EC2 Instance
Lab Details:
This lab walks you through the steps to launch and configure a virtual machine in the Amazon cloud.

You will practice using Amazon Machine Images to launch Amazon EC2 Instances and use key pairs for SSH authentication to log into your instance. You will create a web page and publish it.

You will allocate and associate an Elastic IP.

Duration: 45 minutes

AWS Region: US East (N. Virginia)

 

Tasks:
Log into AWS Management Console.

Create an Amazon Linux Instance from an Amazon Linux AMI

Find your instance in the AWS Management Console.

SSH into your instance and configure your server as a web server.

Create and publish a sample test.html file.

Test the page with the public IP address of EC2 Instance created.

Allocate an Elastic IP and associate it to the EC2 Instance.

Test the page with Elastic IP address of EC2 Instance.

Launching Lab Environment
Make sure to sign out of the existing AWS Account before you start a new lab session (if you have already logged into one). Check FAQs and Troubleshooting for Labs , if you face any issues.

Launch lab environment by clicking on . This will create an AWS environment with the resources required for this lab.

Once your lab environment is created successfully,  will be active. Click on , this will open your AWS Console Account for this lab in a new tab.

Note : If you have completed one lab, make sure to sign out of the AWS account before starting a new lab. If you face any issues, please go through FAQs and Troubleshooting for Labs.
 
Steps
Launching an EC2 Instance
Navigate to EC2 by clicking on the  menu in the top, then click on  in the  section.

Click on 

Choose an Amazon Machine Image (AMI): 

Choose an Instance Type: select  and then click on the 

Configure Instance Details: No need to change anything in this step, click on 

Add Storage: No need to change anything in this step, click on 

Add Tags: Click on 

Key    : Name

Value    : MyEC2Server

Click on 

Configure Security Group:

To add SSH,

Choose Type: 

Source:  (Allow specific IP address) or (From ALL IP addresses accessible).

For HTTP,

Click on 

Choose Type: HTTP 

Source:  (Allow specific IP address) or  (From ALL IP addresses accessible).

For HTTPS, 

Click on 

Choose Type: HTTPS 

Source: (Allow specific IP address) or  (From ALL IP addresses accessible).

After that click on 

Review and Launch : Review all settings and click on .

Key Pair : Create a new key Pair and click on  after that click on .

Launch Status: Your instance is now launching, Click on the instance ID and wait for complete initialization of instance till status change to 



Note down the sample IPv4 Public IP Address of the EC2 instance. A sample is shown in the screenshot below.



SSH into EC2 Instance
Please follow the steps in SSH into EC2 Instance.

Install an Apache Server
Switch to root user

 sudo -s

Now run the updates using the following command: 

yum -y update

Once completed, lets install and run an apache server

Install the Apache web server: 

yum install httpd

When prompted, press "Y" to confirm.

Start the web server 

systemctl start httpd

Now enable httpd: 

systemctl enable httpd

Check the web server status

systemctl status httpd

You can see the active status is running.

You can test that your web server is properly installed and started by entering the public IP address of your EC2 instance in the address bar of a web browser. If your web server is running you will see the Apache test page. If you don't see the Apache test page, then verify whether you followed the above steps properly and check your inbound rules for the security group that you created.

Create and publish page
After installing apache server, navigate to the html folder where we will put our html page to be published. Use command:

cd /var/www/html/

Create a sample test.html file using nano editor: 

nano test.html

Enter sample HTML content provided below in the file and save the file with Ctrl+X. Click Y to confirm the save, then press Enter to confirm filename.

<HTML>Hi Whizlabs, I am a public page</HTML>

Restart the web server by using the following command: 

systemctl restart httpd

Now enter the file name after the public IP which you got when you created ec2 instance in the browser. You will now be able to see the HTML content.

Sample URL: 52.90.56.138/test.html

               

 Allocating Elastic IP Address

To use an Elastic IP address, you need to allocate one to your account and then associate it with your instance or a network interface.

Navigate to EC2. Under  click on  under  section.

Click on 

Click on allocate directly as there are no changes to be made.



You can see that the Elastic IP has been allocated successfully as shown below.



Associating an Elastic IP Address with a Running Instance
Select the Elastic IP address created and click on Actions. Click on Associate Elastic IP address.



Associate Elastic IP address

Resource Type: Click on instance 

Choose your instance in the drop down below as shown below. 

Leave default values for the remaining fields and click on Associate.



Now you can see that the instance is associated with the Elastic IP address.



Go to the EC2 Instance and check the IPv4 Public IP and it should be the same as Elastic IP.  



Next we will check the web page by entering the Elastic IP address instead of the previous Public IP.

 Sample URL: 3.208.115.72/test.html



Completion and Conclusion
You have successfully created and launched an EC2 Instance.

You have logged into EC2 instance by SSH,  installed Apache server and published a page.

You have allocated an Elastic IP address and associated it to the running instance.

You have checked the web page with Elastic IP address to make sure it works correctly.

End Lab
Sign out of the AWS Account.

You have successfully completed the lab.

Once you have completed the steps click on  from your whizlabs dashboard.