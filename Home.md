Welcome to the aws-cli-command wiki!
# AWS CLI Commands:

# 1) IAM 
### Prerequisite:
**AWS cli configured with Access key and secret access of a IAM User with IAM Administrator access policy attached.**
 

## **Create User:**
aws iam create-user --user-name Dave

## **Create Group:**
aws iam create-group --group-name Developer

## **Add user to group:**
aws iam add-user-to-group --user-name Dave --group-name Developer

**Create policy:**
aws iam create-policy --policy-name new-policy --policy-document file://policy

**Attach policy:**
aws iam attach-user-policy --policy-arn arn:aws:iam:ACCOUNT-ID:aws:policy/new-policy --user-name Dave

**Create Access keys for User:**
aws iam create-access-key --user-name Dave

**Remove User from Group:**
aws iam remove-user-from-group --user-name Dave --group-name   Developer

Delete user:
aws iam delete-user --user-name Dave

Delete Group:
aws iam delete-group --group-name Developer

Delete Policy:
aws iam delete-policy --policy-arn arnlaunchlaunchlaunch:aws:iam::account-id:policy/new-policy

2) EC2 
Prerequisite:

-> AWS cli configured with Access key and secret access of a IAM User with EC2 Full access policy attached.
Launch Instance 
aws ec2 run-instances --image-id ami-1a2b3c4d --count 1 --instance-type c3.large --key-name MyKeyPair --security-groups MySecurityGroup
Launch Instance in AZ using Subnet
aws ec2 run-instances --image-id ami-abc12345 --count 1 --instance-type t2.micro --key-name MyKeyPair --security-group-ids sg-1a2b3c4d --subnet-id subnet-6e7f829e


Launch Instance and run bootstrap script
aws ec2 run-instances --image-id ami-abc1234 --count 1 --instance-type m4.large --key-name keypair --user-data file://my_script.txt --subnet-id subnet-abcd1234 --security-group-ids sg-abcd1234
Stop a Running Instance
aws ec2 stop-instances --instance-ids i-1234567890abcdef0
Start a non-running Instance
aws ec2 start-instances --instance-ids i-1234567890abcdef0
Reboot a Instance
aws ec2 reboot-instances --instance-ids i-1234567890abcdef5
Associate Elastic IP to Instance 
aws ec2 associate-address --instance-id i-0b263919b6498b123 --allocation-id eipalloc-64d5890a
Attach Block Volume
aws ec2 attach-volume --volume-id vol-1234567890abcdef0 --instance-id i-01474ef662b89480 --device /dev/sdf
Attach ENI 
aws ec2 attach-network-interface --network-interface-id eni-e5aa89a3 --instance-id i-1234567890abcdef0 --device-index 1

Create Image 
aws ec2 create-image --instance-id i-1234567890abcdef0 --name "My server" --description "An AMI for my server"
Create Key Pair
aws ec2 create-key-pair --key-name MyKeyPair
Create Security Group
aws ec2 create-security-group --group-name MySecurityGroup --description "My security group"
Create Snapshot of Volume
aws ec2 create-snapshot --volume-id vol-1234567890abcdef0 --description "This is my root volume snapshot
Create Volume
aws ec2 create-volume --size 80 --region us-east-1 --availability-zone us-east-1a --volume-type gp2
Delete Key pair
aws ec2 delete-key-pair --key-name MyKeyPair
Delete Snapshot 
aws ec2 delete-snapshot --snapshot-id snap-1234567890abcdef0

Delete Security Group 
aws ec2 delete-security-group --group-name MySecurityGroup
Delete Volume 
aws ec2 delete-volume --volume-id vol-049df61146c4d7901
Detach Volume
aws ec2 detach-volume --volume-id vol-1234567890abcdef0
3) S3
Copying a local file to S3
aws s3 cp test.txt s3://mybucket/test2.txt
Copying a local file to S3 with an expiration date
aws s3 cp test.txt s3://mybucket/test2.txt --expires 2014-10-01T20:30:00Z
Copying a file from S3 to S3
aws s3 cp s3://mybucket/test.txt s3://mybucket/test2.txt
Copying an S3 object to a local file
aws s3 cp s3://mybucket/test.txt test2.txt
 
Copying an S3 object from one bucket to another
aws s3 cp s3://mybucket/test.txt s3://mybucket2/
Recursively copying S3 objects to a local directory
aws s3 cp s3://mybucket . --recursive
Recursively copying local files to S3
aws s3 cp myDir s3://mybucket/ --recursive --exclude "*.jpg"
List Buckets in AWS Account
AWS S3 ls 
List Content of a S3 Bucket
aws s3 ls s3://mybucket
Create S3 bucket
aws s3 mb s3://mybucket --region us-west-1
Move File from local system to S3
aws s3 mv test.txt s3://mybucket/test2.txt
Pre Signed object url
aws s3 presign s3://awsexamplebucket/test2.txt --expires-in 604800
Remove a Bucket
aws s3 rb s3://mybucket
Delete Object in S3 bucket
aws s3 rm s3://mybucket/test2.txt
Sync local data to s3 bucket
aws s3 sync . s3://mybucket
Sync two s3 buckets
aws s3 sync s3://mybucket s3://mybucket2































