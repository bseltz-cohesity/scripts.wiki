# Requirements for Running Python Scripts

You can run my python scripts using any version of Python that is new enough to support TLSv1.2 encryption (roughly 2.7 or later). The only additional requirement that is used widely throughput my scripts is the requests module.

The requests module is not a built-in module (it does not come with the default python installation). If you try to run one of my scripts and you see the below error, then the requests module is not installed and you need to install it:

```text
No module named 'requests'
```

## Installing the Requests Module

### Linux and MacOS

If you have pip installed (pip is the package installer for python and should come by default with your python installation):

```bash
sudo pip install requests
# or
sudo pip3 install requests
# or
python -m pip install requests
# or
python3 -m pip install requests
```

Alternatively if you have the `easy_install` utility installed:

```bash
sudo easy_install -U requests
```

### Linux

Alternatively you can use your linux package manager:

Using yum:

```bash
sudo yum install python-requests
# or
sudo yum install python3-requests
```

Using dnf:

```bash
sudo dnf install python-requests
# or
sudo yum install python3-requests
```

Using apt-get (Ubuntu, Debian):

```bash
sudo apt-get install python-requests
# or
sudo apt-get install python3-requests
```

### Windows

```bash
pip install requests
# or
pip3 install requests
# or
python -m pip install requests
# or
python3 -m pip install requests
```
