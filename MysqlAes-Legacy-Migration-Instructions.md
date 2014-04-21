CryptKeeper now includes a utility to migrate data. Please **backup all data** before using this tool.

```shell
crypt_keeper --old-key 'old key' --new-key 'hey there' --salt 'delicious' --table-name 'secrets' --columns 'password,location' --old-encryptor mysql_aes
```