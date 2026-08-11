# NFS


Описание домашнего задания:
настроить аутентификацию через KERBEROS с использованием NFSv4

# 1. Создать директории и файлы к ним



Для задания я создал директорию /srv/share/ и в ней поддиректорию test_nfs. И файл success_txt


<img width="541" height="125" alt="DIR" src="https://github.com/user-attachments/assets/205e98fb-2b6a-4e65-ac81-3050f2eab8cf" />

       mkdir /srv/share/
______________________________________________________________

       mkdir /srv/share/test_nfs/
______________________________________________________________

       touch /srv/share/test_nfs/success_txt


# Настройка NFS-сервера

1. Установите необходимые пакеты:

       sudo apt install nfs-kernel-server krb5-user. 

# 2. Настройте Kerberos на сервере:

2.1 Cоздайте принципал для сервера NFS (нужно будет придумать пароль): 


<img width="1550" height="227" alt="KERB2" src="https://github.com/user-attachments/assets/96225f22-5e9f-403f-a038-43fbe2b32fca" />


       sudo kadmin.local -q "addprinc nfs/server.srv.com"

2.2 Добавьте принципал для клиента (нужно будет придумать пароль): 

<img width="1383" height="218" alt="KERB2 1" src="https://github.com/user-attachments/assets/aa9a512a-6708-4484-be4c-c773c3f3b597" />

    sudo kadmin.local -q "addprinc nfs/client.example.com

2.3. Сгенерируйте keytab-файлы: 

<img width="1898" height="211" alt="KERB23" src="https://github.com/user-attachments/assets/8311139b-5377-45d7-8214-da800825239d" />

    sudo kadmin.local -q "ktadd -k /etc/krb5.keytab nfs/server.srv.com"

2.4. Проверьте добавление записей: 

<img width="816" height="186" alt="лун" src="https://github.com/user-attachments/assets/bc68817e-6fee-45ae-86ce-6d4b4ff656eb" />

       sudo klist -e -k /etc/krb5.keytab

# 3 Настройте экспорт в /etc/exports. 


3.1. Добавьте строку с опцией sec=krb5pi:


<img width="1039" height="325" alt="учзще" src="https://github.com/user-attachments/assets/53f86fce-b9a6-408e-9971-bad9b271be34" />


    /srv/share/test_nfs *(rw,sync,no_subtree_check,sec=krb5pi)

3.2.Примените изменения: 

    sudo exportfs -ra

# 4. Включите поддержку Kerberos на стороне сервера:


<img width="1329" height="793" alt="KERB4 1" src="https://github.com/user-attachments/assets/8450f901-4f6f-4732-8bce-dbb5518e2c57" />

4.1. В файле /etc/default/nfs-kernel-server установите NEED_GSSD=yes.


<img width="1077" height="206" alt="KERB4" src="https://github.com/user-attachments/assets/2566c13e-7731-4ee7-a386-bfbf633176aa" />


4.2. В файле /etc/idmapd.conf укажите домен: 


<img width="952" height="303" alt="швьф" src="https://github.com/user-attachments/assets/3e24f75d-a48a-4e35-94b4-b3a482d3c91c" />

       Domain = example.com.


# 5. Запустите и включите необходимые службы:

5.1. Добавьте в файл prc-gssd-.service.d строку:


<img width="1571" height="910" alt="KERB51" src="https://github.com/user-attachments/assets/26afc9ad-c14e-455f-ac5f-9cd783aa9c86" />

    [Install]
    WantedBy=multi-user.target

5.2. Сделайте daemon-reload :

    sudo systemctl daemon-reload

5.3. Запустите rpc-gssd:

<img width="906" height="43" alt="KERB521" src="https://github.com/user-attachments/assets/a54b1b93-8dce-4b89-ab5d-099bd1f1b5e6" />


<img width="1845" height="79" alt="KERB52" src="https://github.com/user-attachments/assets/8fb9218b-3496-464e-b6c1-88d7b966c9cc" />

    sudo systemctl start rpc-gssd.service   
   _____________________________________________________________________________________________________________

    sudo systemctl enable rpc-gssd.service

# Настройка клиента

# 1 Установите пакеты на клиенте:

       sudo apt install nfs-common krb5-user

# 2. Скопируйте keytab-файл и /etc/exports с сервера:


<img width="1487" height="72" alt="KERB8" src="https://github.com/user-attachments/assets/b1b9d8a6-bc31-4cf8-883a-2dbd851ac2f0" />


       scp -r  server2@192.168.0.110:/etc/krb.keytab /etc/

# 3 Получите билет Kerberos (TGT) для текущего пользователя:

       kinit -k -t /etc/krb5.keytab nfs/ubuntu.client.com@SERVER2.SRV.COM


# 6. Смонтируйте файлы и проверьте монтирование:

<img width="1285" height="184" alt="KERB!!!!!!!!!!!!!!!!!!!!!!!!!!!!" src="https://github.com/user-attachments/assets/e5238c0a-59c8-401b-847a-d93da5da1779" />


       mount -t nfs4 -o sec=krb5i,vers=4.2 192.168.0.110:/srv/share/test_nfs/




















