Môi trường:
Ubuntu 16.04
Ruby 2.3.1
Rails 5.0.3
Mysql server

Step 1: Khởi tạo project với Mysql
$ rails new [my-app] -d mysql
$ cd [my-app]
$ bundle install
thông tin username/password trong file config/database.yml để kết nối đến database

$ rails db:create
