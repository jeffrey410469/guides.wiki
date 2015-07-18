## Ubuntu 主機安裝與 Capistrano

### Ubuntu 14.04(64bit, 1 GB ram) + Ruby 2.2.0 + Rails 4.2.0 with RVM deployment


### Update and upgrade system

* `sudo apt-get update`
* `sudo apt-get upgrade`

### Install mysql

* `sudo apt-get install mysql-server`
* `sudo apt-get install libmysqlclient-dev`

### 安裝 PostgreSQL
```
apt-get install postgresql postgresql-contrib libpq-dev
新增 postgres 中的 user
sudo -u postgres psql
會進入 postgresql 的互動介面，接著我們要建立 user
CREATE USER <username> SUPERUSER PASSWORD 'password' LOGIN;
(最後的分號不能少)
調整 postgresql 認證身份的方式，從 peer 改成 md5
sudo vim /etc/postgresql/9.4/main/pg_hba.conf
local   all   all  md5
sudo service postgresql restart
```

### Changing the Time Zone

`sudo dpkg-reconfigure tzdata`

### Install Build Tools and Library for Ruby 2.2.0

`sudo apt-get install build-essential zlib1g-dev libssl-dev libreadline5 libyaml-dev`


### Create user: apps

```
sudo adduser apps
sudo passwd apps
sudo vim /etc/sudoers
在 root 下方加入 
apps ALL=(ALL:ALL) ALL
apps ALL=(ALL) NOPASSWD: ALL
```
make apps have sudo power

## switch to apps

```
sudo su apps
```

### Install ruby with rvm

```
取得 rvm 的安全序號
gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
安裝 rvm 同時安裝 ruby 2.2
curl -L https://get.rvm.io | bash -s stable --ruby=2.2.0
啟動 rvm 
source /home/apps/.rvm/scripts/rvm
```

### Install Bundler

`gem install bundler`

### Install libcurl4-openssl-dev for passenger

`sudo aptitude install libcurl4-openssl-dev`

### Install XML parser

`sudo apt-get install libxml2 libxml2-dev libxslt1-dev`

### Nokogiri

`gem install nokogiri`

### Install node.js

`sudo apt-get install nodejs`

或者手動編譯

<https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager>

```
apt-get install python g++ make
mkdir ~/nodejs && cd $_
wget -N http://nodejs.org/dist/node-latest.tar.gz
tar xzvf node-latest.tar.gz && cd `ls -rd node-v*`
./configure
make install
```

### Install passenger

`gem install passenger`

### Install nginx
使用 =< 1 GB ram 的機器在 compile Nginx 時會遇到 Ram 不足的問題（memory swap）
我們要把一塊硬碟拿來幫忙分攤 Ram
請執行以下三項指令:

```
sudo dd if=/dev/zero of=/swap bs=1M count=1024
(如果 512mb 就請輸入 512)
sudo mkswap /swap
sudo swapon /swap
這樣 compile Nginx 時就不會出問題
```

複製底下的 output
```
which passenger-install-nginx-module
```

然後把 output 用 `rvmsudo` 執行

```
rvmsudo OUTPUT
```

```
# Choose "download, compile, and install Nginx for me"
# Accept defaults for any other questions it asks you
```
### setup a script to control Nginx

```
cd
git clone git://github.com/jnstq/rails-nginx-passenger-ubuntu.git
sudo mv rails-nginx-passenger-ubuntu/nginx/nginx /etc/init.d/nginx
sudo chown root:root /etc/init.d/nginx
sudo /etc/init.d/nginx restart
```

### set up nginx.conf

> vi /opt/nginx/conf/nginx.conf

#### insert following codes into the /opt/nginx/conf/nginx.conf

```
server {
      listen 80;
      server_name my_project.cc;
      root /home/apps/my_project/current/public;
      passenger_enabled on;
    }
```

### Install imagemagick

* `sudo apt-get remove imagemagick`
* `sudo apt-get install libmagickcore-dev libmagickwand-dev`

* 下載 ImageMaigck
* ./configure
* make
* sudo make install

然後 vim .bash_profile 加入

```
 LD_LIBRARY_PATH=/usr/local/lib
```



### Install mini-magick

`gem install minimagick`

### Install git

`sudo apt-get install git`



### create folder for the project

```
sudo su apps
cd ~
mkdir ~/my_project
```
### set up deploy key for apps (請注意，不是你開發的電腦，而是在 production 主機上執行)
```
ssh-keygen
more ~/.ssh/id_rsa.pub
pbcopy < ~/.ssh/id_rsa.pub
```
#### Add the SSH key to GitHub


* browse github project page
* click "Admin"
* click "Deploy keys"
* click "Add deploy key"
* input "Title"
* Paste the key into the "Key" field
* Click "Add key"
* Confirm the action by entering your GitHub password

#### Authenticate Github
```
ssh -T git@github.com
```

### Set up authorized keys for developers(將自己開發機器的 key 加到 server 上)

`vim /home/apps/.ssh/authorized_keys`


Paste the ssh public keys into the "/home/apps/.ssh/authorized_keys" file

（複製本機的id_rsa.pub貼在server的authorized_keys檔案內）


### 使用 Capistrano 3 部署
先將 database.yml、secrets.yml 等檔案放到正確的位置
`/home/apps/my_project/shared/config`

Gemfile
Paste following codes into the "/Gemfile" file, and bundle install

``` ruby
group :development do
  gem 'capistrano'
  gem 'capistrano-rvm'
  gem 'capistrano-rails'
end
```
run `cap install`

Edit Capfile
```
# Load DSL and set up stages
require 'capistrano/setup'

# Include default deployment tasks
require 'capistrano/deploy'

require 'capistrano/rvm'
# require 'capistrano/rbenv'
# require 'capistrano/chruby'
require 'capistrano/rails'
# require 'capistrano/bundler'
# require 'capistrano/rails/assets'
# require 'capistrano/rails/migrations'

# require 'capistrano/passenger'

# Load custom tasks from `lib/capistrano/tasks' if you have any defined
Dir.glob('lib/capistrano/tasks/*.rake').each { |r| import r }

```

Edit config/deploy.rb
```
lock '3.3.5'

set :application, "myapp"

set :scm, :git
set :repo_url,  "git@github.com:myapp.git"


# set :ssh_options, {
#   forward_agent: true,
#   port: 3456
# }

set :log_level, :info

set :linked_files, %w{config/database.yml config/secrets.yml}
set :linked_dirs, %w{bin log tmp vendor/bundle}

SSHKit.config.command_map[:rake]  = "bundle exec rake" #8
SSHKit.config.command_map[:rails] = "bundle exec rails"

set :keep_releases, 20

namespace :deploy do

  desc "Restart application"
  task :restart do
    on roles(:app), in: :sequence, wait: 5 do
      execute :touch, release_path.join("tmp/restart.txt")
    end
  end

  after :finishing, "deploy:cleanup"

end
```

Edit stages(我的專案中有 Staging / Production)
Staging
```
role :app, %w{apps@myapp.com}
role :web, %w{apps@myapp.com}
role :db,  %w{apps@myapp.com}

set :stage, :production

set :deploy_to, "/home/apps/myapp_staging"

server "myapp.com", user: "apps", roles: %w{web app db}
server "myapp.com", user: "apps", roles: %w{web app}

set :branch, ENV["REVISION"] || ENV["BRANCH_NAME"] || "master"
```