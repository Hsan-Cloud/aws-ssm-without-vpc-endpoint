# SSM Without VPC Endpoint

A Terraform demo project demonstrating how to access private EC2 instances using **AWS Systems Manager (SSM) Session Manager without VPC Interface Endpoints**.

Instead of using AWS PrivateLink, this architecture uses a NAT Gateway to allow private EC2 instances to communicate with AWS public SSM endpoints.

## Architecture

```text
             Local Machine
                  |
                  | AWS CLI
                  v
          AWS Systems Manager
                  |
                  | Session Manager
                  |
+---------------------------------------+
|                 AWS VPC               |
|                                       |
|  Public Subnet                        |
|  +------------------+                 |
|  |   NAT Gateway    |                 |
|  +--------+---------+                 |
|           |                           |
|           |                           |
|  Private Subnets                      |
|  +------------------+                 |
|  | Private EC2 #01  |                 |
|  | Ubuntu 24.04     |                 |
|  +------------------+                 |
|                                       |
|  +------------------+                 |
|  | Private EC2 #02  |                 |
|  | Ubuntu 24.04     |                 |
|  +------------------+                 |
|                                       |
|  Default Route: 0.0.0.0/0 -> NAT      |
+---------------------------------------+
                  |
                  v
          AWS Public SSM Endpoints
```

## AWS Resources

| Resource | Configuration |
|---|---|
| Region | ap-northeast-1 |
| VPC | 10.0.0.0/16 |
| Public Subnets | 3 |
| Private Subnets | 3 |
| EC2 Instances | 2 |
| Instance Type | t3.micro |
| AMI | Ubuntu 24.04 LTS |
| NAT Gateway | 1 |
| Elastic IP | 1 |
| IAM Policy | AmazonSSMManagedInstanceCore |
| VPC Endpoints | Not Used |

## How It Works

1. EC2 instances are deployed in private subnets without public IP addresses.
2. An IAM Instance Profile provides the required permissions to the SSM Agent.
3. The SSM Agent initiates outbound HTTPS communication with AWS Systems Manager.
4. Private subnet route tables forward outbound traffic to the NAT Gateway.
5. The NAT Gateway provides connectivity to AWS public SSM endpoints.
6. Administrators connect to private EC2 instances using Session Manager.

## Prerequisites

- AWS Account
- AWS CLI
- Terraform >= 1.12
- AWS Provider >= 6.0.0
- Session Manager Plugin
- Appropriate AWS IAM permissions

Verify installations:

```bash
terraform version
aws --version
session-manager-plugin --version
```

## Deployment


**2. Initialize Terraform**

```bash
terraform init
```

**3. Format and validate**

```bash
terraform fmt -recursive
terraform validate
```

**4. Review infrastructure changes**

```bash
terraform plan
```

**5. Deploy AWS infrastructure**

```bash
terraform apply terraform apply -auto-approve
```

## Connect to Private EC2 Instances

Get the EC2 instance IDs:

```bash
terraform output instance_ids
```

Get the Session Manager commands:

```bash
terraform output session_manager_commands
```

Connect to an instance:

```bash
aws ssm start-session --target <INSTANCE_ID>
```

No SSH key, public IP address, or Bastion Host is required.

### Terraform Outputs
```
Outputs:

instance_ids = {
  "instance01" = "i-xxxxxxxxxxxxxxxxx"
  "instance02" = "i-xxxxxxxxxxxxxxxxx"
  "instance03" = "i-xxxxxxxxxxxxxxxxx"
}
session_manager_commands = {
  "instance01" = "aws ssm start-session --target i-xxxxxxxxxxxxxxxxx"
  "instance02" = "aws ssm start-session --target i-xxxxxxxxxxxxxxxxx"
  "instance03" = "aws ssm start-session --target i-xxxxxxxxxxxxxxxxx"
}
session_manager_role_arn = "arn:aws:iam::xxxxxxxxxxxx:role/frontend-session-manager-role"
vpc_endpoints = {
  "ec2_messages" = "vpce-xxxxxxxxxxxxxxxxx"
  "ssm" = "vpce-xxxxxxxxxxxxxxxxx"
  "ssm_messages" = "vpce-xxxxxxxxxxxxxxxxx"
}
```

## To Connect to your private EC2 instances
### To connect to private instance 01
```
$ aws ssm start-session --target i-xxxxxxxxxxxxxxxxx

Starting session with SessionId: master-admin-lc4od36lkd9hi7rk4xku47u95a
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 02:80:94:4d:b5:01 brd ff:ff:ff:ff:ff:ff
    inet 10.0.253.20/24 metric 100 brd 10.0.253.255 scope global dynamic enX0
       valid_lft 2616sec preferred_lft 2616sec
    inet6 fe80::80:94ff:fe4d:b501/64 scope link 
       valid_lft forever preferred_lft forever
$ hostname
ip-10-0-253-25
```
### To connect to private instance 02
```
$ aws ssm start-session --target i-xxxxxxxxxxxxxxxxx

Starting session with SessionId: master-admin-cba4qvag3ecg9gnipxi6fenrzl
$ 
$ 
$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enX0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc fq_codel state UP group default qlen 1000
    link/ether 06:09:dc:b6:8b:27 brd ff:ff:ff:ff:ff:ff
    inet 10.0.254.231/24 metric 100 brd 10.0.254.255 scope global dynamic enX0
       valid_lft 2494sec preferred_lft 2494sec
    inet6 fe80::409:dcff:feb6:8b27/64 scope link 
       valid_lft forever preferred_lft forever
```

## Troubleshooting

Check SSM Agent status:

```bash
sudo systemctl status snap.amazon-ssm-agent
```

Check SSM Agent logs:

```bash
sudo journalctl -u snap.amazon-ssm-agent -f
```

Test AWS SSM endpoint connectivity:

```bash
curl -I https://ssm.ap-northeast-1.amazonaws.com
```

Common issues:

- SSM Agent is not running.
- IAM Instance Profile is missing.
- NAT Gateway is unavailable.
- Private route table is incorrectly configured.
- Outbound HTTPS connectivity is blocked.
- Administrator lacks `ssm:StartSession` permission.

## Cleanup

Destroy all Terraform-managed resources after testing:

```bash
terraform destroy
```

## Key Learning Outcomes

- AWS Systems Manager Session Manager
- IAM Roles and Instance Profiles
- Private EC2 connectivity
- NAT Gateway and Internet Gateway
- Private and public route tables
- Terraform infrastructure provisioning
- NAT Gateway vs Interface VPC Endpoints


## References

- [AWS Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)
- [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
- [NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
- [VPC Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html)

---


