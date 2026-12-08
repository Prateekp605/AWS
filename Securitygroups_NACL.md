<h2>Traffic</h2>
AWS security groups control the inbound and outbound traffic.
<img width="1290" height="807" alt="image" src="https://github.com/user-attachments/assets/debf83b9-5cdc-444c-83c2-39b8a3652b11" />
The default security groups allows all outbound traffic <u><b>except port 25</b>- because it's a mailing service.</u>
<p>
<u>Only resource associated with the same security groups are allowed in inbound.</u>
</p>
<h2>NACL</h2>
<b>Network access control List supports both Deny and allow. So you can deny certain IP addressed or allow certain, unlike security groups that just allows.</b>
<u>
How They Work Together (Layered Defense)

Think of a NACL as the neighborhood gate around an entire subnet, and a Security Group as the locked front door on a specific house (your EC2 instance) inside that neighborhood:
1. At the Subnet Gate (Default NACL): Traffic arrives at the subnet. Because the default NACL allows all inbound traffic, the gate swings open and lets the traffic enter the subnet.
2. At the Instance Door (Default Security Group): The traffic reaches your EC2 instance. Because the default Security Group has no inbound allow rules (other than from the same security group), it implicitly blocks external traffic at the instance level.
</u>
