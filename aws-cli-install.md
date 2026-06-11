# code to install  aws cli 

# Update package list
sudo apt update

# Install unzip
sudo apt install unzip -y

# Download AWS CLI v2
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"

# Extract the ZIP file
unzip awscliv2.zip

# Install AWS CLI
sudo ./aws/install

aws --version

If you need to use AWS CLI from this EC2 instance, configure it with credentials:

aws configure

It will ask for:

AWS Access Key ID:
AWS Secret Access Key:
Default region name: us-east-1
Default output format: json