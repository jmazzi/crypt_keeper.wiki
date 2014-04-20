* Remove the `crypt_keeper` line from your model. 
* Add the methods below to your model
* Define `self.encrypted_fields`. It should be an array of attributes you're currently encrypting.
* Set your `key` for the `old_encryptor`. This should be your current encryption passphrase
* Set your `key` and `salt` for the `new_encryptor`
* Run `Model.rencrypt_all`
* Add a `crypt_keeper :field, encryptor: :mysql_aes_new, key: 'sup', salt: 'salt'` to use the new encryptor on the fields you encrypt
* Ensure you can access records and decrypt them as expected
* Remove the methods you added to your model

```ruby
class Secret < ActiveRecord::Base
  # crypt_keeper :storage, encryptor: :aes, key: 'sup'

  # Fields that are currently encrypted
  def self.old_encryptor
    @old_encryptor ||= CryptKeeper::Provider::MysqlAes.new(key: 'sup')
  end

  # The new encryptor you would like to re-encrypt data with
  def self.new_encryptor
    @new_encryptor ||= CryptKeeper::Provider::MysqlAesNew.new(key: 'sup')
  end

  # The new encryptor you would like to re-encrypt data with
  def self.new_encryptor
    @new_encryptor ||= CryptKeeper::Provider::AesNew.new(key: 'sup', salt: 'salt')
  end

  # Re-encrypt all records with the new_encryptor
  def self.rencrypt_all
    transaction do
      find_each do |record|
        encrypted_fields.each do |f|
          plaintext  = old_encryptor.decrypt(record[f])
          ciphertext = new_encryptor.encrypt(plaintext)

          record.update_attributes! f => ciphertext
        end
      end
    end
  end
end
```