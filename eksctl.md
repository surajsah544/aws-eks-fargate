# Download the latest eksctl release
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" -o eksctl.tar.gz

# Extract the archive
tar -xzf eksctl.tar.gz

# Move eksctl to a directory in your PATH
sudo mv eksctl /usr/local/bin/

# Verify the installation
eksctl version