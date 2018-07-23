## Prepare MySQL test database

```sh
$ mysql -u root <<EOF
  CREATE USER IF NOT EXISTS 'crmint'@'localhost' IDENTIFIED BY 'crmint';
  CREATE DATABASE IF NOT EXISTS crmintapp_test;
  GRANT ALL PRIVILEGES ON crmintapp_test.* TO 'crmint'@'localhost';
EOF
```

## Run Python tests

```sh
$ workon crmint
(crmint)$ cd ./backends
(crmint)$ python runtests.py $GOOGLE_CLOUD_SDK
```

## Run Javascript tests

TODO