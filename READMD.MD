# Terraform AWS EC2 Module

* Inputs:
 ami_id (Optional): ami_id is optional. Default value is mi-0220d79f3f480ecf5
 security_group_ids (Optional): list of security group ids. defaut is sg-088bbd993cbc52b59
 instance_type (Optional): Default value is t3.micro
 tags (Optional): Default value is empty.

 * Outputs:
 public_ip: outputs the public IP of the instance created.
 private_ip: outputs the private IP of the instance created.
 instance_id: outputs the instance ID created.

