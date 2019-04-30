### How to test this library

1. Download/Install the latest version
```
  mkdir -p ~/intouch-test
  cd ~/intouch-test

  python3 -m venv venv
  source venv/bin/activate
  pip install git+https://github.com/zxdavb/intouch-client.git
```

2. Run the CLI
```
  HOSTNAME=192.168.0.200
  python intouchclient/__init__.py ${HOSTNAME}
```
