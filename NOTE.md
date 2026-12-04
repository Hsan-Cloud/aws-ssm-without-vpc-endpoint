# Technical Notes

## SSM Without VPC Endpoint

### Objective

Access private EC2 instances using AWS Systems Manager Session Manager without creating Interface VPC Endpoints.

### Architecture

```text
Local Machine
     |
     v
AWS Systems Manager
     |
     v
Private EC2 Instance
     |
     v
Private Route Table
     |
     v
NAT Gateway
     |
     v
Internet Gateway
     |
     v
AWS Public SSM Endpoints
```

### Required Components

- Private EC2 instances
- SSM Agent
- IAM Instance Profile
- `AmazonSSMManagedInstanceCore` policy
- NAT Gateway
- Internet Gateway
- Private route table
- Outbound network connectivity

### Key Configuration

**IAM Role:** Allows EC2 instances to communicate with Systems Manager.

**SSM Agent:** Initiates outbound communication with AWS SSM endpoints.

**NAT Gateway:** Provides internet connectivity for private EC2 instances.

**Security Group:** Allows outbound traffic. No inbound rules are configured.

### Why No VPC Endpoint?

Private EC2 instances can communicate with AWS public SSM endpoints through a NAT Gateway.

Therefore, Interface VPC Endpoints are not required for this demo.

### Connection Command

```bash
aws ssm start-session --target <INSTANCE_ID>
```

### Important Points

- No public IP on private EC2 instances.
- No SSH access required.
- No Bastion Host required.
- No Interface VPC Endpoints.
- One NAT Gateway serves three private subnets.
- Two EC2 instances are deployed.

### Cost Considerations

NAT Gateway, Elastic IP, EC2 and EBS resources may incur AWS charges.

Destroy resources after testing:

```bash
terraform destroy
```

### Learning Focus

Understand the relationship between IAM permissions, SSM Agent, NAT Gateway and private subnet routing.
