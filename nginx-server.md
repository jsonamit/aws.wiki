**1. – Installing Nginx**

`sudo apt update`

`sudo apt install nginx`

**2. – Adjusting the Firewall**

`sudo ufw app list`

<img width="770" alt="image" src="https://github.com/jsonamit/aws/assets/24407167/8ea6c6a7-aee5-49b1-abcd-d9bc2b0373a7">

**Full Nginx**: This profile opens both port 80 (normal, unencrypted web traffic) and port 443 (TLS/SSL encrypted traffic)

**Nginx HTTP**: This profile opens only port 80 (normal, unencrypted web traffic)

**Nginx HTTPS**: This profile opens only port 443 (TLS/SSL encrypted traffic)

`sudo ufw allow 'Nginx HTTP'`

`sudo ufw status`

**3. – Checking your Web Server**

`systemctl status nginx`

**3. – To stop your web server**

`sudo systemctl stop nginx`

**4. – To start your web server**

`sudo systemctl start nginx`

**5. – To stop then start your web server**

`sudo systemctl restart nginx`

