db_script = <<~'SHELL'
  apt-get update
  DEBIAN_FRONTEND=noninteractive apt-get install -y mysql-server
  sed -i 's/^bind-address.*/bind-address = 192.168.56.12/' /etc/mysql/mysql.conf.d/mysqld.cnf
  systemctl restart mysql
  mysql -e "CREATE DATABASE IF NOT EXISTS wordpress;"
  mysql -e "CREATE USER IF NOT EXISTS 'wordpress'@'192.168.56.11' IDENTIFIED BY 'wppass123';"
  mysql -e "GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'192.168.56.11';"
SHELL

web_script = <<~'SHELL'
  apt-get update
  DEBIAN_FRONTEND=noninteractive apt-get install -y apache2 php libapache2-mod-php php-mysql
  curl -s https://wordpress.org/latest.tar.gz | tar zx -C /var/www
  cd /var/www/wordpress
  cp wp-config-sample.php wp-config.php
  sed -i 's/database_name_here/wordpress/; s/username_here/wordpress/; s/password_here/wppass123/; s/localhost/192.168.56.12/' wp-config.php
  chown -R www-data:www-data /var/www/wordpress
  sed -i 's|/var/www/html|/var/www/wordpress|' /etc/apache2/sites-available/000-default.conf
  systemctl restart apache2
SHELL

Vagrant.configure("2") do |config|
  config.vm.box = "bento/ubuntu-22.04"

  config.vm.define "db" do |db|
    db.vm.hostname = "db"
    db.vm.network "private_network", ip: "192.168.56.12"
    db.vm.provision "shell", inline: db_script
  end

  config.vm.define "web" do |web|
    web.vm.hostname = "web"
    web.vm.network "private_network", ip: "192.168.56.11"
    web.vm.provision "shell", inline: web_script
  end
end
