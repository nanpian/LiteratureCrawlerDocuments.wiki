WebSite 
https://pypi.python.org/pypi/setuptools
> curl https://bootstrap.pypa.io/ez_setup.py -o - | python

安装easy_install

wget -q http://peak.telecommunity.com/dist/ez_setup.py
sudo python ez_setup.py
easy_install 脚本安装之后，最好打开看一下 python解释器的定义，默认写的是 /usr/local/bin/python, 这有可能是执行系统安装的python2.4
安装pip

pip比easy_install要好用很多，最大优点是支持卸载。它的安装依赖于setuptools,必须先装easy_install

curl -O https://raw.github.com/pypa/pip/master/contrib/get-pip.py
Notice that you need to run Sudo su to enter sh mode!!!!!!
sudo chmod -R 777 /System/Library/Frameworks/Python.framework/Versions/3.3/lib/python3.3/site-packages/
[sudo] python get-pip.py


$ python --version
Python 3.4.4

python for mac website.
https://www.python.org/downloads/mac-osx/

sudo chmod 777 /System/Library/Frameworks/Python.framework/Versions/3.3/bin

用cd命令进到setup.py所在的目录执行python setup.py install