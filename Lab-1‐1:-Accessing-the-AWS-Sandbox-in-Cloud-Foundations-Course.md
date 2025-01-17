The first thing I did was navigate to the sandbox module on the AWS canvas which took me to the AWS academy sandbox terminal
![{F284B126-836F-4520-B34A-61E4642DCE4E}](https://github.com/user-attachments/assets/08fa6f5a-d9c5-4dd4-986e-2b96a50d40e6)

From there I was able to do the first deliverable which was to enter "aws sts get-caller-identity"
![{40DBE1EE-A3DE-4D81-B618-2B3E9A23AA3E}](https://github.com/user-attachments/assets/2b93dd7d-b46b-4465-abf8-0f7b577f2204)

For the next deliverable, I clicked on the "AWS" button in the sandbox 
![{B0A856CD-3784-4DE6-A314-9CB8EF1512FD}](https://github.com/user-attachments/assets/fb894829-2fac-4cad-a07a-1235da2baad6)
This took me to the AWS console
![{8AC064A9-5EB6-46D0-A017-868463076840}](https://github.com/user-attachments/assets/2c6d719c-fc81-4bb4-9e62-5befc3ea0fd2)
In the search bar I searched EC2, and went to "instances" > "launch instances" and launched an instance named "Michael EC2 server" using the following settings (Amazon Linux, t2.micro free tier, Default vockey key pair, allow inbound SSH from anywhere)

EC2 instance running in console:
![{8E3B9B3D-2779-4FC6-86A5-5850139BA3C6}](https://github.com/user-attachments/assets/a25658e9-3b16-467c-ae0d-00cd91c01b58)

From the workbench console, I clicked on the "details" button and downloaded the .pem file for the key. I then followed the instructions on the sandbox page to connect to the EC2 server via powershell. I ran "ssh -i labsuser.pem ec2-user@<ip-address>" from the downloads folder in powershell  which successfully connected me to the EC2 server 
![{FD910C2C-B270-4C1D-9A3E-3BE59BFF0D1C}](https://github.com/user-attachments/assets/32761bd3-ef34-488f-b1ef-4e8fbc3014f6)



