# Welcome to your CDK TypeScript project

This is a blank project for CDK development with TypeScript.


## Useful commands

* deploy sdk stack to create instance with configured network for further openvpn docker deployment:

repo: https://github.com/FairwayIQ/open_vpn

`cdk synt`
`cdk deploy`




#


# OpenVPN Setup on AWS EC2 with Docker


Prerequisites

AWS EC2 instance (Ubuntu 22.04)
Installed Docker and Docker Compose and ZSH

```zsh 

curl -fsSL https://get.docker.com | bash && sudo usermod -aG docker $USER && exit

sh -c "$(curl -fsSL https://raw.githubusercontent.com/CtrlPy/install_zsh_ohmyzsh.sh/main/install_zsh_ohmyzsh.sh)"

```

Steps
1. Create a docker-compose.yml file
Run the following command to create the docker-compose.yml file:

bash
Copy code

`touch docker-compose.yml`

2. Add OpenVPN configuration to docker-compose.yml
Open docker-compose.yml and copy the following configuration. Replace {path_to_save_openvpn_config} with the path where you want to store OpenVPN configuration files, e.g., /home/ubuntu/openvpn/.



bash
Copy code
```zsh
docker compose run --rm openvpn ovpn_genconfig -u udp://{vpn_server_address}


docker compose run --rm openvpn ovpn_initpki
```

During certificate generation, you'll be prompted to set a passphrase for the server certificate. Make sure to remember this passphrase, as it will be needed for generating client certificates.

4. Start the OpenVPN server
After initializing the server certificate, start the OpenVPN server:

bash
Copy code
```zsh
docker compose up -d openvpn
```

5. Create client certificates
To connect to your OpenVPN server, generate a client certificate. Replace {client_name} with a name for the client (e.g., my_phone).

bash
Copy code
```zsh
docker compose run --rm openvpn easyrsa build-client-full {client_name} nopass
```
Note: If you want additional security, remove the nopass option to require a passphrase for the client certificate.
```zsh
sudo chmod -R 755 ~/openvpn
ls ~/openvpn/pki/issued

```

6. Export the client certificate to .ovpn file

Export the client configuration to a .ovpn file, which can be used by the client to connect to the OpenVPN server.

bash
Copy code
```zsh
docker compose run --rm openvpn ovpn_getclient {client_name} > {client_name}.ovpn
```
```zsh
scp -i ~/.ssh/openvpn-plus.pem ubuntu@3.75.43.254:~/devops.ovpn ~/Downloads/
```
This file ({client_name}.ovpn) can now be shared with the client for connecting to the VPN.


On your laptop, create a folder for OpenVPN configurations, for example:

bash
Copy code:
```zsh
mkdir -p ~/vpn
```

bash
Copy code:
```zsh
mv ~/Downloads/devops.ovpn ~/vpn/
```
Step 4: Connect to the VPN through the OpenVPN console client

On Arch Linux, Ubuntu, Windows, the OpenVPN client is usually already installed. If not, install it:

bash
Copy code:
```zsh
sudo pacman -S openvpn #arch

sudo apt-get install openvpn #ubuntu

https://openvpn.net/client/ #windows download conect client
```
bash
Copy code

`sudo openvpn --config ~/vpn/devops.ovpn`


bash
Copy code

`curl ifconfig.me`

