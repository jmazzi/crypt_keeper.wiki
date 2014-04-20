```ruby
class Secret < ActiveRecord::Base
  # crypt_keeper :storage, encryptor: :aes_new, key: 'sup', salt: 'stuffs'

  # Fields that are currently encrypted
  def self.encrypted_fields
    [:storage]
  end

  # The old encryptor which the records are currently encrypted with
  def self.old_encryptor
    @old_encryptor ||= CryptKeeper::Provider::Aes.new(key: 'sup')
  end

  # The new encryptor you would like to re-encrypt data with
  def self.new_encryptor
    @new_encryptor ||= CryptKeeper::Provider::AesNew.new(key: 'sup', salt: 'stuffs')
  end

  # Re-encrypt all records with the new_encryptor
  def self.rencrypt_all
    transaction do
      all.each do |record|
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