# lesson_15
ДЗ. SELinux - когда все запрещено

# Домашнее задание
Практика с SELinux

# Исполнитель
Павел Смирнов

# Цель
работать с SELinux: диагностировать проблемы и модифицировать политики SELinux для корректной работы приложений, если это требуется;


Описание/Пошаговая инструкция выполнения домашнего задания:

🎯Задание

1. Запустить nginx на нестандартном порту 3-мя разными способами:
 - переключатели setsebool;
 - добавление нестандартного порта в имеющийся тип;
 - формирование и установка модуля SELinux.

2. Обеспечить работоспособность приложения при включенном selinux.
 - развернуть приложенный стенд https://github.com/mbfx/otus-linux-adm/tree/master/selinux_dns_problems;
 - выяснить причину неработоспособности механизма обновления зоны (см. README);
 - предложить решение (или решения) для данной проблемы;
 - выбрать одно из решений для реализации, предварительно обосновав выбор;
 - реализовать выбранное решение и продемонстрировать его работоспособность.

# Среда выполнения
  VirtualBox 7.0.10, Vagrant 2.4.9, хост Windows-10,
  Часть1
  ВМ1 - selinux (almalinux 9.5)
  Часть2
  ВМ1 - client - 192.168.50.15 (almalinux 9.5), ВМ2 - ns01 - 192.168.50.10 (almalinux 9.5)

  
# Протокол выполнения

