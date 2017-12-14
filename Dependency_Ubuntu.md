## Dependency Ubuntu

Dependency libraries for Ubuntu

### Ubuntu 13.x, Ubuntu 14.x, Ubuntu 15.x, Ubuntu 16.x & Ubuntu 17.x
```
sudo apt-get -y update
sudo apt-get -y install \
                  git-core \
                  curl \
                  zlib1g-dev \
                  build-essential \
                  libssl-dev \
                  libreadline-dev \
                  libyaml-dev \
                  libsqlite3-dev \
                  sqlite3 \
                  libxml2-dev \
                  libxslt1-dev \
                  libcurl4-openssl-dev \
                  python-software-properties \
                  libffi-dev \
                  nodejs \ 
                  npm \
                  bash-completion \
                  nano \ 
                  vim \
                  curl \
                  build-essential \
                  openssl \
                  coffeescript \
                  imagemagick \
                  libmagickwand-dev \
                  nginx

### Install NodeJS ###
curl -sL https://raw.githubusercontent.com/creationix/nvm/v0.31.0/install.sh -o install_nvm.sh
bash install_nvm.sh
source ~/.profile

nvm ls-remote
nvm install [version]
nvm install 7.10.1
node -v

### Multi NodeJS ###
## nvm ls
## nvm alias default 6.0.0
```