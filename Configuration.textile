mac下安装与运行
virtualenv env #使用virtualenv建立虚拟环境
source env/bin/activate
pip install pyspider
brew install phantomjs #运行js的环境（ajax）
pyspider phantomjs #开启服务在25555端口
pyspider
使用docker安装
docker pull binux/pyspider:master
sudo docker run -d -p 5000:5000 -v /opt/pyspider:/opt/pyspider binux/pyspider:master
之后在5000端口上就可以写爬虫逻辑啦，web本身作为控制面板