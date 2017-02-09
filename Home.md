
#### 1. install/upgrade nvm:  
```bash 
   curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.0/install.sh | bash   
   export NVM_DIR="$HOME/.nvm"  
   [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
```   
   4. check installation:  
```bash 
       command -v nvm    # nvm
       nvm --version     # 0.33.0
```  

#### 2. install/upgrade Node.js:
```bash
   nvm ls            # lists installed versions
   nvm install 7     # install latest v7.x.x
   nvm use 7         # use latest v7.x.x
```
  1. check Node.js installation
```bash
   node -v           # 7.5.0 or later
   npm -v            # 4.1.2 or later
```
#### 3. install Apache 2.4.x, PHP 5.6.x, MySQL database 5.5.x

4. clone starlink.ua project ( eg. in site-joomla/ directory )

  4.1. cd projects && git clone https://github.com/maoizm/site-joomla.git && cd site-joomla
  4.2. git checkout develop
  4.3. git config --local --add core.autocrlf input
  4.4. git config --local --add push.default matching
  4.5. git status 
       # On branch develop
       # Your branch is up-to-date with 'origin/develop'.
       # nothing to commit, working tree clean

5. unpack Joomla CMS 3.6.5 to site-joomla directory
  5.1. cd site-joomla
  5.2. curl -L https://downloads.joomla.org/cms/joomla3/3-6-5/joomla_3-6-5-stable-full_package-zip -o joomla_3-6-5-stable-full_package.zip
  5.3. unzip -n joomla_3-6-5-stable-full_package.zip -d .

6. create Database
  6.1. create database, users in phpmyadmin or whatever
  6.2. cp .src/0_database/file2db.sh .
  6.3. add host, port, user name and password (optionally) to file2db.sh
  6.4. ./file2db.sh .20170126_1417.sql.gz   # файл с последним бекапом базы данных  https://www.dropbox.com/s/lvsarnfsez6vl49/.20170126_1417.sql.gz?dl=0
  6.5. create/copy Joomla configuration.php in site-joomla/ directory  

7. Finish Joomla installation
  7.1. chrome http://your.site/url         # url should point to site-joomla/ directory
   
8. install build tools
  8.1. npm i -g gulp-cli
  8.2. npm install
  8.3. gulp -v
       # [........] CLI version 1.2.2
       # [........] Local version 4.0.0-alpha.2
  8.4. gulp --tasks  # prints list of tasks
  
9. build
  9.1. gulp compile
  9.2. gulp zip  
