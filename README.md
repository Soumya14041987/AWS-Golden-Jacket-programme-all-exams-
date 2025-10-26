arn:aws:iam::430118838496:instance-profile/cmtr-9a81a0f7-ec2-sms-instance_profile

https://docs.aws.amazon.com/cdk/v2/guide/home.html

https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-x86_64.zip

Install Python for Linux (Ubuntu/Debian):
sudo apt update \
sudo apt install software-properties-common \
sudo add-apt-repository ppa:deadsnakes/ppa \
sudo apt install python3.11 python3.11-venv python3.11-dev

Note: If you have a preinstalled other version, you need to install the SAME version that you want to use for the runtime. You need update default command using to your new version:

sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.11 0

Check your priority status of versions:

sudo update-alternatives --config python3

Install AWS CLI for Linux (Ubuntu/Debian):
cd /tmp \
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" \
unzip awscliv2.zip \
sudo ./aws/install

Install Docker for Linux (Ubuntu/Debian):
curl -fsSL https://get.docker.com -o get-docker.sh \
sudo sh get-docker.sh

Install AWS SAM CLI for Linux (Ubuntu/Debian):

For x86_64:

wget https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-x86_64.zip \
unzip aws-sam-cli-linux-x86_64.zip -d sam-installation \
sudo ./sam-installation/installl

For arm64:
wget https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-arm64.zip \
unzip aws-sam-cli-linux-arm64.zip -d sam-installation \
sudo ./sam-installation/installl