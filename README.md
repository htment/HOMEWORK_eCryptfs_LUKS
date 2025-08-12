# Задание 1: Шифрование домашнего каталога пользователя с помощью eCryptfs

```
sudo apt update
sudo apt install ecryptfs-utils -y
```
![alt text](image.png)

##  Создание тестовой директории
```
mkdir -p ~/secret_data
echo "Это секретный текст!" > ~/secret_data/my_secret.txt
```


```
mkdir -p ~/encrypted_secret
```
```
sudo mount -t ecryptfs ~/encrypted_secret/ ~/encrypted_secret
```
И при настройке:

Выберите passphrase (1)

Введите пароль

Выберите cipher (aes, 1)

Выберите key bytes (16, 1)

На вопрос ``Enable plaintext passthrough`` ответьте n

На вопрос ``Enable filename encryption можете `` выбрать y или n (по желанию)
![alt text](image-1.png)

```
echo "HELLO ALL!!" >> ~/encrypted_secret/2323.txt
```
![alt text](image-2.png)
```
 sudo umount ~/encrypted_secret
```
![alt text](image-3.png)

![alt text](image-4.png)


## Войдите под новым пользователем и запустите шифрование:

```
sudo -i
```
```
 ecryptfs-migrate-home -u cryptouser
```
![alt text](image-6.png)
![alt text](image-7.png)
```
ecryptfs-mount-private
```
![alt text](image-8.png)

# Задание 2: Шифрование раздела с помощью LUKS

```
sudo apt update
sudo apt install cryptsetup -y
```
Найдем свободный диск или раздел:
```
lsblk
```
![alt text](image-9.png)
## Создадим файл-образ (если нет свободного раздела):
```
sudo apt update
sudo apt install cryptsetup util-linux -y
```
 Создание файла-образа (100 МБ)
 ```
 sudo fallocate -l 100M /luks-test.img
 ```

Подключение файла как loop-устройства
```
sudo losetup -f /luks-test.img
```
Проверка имени loop-устройства
```
 sudo losetup -a
```
![alt text](image-10.png)

## Шифрование раздела с LUKS
```
sudo cryptsetup luksFormat /dev/loop0
```
![alt text](image-11.png)
![alt text](image-12.png)


### Открытие зашифрованного контейнера

```
sudo cryptsetup open /dev/loop0 encrypted_volume
```
### Создание файловой системы и монтирование
```
sudo mkfs.ext4 /dev/mapper/encrypted_volume
sudo mkdir /mnt/encrypted
sudo mount /dev/mapper/encrypted_volume /mnt/encrypted
```
Проверка работы
```
echo "LUKS test" | sudo tee /mnt/encrypted/test.txt
sudo ls -la /mnt/encrypted
```
Размонтирование и закрытие контейнера
```       
sudo umount /mnt/encrypted
sudo cryptsetup close encrypted_volume
```
Попытка доступа без расшифровки ( ошибка)
![alt text](image-13.png)

еще раз 
Открытие зашифрованного контейнера
```
sudo cryptsetup open /dev/loop0 encrypted_volume
```
![alt text](image-14.png)

![alt text](image-15.png)


монтирование 
```
sudo mount /dev/loop0 /mnt/encrypted
```
```
ls /mnt/encrypted/
```

![alt text](image-16.png)