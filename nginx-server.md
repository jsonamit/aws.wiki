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

**4. – To stop your web server**

`sudo systemctl stop nginx`

**5. – To start your web server**

`sudo systemctl start nginx`

**6. – To stop then start your web server**

`sudo systemctl restart nginx`

**7. – To reload web server**

`sudo systemctl reload nginx`

**8 – Setting Up Server Blocks (Recommended)**

`sudo mkdir -p /var/www/your_domain/html`

**9 - Next, assign ownership of the directory with the $USER environment variable**

`sudo chown -R $USER:$USER /var/www/your_domain/html`

**10 - create a sample index.html page using nano or your favorite editor**

`sudo nano /var/www/your_domain/html/index.html`

<img width="663" alt="image" src="https://github.com/jsonamit/aws/assets/24407167/f447a58a-c21c-4fad-bca0-34e19748544d">

**For Nginx to serve this content, it’s necessary to create a server block with the correct directives. Instead of modifying the default configuration file directly, let’s make a new one at `/etc/nginx/sites-available/your_domain`**

`sudo nano /etc/nginx/sites-available/your_domain`

    server {
        listen 80;
        listen [::]:80;

        root /var/www/your_domain/html;
        index index.html index.htm index.nginx-debian.html;

        server_name your_domain www.your_domain;

        location / {
                try_files $uri $uri/ =404;
        }
    }

**Next, let’s enable the file by creating a link from it to the sites-enabled directory, which Nginx reads from during startup:**

`sudo ln -s /etc/nginx/sites-available/your_domain /etc/nginx/sites-enabled/`