1. Запустить nginx на нестандартном порту 3-мя разными способами:
 - [переключатели setsebool](#id1);
 - [добавление нестандартного порта в имеющийся тип](#id2);
 - [формирование и установка модуля SELinux](#id3).

2. [Обеспечить работоспособность приложения при включенном selinux](#id4).
 - развернуть приложенный стенд https://github.com/mbfx/otus-linux-adm/tree/master/selinux_dns_problems;
 - выяснить причину неработоспособности механизма обновления зоны (см. README);
 - предложить решение (или решения) для данной проблемы;
 - выбрать одно из решений для реализации, предварительно обосновав выбор;
 - реализовать выбранное решение и продемонстрировать его работоспособность.

# Часть1

ВМ1 selinux

Nginx при разворачивании вм был установлен и настроен на нестандартный порт 4881, вебсервера не запускается, наблюдаем ошибку безопасности SeLinux.

```
E:\Vagrant\SeLinux>vagrant ssh
Last login: Mon Dec 28 20:44:47 2026 from 10.0.2.2
Last login: Mon Dec 28 20:44:47 2026 from 10.0.2.2
[vagrant@selinux ~]$ sudo -i
[root@selinux ~]# systemctl start nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.
[root@selinux ~]# journalctl -xeu nginx.service
~
~
~
Dec 29 07:01:28 selinux systemd[1]: Starting The nginx HTTP and reverse proxy server...
-- Subject: A start job for unit nginx.service has begun execution
-- Defined-By: systemd
-- Support: https://wiki.almalinux.org/Help-and-Support
--
-- A start job for unit nginx.service has begun execution.
--
-- The job identifier is 1135.
Dec 29 07:01:28 selinux nginx[2001]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Dec 29 07:01:28 selinux nginx[2001]: nginx: [emerg] bind() to 0.0.0.0:4881 failed (13: Permission denied)
Dec 29 07:01:28 selinux nginx[2001]: nginx: configuration file /etc/nginx/nginx.conf test failed
Dec 29 07:01:28 selinux systemd[1]: nginx.service: Control process exited, code=exited, status=1/FAILURE
-- Subject: Unit process exited
-- Defined-By: systemd
-- Support: https://wiki.almalinux.org/Help-and-Support
--
-- An ExecStartPre= process belonging to unit nginx.service has exited.
--
-- The process' exit code is 'exited' and its exit status is 1.
Dec 29 07:01:28 selinux systemd[1]: nginx.service: Failed with result 'exit-code'.
-- Subject: Unit failed
-- Defined-By: systemd
-- Support: https://wiki.almalinux.org/Help-and-Support
--
-- The unit nginx.service has entered the 'failed' state with result 'exit-code'.
Dec 29 07:01:28 selinux systemd[1]: Failed to start The nginx HTTP and reverse proxy server.
-- Subject: A start job for unit nginx.service has failed
-- Defined-By: systemd
-- Support: https://wiki.almalinux.org/Help-and-Support
--
-- A start job for unit nginx.service has finished with a failure.
--
-- The job identifier is 1135 and the job result is failed.
[root@selinux ~]#
[root@selinux ~]#
[root@selinux ~]# getenforce
Enforcing
[root@selinux ~]# grep "1798490520.843:715" /var/log/audit//audit.log
type=AVC msg=audit(1798490520.843:715): avc:  denied  { name_bind } for  pid=8737 comm="nginx" src=4881 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:unreserved_port_t:s0 tclass=tcp_socket permissive=0
type=SYSCALL msg=audit(1798490520.843:715): arch=c000003e syscall=49 success=no exit=-13 a0=6 a1=56203ee10030 a2=10 a3=7ffcb2e44fe0 items=0 ppid=1 pid=8737 auid=4294967295 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=(none) ses=4294967295 comm="nginx" exe="/usr/sbin/nginx" subj=system_u:system_r:httpd_t:s0 key=(null)ARCH=x86_64 SYSCALL=bind AUID="unset" UID="root" GID="root" EUID="root" SUID="root" FSUID="root" EGID="root" SGID="root" FSGID="root"
type=PROCTITLE msg=audit(1798490520.843:715): proctitle=2F7573722F7362696E2F6E67696E78002D74
[root@selinux ~]#
[root@selinux ~]#

```
<a id=id1></a>
 Первый вариант решения проблемы (переключатели setsebool).
 Находим в /var/log/audit//audit.log временную метку ошибки, выделяем ее и передаем на вход утилите audit2why, которая генерирует нам решения - включить параметр nis_enabled. Делаем.
 
```

[root@selinux ~]# grep "1798490520.843:715" /var/log/audit//audit.log | audit2why
type=AVC msg=audit(1798490520.843:715): avc:  denied  { name_bind } for  pid=8737 comm="nginx" src=4881 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:unreserved_port_t:s0 tclass=tcp_socket permissive=0

        Was caused by:
        The boolean nis_enabled was set incorrectly.
        Description:
        Allow nis to enabled

        Allow access by executing:
        # setsebool -P nis_enabled 1
[root@selinux ~]#
[root@selinux ~]# setsebool -P nis_enabled 1
[root@selinux ~]# systemctl restart nginx
[root@selinux ~]# systemctl status nginx
? nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)
     Active: active (running) since Tue 2026-12-29 07:26:48 UTC; 11s ago
    Process: 2123 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 2124 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 2125 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 2127 (nginx)
      Tasks: 3 (limit: 12008)
     Memory: 2.9M
        CPU: 42ms
     CGroup: /system.slice/nginx.service
             +-2127 "nginx: master process /usr/sbin/nginx"
             +-2128 "nginx: worker process"
             L-2129 "nginx: worker process"

Dec 29 07:26:48 selinux systemd[1]: Starting The nginx HTTP and reverse proxy server...
Dec 29 07:26:48 selinux nginx[2124]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Dec 29 07:26:48 selinux nginx[2124]: nginx: configuration file /etc/nginx/nginx.conf test is successful
Dec 29 07:26:48 selinux systemd[1]: Started The nginx HTTP and reverse proxy server.
```
Теперь служба стартует, сайт открывается localhost:4881 открывается

<img width="1006" height="656" alt="image" src="https://github.com/user-attachments/assets/cd781c2b-e9b6-40f1-9da3-a39d26c6a8cf" />
<a id=id2></a>
Возвращаем переключатель назад и рассмотрим второй вариант решения проблемы - добавление нестандартного порта в имеющийся тип.
Найдем все типы портов содержащие http, выберем нужный и добавим порт 4881 к этому типу. Перезапустим службу и проверим сайт - работают.

```
[root@selinux ~]# getsebool -a | grep nis_enabled
nis_enabled --> on
[root@selinux ~]# setsebool -P nis_enabled off
[root@selinux ~]# getsebool -a | grep nis_enabled
nis_enabled --> off
[root@selinux ~]# systemctl restart nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.
[root@selinux ~]#
[root@selinux ~]#
[root@selinux ~]# semanage port -l | grep http
http_cache_port_t              tcp      8080, 8118, 8123, 10001-10010
http_cache_port_t              udp      3130
http_port_t                    tcp      80, 81, 443, 488, 8008, 8009, 8443, 9000
pegasus_http_port_t            tcp      5988
pegasus_https_port_t           tcp      5989
[root@selinux ~]# semanage port -a -t http_port_t -p tcp 4881
[root@selinux ~]# semanage port -l | grep  http_port_t
http_port_t                    tcp      4881, 80, 81, 443, 488, 8008, 8009, 8443, 9000
pegasus_http_port_t            tcp      5988
[root@selinux ~]# systemctl restart nginx
[root@selinux ~]#
[root@selinux ~]#
[root@selinux ~]# systemctl status nginx
? nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)
     Active: active (running) since Tue 2026-12-29 07:36:30 UTC; 50s ago
    Process: 2182 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 2183 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 2184 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 2185 (nginx)
      Tasks: 3 (limit: 12008)
     Memory: 2.9M
        CPU: 42ms
     CGroup: /system.slice/nginx.service
             +-2185 "nginx: master process /usr/sbin/nginx"
             +-2186 "nginx: worker process"
             L-2187 "nginx: worker process"

Dec 29 07:36:30 selinux systemd[1]: Starting The nginx HTTP and reverse proxy server...
Dec 29 07:36:30 selinux nginx[2183]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Dec 29 07:36:30 selinux nginx[2183]: nginx: configuration file /etc/nginx/nginx.conf test is successful
Dec 29 07:36:30 selinux systemd[1]: Started The nginx HTTP and reverse proxy server.
[root@selinux ~]#
[root@selinux ~]#
[root@selinux ~]# semanage port -d -t http_port_t -p tcp 4881
[root@selinux ~]# semanage port -l | grep  http_port_t
http_port_t                    tcp      80, 81, 443, 488, 8008, 8009, 8443, 9000
pegasus_http_port_t            tcp      5988
[root@selinux ~]# systemctl restart nginx
Job for nginx.service failed because the control process exited with error code.
See "systemctl status nginx.service" and "journalctl -xeu nginx.service" for details.
[root@selinux ~]#
```
<a id=id3></a>
Откатим изменения. Третий вариант решения - формирование и установка модуля SELinux.
Для выделим из /var/log/audit/audit.log все ошибки связанные с nginx и перенаправим их в утилиту audit2allow. Получим рекомендацию и готовый к запуску модуль nginx.pp - запускаем.
В итоге веб сервер запустился, сайт открылся.

```
[root@selinux ~]#
[root@selinux ~]#
[root@selinux ~]# grep nginx /var/log/audit/audit.log
type=ADD_GROUP msg=audit(1798490454.384:604): pid=3207 uid=0 auid=1000 ses=3 subj=unconfined_u:unconfined_r:groupadd_t:s0-s0:c0.c1023 msg='op=add-group id=989 exe="/usr/sbin/groupadd" hostname=? addr=? terminal=? res=success'UID="root" AUID="vagrant" ID="nginx"
type=GRP_MGMT msg=audit(1798490454.389:605): pid=3207 uid=0 auid=1000 ses=3 subj=unconfined_u:unconfined_r:groupadd_t:s0-s0:c0.c1023 msg='op=add-shadow-group id=989 exe="/usr/sbin/groupadd" hostname=? addr=? terminal=? res=success'UID="root" AUID="vagrant" ID="nginx"
type=ADD_USER msg=audit(1798490454.717:606): pid=3215 uid=0 auid=1000 ses=3 subj=unconfined_u:unconfined_r:useradd_t:s0-s0:c0.c1023 msg='op=add-user acct="nginx" exe="/usr/sbin/useradd" hostname=? addr=? terminal=? res=success'UID="root" AUID="vagrant"
type=SOFTWARE_UPDATE msg=audit(1798490455.952:632): pid=3184 uid=0 auid=1000 ses=3 subj=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023 msg='op=install sw="nginx-filesystem-2:1.20.1-32.el9_9.2.alma.2.noarch" sw_type=rpm key_enforce=0 gpg_res=1 root_dir="/" comm="yum" exe="/usr/bin/python3.9" hostname=? addr=? terminal=? res=success'UID="root" AUID="vagrant"
type=SOFTWARE_UPDATE msg=audit(1798490455.952:633): pid=3184 uid=0 auid=1000 ses=3 subj=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023 msg='op=install sw="nginx-core-2:1.20.1-32.el9_9.2.alma.2.x86_64" sw_type=rpm key_enforce=0 gpg_res=1 root_dir="/" comm="yum" exe="/usr/bin/python3.9" hostname=? addr=? terminal=? res=success'UID="root" AUID="vagrant"
type=SOFTWARE_UPDATE msg=audit(1798490455.952:635): pid=3184 uid=0 auid=1000 ses=3 subj=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023 msg='op=install sw="nginx-2:1.20.1-32.el9_9.2.alma.2.x86_64" sw_type=rpm key_enforce=0 gpg_res=1 root_dir="/" comm="yum" exe="/usr/bin/python3.9" hostname=? addr=? terminal=? res=success'UID="root" AUID="vagrant"
type=AVC msg=audit(1798490520.843:715): avc:  denied  { name_bind } for  pid=8737 comm="nginx" src=4881 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:unreserved_port_t:s0 tclass=tcp_socket permissive=0
type=SYSCALL msg=audit(1798490520.843:715): arch=c000003e syscall=49 success=no exit=-13 a0=6 a1=56203ee10030 a2=10 a3=7ffcb2e44fe0 items=0 ppid=1 pid=8737 auid=4294967295 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=(none) ses=4294967295 comm="nginx" exe="/usr/sbin/nginx" subj=system_u:system_r:httpd_t:s0 key=(null)ARCH=x86_64 SYSCALL=bind AUID="unset" UID="root" GID="root" EUID="root" SUID="root" FSUID="root" EGID="root" SGID="root" FSGID="root"
type=SERVICE_START msg=audit(1798490520.850:716): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=nginx comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=failed'UID="root" AUID="unset"
type=AVC msg=audit(1798527688.203:315): avc:  denied  { name_bind } for  pid=2001 comm="nginx" src=4881 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:unreserved_port_t:s0 tclass=tcp_socket permissive=0
type=SYSCALL msg=audit(1798527688.203:315): arch=c000003e syscall=49 success=no exit=-13 a0=6 a1=55ec5bb9f030 a2=10 a3=7ffccd61b8a0 items=0 ppid=1 pid=2001 auid=4294967295 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=(none) ses=4294967295 comm="nginx" exe="/usr/sbin/nginx" subj=system_u:system_r:httpd_t:s0 key=(null)ARCH=x86_64 SYSCALL=bind AUID="unset" UID="root" GID="root" EUID="root" SUID="root" FSUID="root" EGID="root" SGID="root" FSGID="root"
type=SERVICE_START msg=audit(1798527688.217:316): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=nginx comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=failed'UID="root" AUID="unset"
type=SERVICE_START msg=audit(1798529208.828:340): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=nginx comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'UID="root" AUID="unset"
type=SERVICE_STOP msg=audit(1798529687.355:343): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=nginx comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'UID="root" AUID="unset"
type=AVC msg=audit(1798529687.395:344): avc:  denied  { name_bind } for  pid=2153 comm="nginx" src=4881 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:unreserved_port_t:s0 tclass=tcp_socket permissive=0
type=SYSCALL msg=audit(1798529687.395:344): arch=c000003e syscall=49 success=no exit=-13 a0=6 a1=561e8efaf030 a2=10 a3=7ffd7be9dcb0 items=0 ppid=1 pid=2153 auid=4294967295 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=(none) ses=4294967295 comm="nginx" exe="/usr/sbin/nginx" subj=system_u:system_r:httpd_t:s0 key=(null)ARCH=x86_64 SYSCALL=bind AUID="unset" UID="root" GID="root" EUID="root" SUID="root" FSUID="root" EGID="root" SGID="root" FSGID="root"
type=SERVICE_START msg=audit(1798529687.396:345): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=nginx comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=failed'UID="root" AUID="unset"
type=SERVICE_START msg=audit(1798529790.312:352): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=nginx comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'UID="root" AUID="unset"
type=SERVICE_STOP msg=audit(1798529890.483:355): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=nginx comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'UID="root" AUID="unset"
type=AVC msg=audit(1798529890.519:356): avc:  denied  { name_bind } for  pid=2202 comm="nginx" src=4881 scontext=system_u:system_r:httpd_t:s0 tcontext=system_u:object_r:unreserved_port_t:s0 tclass=tcp_socket permissive=0
type=SYSCALL msg=audit(1798529890.519:356): arch=c000003e syscall=49 success=no exit=-13 a0=6 a1=5633ec84c030 a2=10 a3=7ffe598ff6f0 items=0 ppid=1 pid=2202 auid=4294967295 uid=0 gid=0 euid=0 suid=0 fsuid=0 egid=0 sgid=0 fsgid=0 tty=(none) ses=4294967295 comm="nginx" exe="/usr/sbin/nginx" subj=system_u:system_r:httpd_t:s0 key=(null)ARCH=x86_64 SYSCALL=bind AUID="unset" UID="root" GID="root" EUID="root" SUID="root" FSUID="root" EGID="root" SGID="root" FSGID="root"
type=SERVICE_START msg=audit(1798529890.521:357): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=nginx comm="systemd" exe="/usr/lib/systemd/systemd" hostname=? addr=? terminal=? res=failed'UID="root" AUID="unset"
[root@selinux ~]#
[root@selinux ~]#
[root@selinux ~]# grep nginx /var/log/audit/audit.log | audit2allow -M nginx
******************** IMPORTANT ***********************
To make this policy package active, execute:

semodule -i nginx.pp

[root@selinux ~]#
[root@selinux ~]# ls
nginx.pp  nginx.te
[root@selinux ~]# pwd
/root
[root@selinux ~]# cat nginx.te

module nginx 1.0;

require {
        type unreserved_port_t;
        type httpd_t;
        class tcp_socket name_bind;
}

#============= httpd_t ==============

#!!!! This avc can be allowed using the boolean 'nis_enabled'
allow httpd_t unreserved_port_t:tcp_socket name_bind;
[root@selinux ~]#
[root@selinux ~]# semodule -i nginx.pp
[root@selinux ~]# systemctl restart nginx
[root@selinux ~]# systemctl status nginx
? nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; disabled; preset: disabled)
     Active: active (running) since Tue 2026-12-29 07:42:46 UTC; 10s ago
    Process: 2240 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 2241 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 2242 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 2243 (nginx)
      Tasks: 3 (limit: 12008)
     Memory: 2.9M
        CPU: 42ms
     CGroup: /system.slice/nginx.service
             +-2243 "nginx: master process /usr/sbin/nginx"
             +-2244 "nginx: worker process"
             L-2245 "nginx: worker process"

Dec 29 07:42:46 selinux systemd[1]: Starting The nginx HTTP and reverse proxy server...
Dec 29 07:42:46 selinux nginx[2241]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Dec 29 07:42:46 selinux nginx[2241]: nginx: configuration file /etc/nginx/nginx.conf test is successful
Dec 29 07:42:46 selinux systemd[1]: Started The nginx HTTP and reverse proxy server.
[root@selinux ~]#
```

# Часть2

ВМ client

<a id=id4></a>

После раскатки плейбука имеем dns сервер ns01 и client с набором ключей и утилит для изменения dns и диагностики.
Попробуем добавить запись типа A на сервер, получаем ошибку. На client ошибок связанных с dns нет, идем на ns01, где видим запись ссылающуюся на контекст безапасности named_conf_t.
Судя по /etc/named.conf для настроек используется не стандартный каталог вместо /var/named.
Для сравнения посмотрим контекст на стандартном файле /var/named/named.localhos и пользовательские настройки /etc/named. Видим что должен быть контекст named_zone_t, 
устанавливаем его на всю папку /etc/named и пробуем добавить dns запись - работает! Не забываем что в сохраненных контекстах для /etc/named сохранены старые значения.
Алтернативные варианты решения: 
- использовать стандартную папку
- на время изменения зоны на сервере ns01 переключать selinux в режим Permissive

<img width="891" height="839" alt="image" src="https://github.com/user-attachments/assets/89197f81-f4ee-4bc0-a944-5bf94268e8ef" />

 ```
 [vagrant@client .ssh]$ nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> zone ddns.lab
> update add www.ddns.lab. 60 A 192.168.50.15
> send
incorrect section name: ûósend
> send
update failed: SERVFAIL
> quit
[vagrant@client .ssh]$ sudo -i
[root@client ~]# cat /var/log/audit/audit.log | audit2why
type=AVC msg=audit(1798535771.505:659): avc:  denied  { open } for  pid=3549 comm="20-chrony-dhcp" path="/etc/sysconfig/network-scripts/ifcfg-eth1" dev="sda4" ino=17015106 scontext=system_u:system_r:NetworkManager_dispatcher_chronyc_t:s0 tcontext=unconfined_u:object_r:user_tmp_t:s0 tclass=file permissive=0

        Was caused by:
                Missing type enforcement (TE) allow rule.

                You can use audit2allow to generate a loadable module to allow this access.

[root@client ~]#
[root@client ~]#
[root@client ~]# chcon -R -t named_zone_t /etc/named
[root@client ~]# ls /etc/named
[root@client ~]# ls
[root@client ~]# ls
[root@client ~]# cd
[root@client ~]#
[root@client ~]#
[root@client ~]#
[root@client ~]#
[root@client ~]#
[root@client ~]#
[root@client ~]# nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> update add www.ddns.lab. 60 A 192.168.50.15
> send
> quit
[root@client ~]# dig www.ddns.lab

; <<>> DiG 9.16.50-RH <<>> www.ddns.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 37047
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 7f39fa4cd0d56245010000006b3383afe2637f3d2ff222d5 (good)
;; QUESTION SECTION:
;www.ddns.lab.                  IN      A

;; ANSWER SECTION:
www.ddns.lab.           60      IN      A       192.168.50.15

;; Query time: 0 msec
;; SERVER: 192.168.50.10#53(192.168.50.10)
;; WHEN: Tue Dec 29 09:55:59 UTC 2026
;; MSG SIZE  rcvd: 85

[root@client ~]# exit
logout
[vagrant@client .ssh]$
[vagrant@client .ssh]$
[vagrant@client .ssh]$
[vagrant@client .ssh]$ nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> update add www.ddns.lab. 60 A 192.168.50.15
> send
> quit
[vagrant@client .ssh]$
[vagrant@client .ssh]$
[vagrant@client .ssh]$
[vagrant@client .ssh]$ dig www.ddns.lab

; <<>> DiG 9.16.50-RH <<>> www.ddns.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 21389
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 7bda3b78f193ad29010000006b3383fed82eba703d11bc7c (good)
;; QUESTION SECTION:
;www.ddns.lab.                  IN      A

;; ANSWER SECTION:
www.ddns.lab.           60      IN      A       192.168.50.15

;; Query time: 0 msec
;; SERVER: 192.168.50.10#53(192.168.50.10)
;; WHEN: Tue Dec 29 09:57:18 UTC 2026
;; MSG SIZE  rcvd: 85

[vagrant@client .ssh]$ reboot
Call to Reboot failed: Interactive authentication required.
[vagrant@client .ssh]$ sudo reboot
Connection to 127.0.0.1 closed by remote host.

Connection to 127.0.0.1 closed by remote host.

E:\Vagrant\SeLinuxExt>vagrant ssh client
###############################
### Welcome to the DNS lab! ###
###############################

- Use this client to test the enviroment
- with dig or nslookup. Ex:
    dig @192.168.50.10 ns01.dns.lab

- nsupdate is available in the ddns.lab zone. Ex:
    nsupdate -k /etc/named.zonetransfer.key
    server 192.168.50.10
    zone ddns.lab
    update add www.ddns.lab. 60 A 192.168.50.15
    send

- rndc is also available to manage the servers
    rndc -c ~/rndc.conf reload

###############################
### Enjoy! ####################
###############################
Last login: Tue Dec 29 10:03:42 2026 from 10.0.2.2
###############################
### Welcome to the DNS lab! ###
###############################

- Use this client to test the enviroment
- with dig or nslookup. Ex:
    dig @192.168.50.10 ns01.dns.lab

- nsupdate is available in the ddns.lab zone. Ex:
    nsupdate -k /etc/named.zonetransfer.key
    server 192.168.50.10
    zone ddns.lab
    update add www.ddns.lab. 60 A 192.168.50.15
    send

- rndc is also available to manage the servers
    rndc -c ~/rndc.conf reload

###############################
### Enjoy! ####################
###############################
Last login: Tue Dec 29 10:03:42 2026 from 10.0.2.2
[vagrant@client ~]$
[vagrant@client ~]$
[vagrant@client ~]$
[vagrant@client ~]$ dig @192.168.50.10 ns01.dns.lab

; <<>> DiG 9.16.50-RH <<>> @192.168.50.10 ns01.dns.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 46079
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ed6c29fff1f38088010000006b33869d56c5aaafaedb43b9 (good)
;; QUESTION SECTION:
;ns01.dns.lab.                  IN      A

;; ANSWER SECTION:
ns01.dns.lab.           3600    IN      A       192.168.50.10

;; Query time: 0 msec
;; SERVER: 192.168.50.10#53(192.168.50.10)
;; WHEN: Tue Dec 29 10:08:29 UTC 2026
;; MSG SIZE  rcvd: 85

[vagrant@client ~]$

```
Вариант, когда на ns01 понизил защиту setenforce 0

```

[vagrant@client ~]$ nsupdate -k /etc/named.zonetransfer.key
> server 192.168.50.10
> zone ddns.lab
> update add www.ddns.lab. 60 A 192.168.50.15
> send
> update add www.ddns.lab. 60 A 192.168.50.20
> send
update failed: SERVFAIL
> update add www.ddns.lab. 60 A 192.168.50.20
> send
> quir
incorrect section name: quir
> quit

[vagrant@client ~]$  dig @192.168.50.10 www.ddns.lab

; <<>> DiG 9.16.50-RH <<>> @192.168.50.10 www.ddns.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 8473
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 394f7c0bf6c1e997010000006b338bdbbc4f579686357a65 (good)
;; QUESTION SECTION:
;www.ddns.lab.                  IN      A

;; ANSWER SECTION:
www.ddns.lab.           60      IN      A       192.168.50.15
www.ddns.lab.           60      IN      A       192.168.50.20

;; Query time: 0 msec
;; SERVER: 192.168.50.10#53(192.168.50.10)
;; WHEN: Tue Dec 29 10:30:51 UTC 2026
;; MSG SIZE  rcvd: 101

[vagrant@client ~]$
 ```

 ВМ ns01

 ```
 E:\Vagrant\SeLinuxExt>vagrant ssh ns01
[vagrant@ns01 ~]$ sudo -i
[root@ns01 ~]# cat /var/log/audit/audit.log | audit2why
type=AVC msg=audit(1798535701.337:657): avc:  denied  { open } for  pid=3544 comm="20-chrony-dhcp" path="/etc/sysconfig/network-scripts/ifcfg-eth1" dev="sda4" ino=17015106 scontext=system_u:system_r:NetworkManager_dispatcher_chronyc_t:s0 tcontext=unconfined_u:object_r:user_tmp_t:s0 tclass=file permissive=0

        Was caused by:
                Missing type enforcement (TE) allow rule.

                You can use audit2allow to generate a loadable module to allow this access.

type=AVC msg=audit(1798536856.716:1645): avc:  denied  { write } for  pid=10940 comm="isc-net-0001" name="dynamic" dev="sda4" ino=80917 scontext=system_u:system_r:named_t:s0 
tcontext=unconfined_u:object_r:named_conf_t:s0 tclass=dir permissive=0

        Was caused by:
                Missing type enforcement (TE) allow rule.

                You can use audit2allow to generate a loadable module to allow this access.

[root@ns01 ~]#
[root@ns01 ~]#
[root@ns01 ~]#
[root@ns01 ~]# ls -alZ /var/named/named.localhost
-rw-r-----. 1 root named system_u:object_r:named_zone_t:s0 152 Nov 12 07:19 /var/named/named.localhost
[root@ns01 ~]#
[root@ns01 ~]#
[root@ns01 ~]# ls -laZ /etc/named
total 28
drw-rwx---.  3 root named system_u:object_r:named_conf_t:s0      121 Dec 29 09:28 .
drwxr-xr-x. 87 root root  system_u:object_r:etc_t:s0            8192 Dec 29 09:28 ..
drw-rwx---.  2 root named unconfined_u:object_r:named_conf_t:s0   56 Dec 29 09:28 dynamic
-rw-rw----.  1 root named system_u:object_r:named_conf_t:s0      784 Dec 29 09:28 named.50.168.192.rev
-rw-rw----.  1 root named system_u:object_r:named_conf_t:s0      610 Dec 29 09:28 named.dns.lab
-rw-rw----.  1 root named system_u:object_r:named_conf_t:s0      609 Dec 29 09:28 named.dns.lab.view1
-rw-rw----.  1 root named system_u:object_r:named_conf_t:s0      657 Dec 29 09:28 named.newdns.lab
[root@ns01 ~]#
[root@ns01 ~]#
[root@ns01 ~]# sudo semanage fcontext -l | grep named
/dev/gpmdata                                       named pipe         system_u:object_r:gpmctl_t:s0
/dev/initctl                                       named pipe         system_u:object_r:initctl_t:s0
/dev/xconsole                                      named pipe         system_u:object_r:xconsole_device_t:s0
/dev/xen/tapctrl.*                                 named pipe         system_u:object_r:xenctl_t:s0
/etc/named(/.*)?                                   all files          system_u:object_r:named_conf_t:s0
/etc/named\.caching-nameserver\.conf               regular file       system_u:object_r:named_conf_t:s0
/etc/named\.conf                                   regular file       system_u:object_r:named_conf_t:s0
/etc/named\.rfc1912.zones                          regular file       system_u:object_r:named_conf_t:s0
/etc/named\.root\.hints                            regular file       system_u:object_r:named_conf_t:s0
/etc/rc\.d/init\.d/named                           regular file       system_u:object_r:named_initrc_exec_t:s0
/etc/rc\.d/init\.d/named-sdb                       regular file       system_u:object_r:named_initrc_exec_t:s0
/etc/rc\.d/init\.d/unbound                         regular file       system_u:object_r:named_initrc_exec_t:s0
/etc/rndc.*                                        regular file       system_u:object_r:named_conf_t:s0
/etc/unbound(/.*)?                                 all files          system_u:object_r:named_conf_t:s0
/usr/lib/systemd/system/named-sdb.*                regular file       system_u:object_r:named_unit_file_t:s0
/usr/lib/systemd/system/named.*                    regular file       system_u:object_r:named_unit_file_t:s0
/usr/lib/systemd/system/unbound.*                  regular file       system_u:object_r:named_unit_file_t:s0
/usr/lib/systemd/systemd-hostnamed                 regular file       system_u:object_r:systemd_hostnamed_exec_t:s0
/usr/sbin/lwresd                                   regular file       system_u:object_r:named_exec_t:s0
/usr/sbin/named                                    regular file       system_u:object_r:named_exec_t:s0
/usr/sbin/named-checkconf                          regular file       system_u:object_r:named_checkconf_exec_t:s0
/usr/sbin/named-pkcs11                             regular file       system_u:object_r:named_exec_t:s0
/usr/sbin/named-sdb                                regular file       system_u:object_r:named_exec_t:s0
/usr/sbin/unbound                                  regular file       system_u:object_r:named_exec_t:s0
/usr/sbin/unbound-anchor                           regular file       system_u:object_r:named_exec_t:s0
/usr/sbin/unbound-checkconf                        regular file       system_u:object_r:named_exec_t:s0
/usr/sbin/unbound-control                          regular file       system_u:object_r:named_exec_t:s0
/usr/share/munin/plugins/named                     regular file       system_u:object_r:services_munin_plugin_exec_t:s0
/var/lib/softhsm(/.*)?                             all files          system_u:object_r:named_cache_t:s0
/var/lib/unbound(/.*)?                             all files          system_u:object_r:named_cache_t:s0
/var/log/named.*                                   regular file       system_u:object_r:named_log_t:s0
/var/named(/.*)?                                   all files          system_u:object_r:named_zone_t:s0
/var/named/chroot(/.*)?                            all files          system_u:object_r:named_conf_t:s0
/var/named/chroot/dev                              directory          system_u:object_r:device_t:s0
/var/named/chroot/dev/log                          socket             system_u:object_r:devlog_t:s0
/var/named/chroot/dev/null                         character device   system_u:object_r:null_device_t:s0
/var/named/chroot/dev/random                       character device   system_u:object_r:random_device_t:s0
/var/named/chroot/dev/urandom                      character device   system_u:object_r:urandom_device_t:s0
/var/named/chroot/dev/zero                         character device   system_u:object_r:zero_device_t:s0
/var/named/chroot/etc(/.*)?                        all files          system_u:object_r:etc_t:s0
/var/named/chroot/etc/localtime                    regular file       system_u:object_r:locale_t:s0
/var/named/chroot/etc/named\.caching-nameserver\.conf regular file       system_u:object_r:named_conf_t:s0
/var/named/chroot/etc/named\.conf                  regular file       system_u:object_r:named_conf_t:s0
/var/named/chroot/etc/named\.rfc1912.zones         regular file       system_u:object_r:named_conf_t:s0
/var/named/chroot/etc/named\.root\.hints           regular file       system_u:object_r:named_conf_t:s0
/var/named/chroot/etc/pki(/.*)?                    all files          system_u:object_r:cert_t:s0
/var/named/chroot/etc/rndc\.key                    regular file       system_u:object_r:dnssec_t:s0
/var/named/chroot/lib(/.*)?                        all files          system_u:object_r:lib_t:s0
/var/named/chroot/proc(/.*)?                       all files          <<None>>
/var/named/chroot/run/named.*                      all files          system_u:object_r:named_var_run_t:s0
/var/named/chroot/usr/lib(/.*)?                    all files          system_u:object_r:lib_t:s0
/var/named/chroot/var/log                          directory          system_u:object_r:var_log_t:s0
/var/named/chroot/var/log/named.*                  regular file       system_u:object_r:named_log_t:s0
/var/named/chroot/var/named(/.*)?                  all files          system_u:object_r:named_zone_t:s0
/var/named/chroot/var/named/data(/.*)?             all files          system_u:object_r:named_cache_t:s0
/var/named/chroot/var/named/dynamic(/.*)?          all files          system_u:object_r:named_cache_t:s0
/var/named/chroot/var/named/named\.ca              regular file       system_u:object_r:named_conf_t:s0
/var/named/chroot/var/named/slaves(/.*)?           all files          system_u:object_r:named_cache_t:s0
/var/named/chroot/var/run/dbus(/.*)?               all files          system_u:object_r:system_dbusd_var_run_t:s0
/var/named/chroot/var/run/named.*                  all files          system_u:object_r:named_var_run_t:s0
/var/named/chroot/var/tmp(/.*)?                    all files          system_u:object_r:named_cache_t:s0
/var/named/chroot_sdb/dev                          directory          system_u:object_r:device_t:s0
/var/named/chroot_sdb/dev/null                     character device   system_u:object_r:null_device_t:s0
/var/named/chroot_sdb/dev/random                   character device   system_u:object_r:random_device_t:s0
/var/named/chroot_sdb/dev/urandom                  character device   system_u:object_r:urandom_device_t:s0
/var/named/chroot_sdb/dev/zero                     character device   system_u:object_r:zero_device_t:s0
/var/named/data(/.*)?                              all files          system_u:object_r:named_cache_t:s0
/var/named/dynamic(/.*)?                           all files          system_u:object_r:named_cache_t:s0
/var/named/named\.ca                               regular file       system_u:object_r:named_conf_t:s0
/var/named/slaves(/.*)?                            all files          system_u:object_r:named_cache_t:s0
/var/run/bind(/.*)?                                all files          system_u:object_r:named_var_run_t:s0
/var/run/ecblp0                                    named pipe         system_u:object_r:cupsd_var_run_t:s0
/var/run/initctl                                   named pipe         system_u:object_r:initctl_t:s0
/var/run/named(/.*)?                               all files          system_u:object_r:named_var_run_t:s0
/var/run/ndc                                       socket             system_u:object_r:named_var_run_t:s0
/var/run/systemd/initctl/fifo                      named pipe         system_u:object_r:initctl_t:s0
/var/run/unbound(/.*)?                             all files          system_u:object_r:named_var_run_t:s0
/var/named/chroot/usr/lib64 = /usr/lib
/var/named/chroot/lib64 = /usr/lib
/var/named/chroot/var = /var
[root@ns01 ~]#
[root@ns01 ~]# semanage fcontext -l | grep named_zone_t
/var/named(/.*)?                                   all files          system_u:object_r:named_zone_t:s0
/var/named/chroot/var/named(/.*)?                  all files          system_u:object_r:named_zone_t:s0
[root@ns01 ~]#
[root@ns01 ~]# chcon -R -t named_zone_t /etc/named
[root@ns01 ~]# ls -laZ /etc/named
total 28
drw-rwx---.  3 root named system_u:object_r:named_zone_t:s0      121 Dec 29 09:28 .
drwxr-xr-x. 87 root root  system_u:object_r:etc_t:s0            8192 Dec 29 09:28 ..
drw-rwx---.  2 root named unconfined_u:object_r:named_zone_t:s0   56 Dec 29 09:28 dynamic
-rw-rw----.  1 root named system_u:object_r:named_zone_t:s0      784 Dec 29 09:28 named.50.168.192.rev
-rw-rw----.  1 root named system_u:object_r:named_zone_t:s0      610 Dec 29 09:28 named.dns.lab
-rw-rw----.  1 root named system_u:object_r:named_zone_t:s0      609 Dec 29 09:28 named.dns.lab.view1
-rw-rw----.  1 root named system_u:object_r:named_zone_t:s0      657 Dec 29 09:28 named.newdns.lab
[root@ns01 ~]# sudo reboot
[root@ns01 ~]# Connection to 127.0.0.1 closed by remote host.

[vagrant@ns01 ~]$ sudo -i
[root@ns01 named]# restorecon -v -R /etc/named
Relabeled /etc/named from system_u:object_r:named_zone_t:s0 to system_u:object_r:named_conf_t:s0
Relabeled /etc/named/named.dns.lab.view1 from system_u:object_r:named_zone_t:s0 to system_u:object_r:named_conf_t:s0
Relabeled /etc/named/named.dns.lab from system_u:object_r:named_zone_t:s0 to system_u:object_r:named_conf_t:s0
Relabeled /etc/named/dynamic from unconfined_u:object_r:named_zone_t:s0 to unconfined_u:object_r:named_conf_t:s0
Relabeled /etc/named/dynamic/named.ddns.lab from system_u:object_r:named_zone_t:s0 to system_u:object_r:named_conf_t:s0
Relabeled /etc/named/dynamic/named.ddns.lab.view1 from system_u:object_r:named_zone_t:s0 to system_u:object_r:named_conf_t:s0
Relabeled /etc/named/dynamic/named.ddns.lab.view1.jnl from system_u:object_r:named_zone_t:s0 to system_u:object_r:named_conf_t:s0
Relabeled /etc/named/named.newdns.lab from system_u:object_r:named_zone_t:s0 to system_u:object_r:named_conf_t:s0
Relabeled /etc/named/named.50.168.192.rev from system_u:object_r:named_zone_t:s0 to system_u:object_r:named_conf_t:s0
[root@ns01 named]# ls -alZ /etc/named
total 28
drw-rwx---.  3 root named system_u:object_r:named_conf_t:s0      121 Dec 29 09:28 .
drwxr-xr-x. 87 root root  system_u:object_r:etc_t:s0            8192 Dec 29 10:02 ..
drw-rwx---.  2 root named unconfined_u:object_r:named_conf_t:s0   88 Dec 29 10:15 dynamic
-rw-rw----.  1 root named system_u:object_r:named_conf_t:s0      784 Dec 29 09:28 named.50.168.192.rev
-rw-rw----.  1 root named system_u:object_r:named_conf_t:s0      610 Dec 29 09:28 named.dns.lab
-rw-rw----.  1 root named system_u:object_r:named_conf_t:s0      609 Dec 29 09:28 named.dns.lab.view1
-rw-rw----.  1 root named system_u:object_r:named_conf_t:s0      657 Dec 29 09:28 named.newdns.lab
[root@ns01 named]#
[root@ns01 ~]# setenforce 0
[root@ns01 ~]# getenforce
Permissive
[root@ns01 ~]#
 ```

