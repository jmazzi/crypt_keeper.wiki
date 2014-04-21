There are some breaking changes in the new versions of the encryptors. As a result data must be migrated to the new encryptors. CryptKeeper now includes a utility to migrate this data. Please **backup all data** before using this tool.

```shell
crypt_keeper --old-key 'old key' --new-key 'hey there' --salt 'delicious' --table-name 'secrets' --columns 'password,location' --old-encryptor mysql_aes
```

After you migrate your data, add the new `crypt_keeper` line model using the new encryptors:

```ruby
class MyModel < ActiveRecord::Base
  crypt_keeper :password, :location, encryptor: :mysql_aes_new, key: 'hey there', salt: 'delicious'
end
```