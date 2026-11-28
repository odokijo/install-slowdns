
----------------------------------------------------
Error UDP :53 is already in use by another process terjadi karena port 53 (port standar DNS) sudah dipakai oleh aplikasi atau layanan lain di sistem Anda. [1, 2, 3]
----------------------------------------------------
1. Cari Proses yang Memakai Port 53

Linux: Jalankan `sudo ss -ulnp 'sport = :53' `
atau `sudo lsof -i UDP:53.`

Windows (PowerShell as Admin): Jalankan Get-NetUDPEndpoint -LocalPort 53 lalu cek PID-nya dengan Get-Process -Id <PID>.

macOS: Jalankan sudo lsof -i UDP:53. [1, 2, 3, 4]
----------------------------------------------------
jika muncul pid ini dan pid itu, berupa angka,
cari tahu di google, cara mematksn pid itu

----------------------------------------------------
2. Bebaskan Port 53

>Di Linux (systemd-resolved): 
>Sering kali systemd-resolved pemakai port ini. 
>Edit `/etc/systemd/resolved.conf`, ubah
> #DNSStubListener=yes menjadi
> DNSStubListener=no, lalu jalankan
``` bash
sudo systemctl restart systemd-resolved```

----------------------------------------------------
Tahap Install SlowDns / dnstt
----------------------------------------------------
```mkdir -p /root/slowdns && cd slowdns```

```wget https://raw.githubusercontent.com/odokijo/dnstt/refs/heads/main/slowdns-linux-amd64.tar.gz```

```tar -xzvf slowdns-linux-amd64.tar.gz```

```bash /root/slowdns/install.sh```

akan muncul opsi pilihan:
>1. install
>2. uninstall

pilih 
>1
>auto
>53
>NS-domain-milikmu
>127.0.0.1:22

ambil public key dengan code ini:

```cat /root/slowdns/server.pub```

>copy public key, beralih masuk ke http custom apk,/ xveon apk / 1FTunnel-apk 
>paste di httpCustom, SSH, slowdns , bagian pubkey
>kemudian, isi domainSSH:22
>isi domain NameServer milikmu
>isi dns: 1.1.1.1
> jalan ssh di httpCustom
> Done, slowdns connected
> silahkan berselancar di website manapun.

tambahan: 
untuk edit nameserver port dll, gunakan code ini.

bash
```sudo nano /root/slowdns/slowdns.env```

edit file, .... keluar
Ctrl + x , y, dan enter.



==================================
