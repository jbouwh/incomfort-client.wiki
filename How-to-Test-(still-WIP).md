### How to test this library

1. Download/Install the latest version
```bash
  mkdir -p ~/intouch-test
  cd ~/intouch-test

  python3 -m venv venv
  source venv/bin/activate

  git clone https://github.com/zxdavb/intouch-client.git
```

2. Run the CLI
```bash
  HOSTNAME=192.168.0.200
  python intouchclient/__init__.py ${HOSTNAME}
```

If you want to add the latest version of the library:
```bash
  pip install git+https://github.com/zxdavb/intouch-client.git
```
