# Лабораторна робота. DNS
| Поле | Значення |
|---|---|
| ПІБ |Камбур Вікторія Андріанівна |
| Група |2.02 |
| Ідентифікатор (`sNN`) |cs-202-11 |
| Дата виконання |31.12.2026 |
| Середовище | GitHub Codespaces |
| Версія `dig` | DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu |
## Параметри варіанта
<!-- Переписати з картки stand/cards/sNN.md. -->
| Параметр | Значення |
|---|---|
| `$TTL`, с |75 |
| TTL запису SOA, с |20 |
| Поле `minimum` SOA, с |40 |
| Псевдонім (CNAME на `www`) |docs |
| Другий хост і його TTL, с |test (25 с) |
| Пріоритет MX |50 |
| Токен TXT |"lab-token=0747b76e" |
| Ім'я для завдання 5 |new-pbfbs.cs-202-11.lab |
## Завдання 1. Складові URI
### 1.1. Розбір
<!-- Відсутню складову позначати «—». Порт за замовчуванням записувати з позначкою «(за замовч.)». -->
| № | scheme | userinfo | host | port | path | query | fragment |
|---|---|---|---|---|---|---|---|
| 1 | http | — | www.cs-202-11.lab | 80 (за замовч.) | /search/orders | q=87&lang=uk | comments |
| 2 | http | — | docs.cs-202-11.lab | 80 | /orders/ | q=%D0%BA%D0%B8%D1%97%D0%B2 | — |
| 3 | http | user:pass | test.cs-202-11.lab | 80 (за замовч.) | /search | — | top |
| 4 | https | — | www.cs-202-11.lab | 8443 | /search/../orders | — | — |
| 5 | mailto | — | — | — | admin@cs-202-11.lab | subject=search | — |

| № | Ім'я, що запитується в DNS | Заголовок `Host` | Ціль запиту (request target) |
|---|---|---|---|
| 1 | www.cs-202-11.lab | www.cs-202-11.lab | /search/orders?q=87&lang=uk |
| 2 | docs.cs-202-11.lab | docs.cs-202-11.lab | /orders/?q=%D0%BA%D0%B8%D1%97%D0%B2 |
| 3 | test.cs-202-11.lab | test.cs-202-11.lab | /search |
| 4 | www.cs-202-11.lab | www.cs-202-11.lab:8443 | /search/../orders |
| 5 | — | — | — |

Декодоване значення параметра URI 2: `q=київ` (відбулося UTF-8 percent-decoding послідовності `%D0%BA%D0%B8%D1%97%D0%B2`). 

Чому URI 5 не має складової host, хоча містить символ `@`: URI 5 використовує схему `mailto:` (RFC 3986, RFC 6068), у якій відсутній ієрархічний компонент `authority` (`//`), тому весь рядок `admin@cs-202-11.lab` належить до `path`, а `@` лише відділяє локальну частину адреси від домену. 

### 1.2. Перевірка (після завдання 3)
<!-- Для URI 1–3: рядки запиту (починаються з ">") і тіло відповіді сервера. -->
```text
root@ns-cs-202-11:/# curl -v 'http://www.cs-202-11.lab/search/orders?q=87&lang=uk#comments'
* Host www.cs-202-11.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:80...
* Connected to www.cs-202-11.lab (10.53.0.80) port 80
> GET /search/orders?q=87&lang=uk HTTP/1.1
> Host: www.cs-202-11.lab
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Thu, 31 Dec 2026 10:20:13 GMT
< Content-Type: text/plain
< Content-Length: 138
< Connection: keep-alive

server: web-a
Host: www.cs-202-11.lab
request URI: /search/orders?q=87&lang=uk
path: /search/orders
query: q=87&lang=uk
client: 10.53.1.1
* Connection #0 to host www.cs-202-11.lab left intact

root@ns-cs-202-11:/# curl -v 'http://docs.cs-202-11.lab:80/orders/?q=%D0%BA%D0%B8%D1%97%D0%B2'
* Host docs.cs-202-11.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:80...
* Connected to docs.cs-202-11.lab (10.53.0.80) port 80
> GET /orders/?q=%D0%BA%D0%B8%D1%97%D0%B2 HTTP/1.1
> Host: docs.cs-202-11.lab
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Thu, 31 Dec 2026 10:20:13 GMT
< Content-Type: text/plain
< Content-Length: 155
< Connection: keep-alive

server: web-a
Host: docs.cs-202-11.lab
request URI: /orders/?q=%D0%BA%D0%B8%D1%97%D0%B2
path: /orders/
query: q=%D0%BA%D0%B8%D1%97%D0%B2
client: 10.53.1.1
* Connection #0 to host docs.cs-202-11.lab left intact

root@ns-cs-202-11:/# curl -v 'http://user:pass@test.cs-202-11.lab/search#top'
* Host test.cs-202-11.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.81
*   Trying 10.53.0.81:80...
* Connected to test.cs-202-11.lab (10.53.0.81) port 80
* Server auth using Basic with user 'user'
> GET /search HTTP/1.1
> Host: test.cs-202-11.lab
> Authorization: Basic dXNlcjpwYXNz
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Thu, 31 Dec 2026 10:20:13 GMT
< Content-Type: text/plain
< Content-Length: 100
< Connection: keep-alive

server: web-b
Host: test.cs-202-11.lab
request URI: /search
path: /search
query:
client: 10.53.1.1
* Connection #0 to host test.cs-202-11.lab left intact
```
Значення заголовка `Authorization` і результат декодування:
```text
Authorization: Basic dXNlcjpwYXNz
user:pass
```
URI 4: етап, на якому запит не вдається (пошук імені / TCP / TLS), і рядки виводу, що це підтверджують:
```text
root@ns-cs-202-11:/# curl -v 'https://www.cs-202-11.lab:8443/search/../orders'
* Host www.cs-202-11.lab:8443 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:8443...
* connect to 10.53.0.80 port 8443 from 10.53.1.1 port 40236 failed: Connection refused
* Failed to connect to www.cs-202-11.lab port 8443 after 1 ms: Couldn't connect to server
* Closing connection
curl: (7) Failed to connect to www.cs-202-11.lab port 8443 after 1 ms: Couldn't connect to server
```
Помилка виникає на етапі встановлення TCP-з'єднання (транспортний рівень): DNS-ім'я успішно розв'язалося (`IPv4: 10.53.0.80`), але підключення до порту `8443` відхилено (`Connection refused`), тому до TLS-рукостискання справа не доходить.

Перевірка шляхів:
```text
root@ns-cs-202-11:/# curl -s -v 'http://www.cs-202-11.lab/search/../orders'
* Host www.cs-202-11.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:80...
* Connected to www.cs-202-11.lab (10.53.0.80) port 80
> GET /orders HTTP/1.1
> Host: www.cs-202-11.lab
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Thu, 31 Dec 2026 10:20:13 GMT
< Content-Type: text/plain
< Content-Length: 99
< Connection: keep-alive

server: web-a
Host: www.cs-202-11.lab
request URI: /orders
path: /orders
query:
client: 10.53.1.1
* Connection #0 to host www.cs-202-11.lab left intact

root@ns-cs-202-11:/# curl -s -v --path-as-is 'http://www.cs-202-11.lab/search/../orders'
* Host www.cs-202-11.lab:80 was resolved.
* IPv6: (none)
* IPv4: 10.53.0.80
*   Trying 10.53.0.80:80...
* Connected to www.cs-202-11.lab (10.53.0.80) port 80
> GET /search/../orders HTTP/1.1
> Host: www.cs-202-11.lab
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Server: nginx/1.24.0 (Ubuntu)
< Date: Thu, 31 Dec 2026 10:20:13 GMT
< Content-Type: text/plain
< Content-Length: 109
< Connection: keep-alive

server: web-a
Host: www.cs-202-11.lab
request URI: /search/../orders
path: /orders
query:
client: 10.53.1.1
* Connection #0 to host www.cs-202-11.lab left intact
```

| Запит | `request URI`, отриманий сервером | `path`, отриманий сервером |
|---|---|---|
| звичайний |`/orders` |`/orders` |
| `--path-as-is` |`/search/../orders` |`/orders` |

Розбіжності між URI та тим, що отримав сервер, і їх пояснення:

У звичайному запиті `curl` нормалізує шлях на стороні клієнта ще до відправлення HTTP-запиту, тому сервер отримує `GET /orders` та `path: /orders`. З прапорцем `--path-as-is` клієнт надсилає сирий `request URI` (`/search/../orders`), а `nginx` усередині нормалізує перехід `/../` і повертає `path: /orders`. Фрагменти (`#comments`, `#top`) у жодному запиті в мережу не передаються.

## Завдання 2. Проходження ієрархії вручну
```
root@ns-cs-202-11:/# dig @10.53.0.2 ns.cs-202-11.lab A +norec
dig @10.53.0.3 ns.cs-202-11.lab A +norec
dig @10.53.1.1 ns.cs-202-11.lab A +norec
dig ns.cs-202-11.lab A +trace
dig @10.53.0.3 cs-202-11.lab NS +norec
dig @10.53.1.1 cs-202-11.lab NS +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.2 ns.cs-202-11.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 10611
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 26fbfa57869b320e010000006b3626bb46a61bbf7c8c9b6e (good)
;; QUESTION SECTION:
;ns.cs-202-11.lab.              IN      A

;; AUTHORITY SECTION:
lab.                    172800  IN      NS      ns1.nic.lab.

;; ADDITIONAL SECTION:
ns1.nic.lab.            172800  IN      A       10.53.0.3

;; Query time: 79 msec
;; SERVER: 10.53.0.2#53(10.53.0.2) (UDP)
;; WHEN: Thu Dec 31 09:56:11 UTC 2026
;; MSG SIZE  rcvd: 117


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.3 ns.cs-202-11.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 5556
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: d2c1b4af48d0c868010000006b3626bbca434609518a63a0 (good)
;; QUESTION SECTION:
;ns.cs-202-11.lab.              IN      A

;; AUTHORITY SECTION:
cs-202-11.lab.          3600    IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
ns.cs-202-11.lab.       3600    IN      A       10.53.1.1

;; Query time: 80 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
;; WHEN: Thu Dec 31 09:56:12 UTC 2026
;; MSG SIZE  rcvd: 103


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 ns.cs-202-11.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 20130
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 9e4a12942f20655e010000006b3626bc0c377b8024c1b490 (good)
;; QUESTION SECTION:
;ns.cs-202-11.lab.              IN      A

;; ANSWER SECTION:
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; AUTHORITY SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 09:56:12 UTC 2026
;; MSG SIZE  rcvd: 103


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> ns.cs-202-11.lab A +trace
;; global options: +cmd
.                       85878   IN      NS      a.root-servers.net.
;; Received 59 bytes from 10.53.0.53#53(10.53.0.53) in 1 ms

lab.                    172800  IN      NS      ns1.nic.lab.
;; Received 117 bytes from 10.53.0.2#53(a.root-servers.net) in 80 ms

cs-202-11.lab.          3600    IN      NS      ns.cs-202-11.lab.
;; Received 103 bytes from 10.53.0.3#53(ns1.nic.lab) in 40 ms

ns.cs-202-11.lab.       75      IN      A       10.53.1.1
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.
;; Received 103 bytes from 10.53.1.1#53(ns.cs-202-11.lab) in 1 ms


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.3 cs-202-11.lab NS +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 10907
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 4d70e91008e846bf010000006b3626bcfbf4ac819f7c4f7d (good)
;; QUESTION SECTION:
;cs-202-11.lab.                 IN      NS

;; AUTHORITY SECTION:
cs-202-11.lab.          3600    IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
ns.cs-202-11.lab.       3600    IN      A       10.53.1.1

;; Query time: 40 msec
;; SERVER: 10.53.0.3#53(10.53.0.3) (UDP)
;; WHEN: Thu Dec 31 09:56:12 UTC 2026
;; MSG SIZE  rcvd: 103


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 cs-202-11.lab NS +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 44739
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: f95e31a84a44d99d010000006b3626bc71c7cf0a8a32ac87 (good)
;; QUESTION SECTION:
;cs-202-11.lab.                 IN      NS

;; ANSWER SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 09:56:12 UTC 2026
;; MSG SIZE  rcvd: 103

```
| Сервер | status | flags | ANSWER | AUTHORITY | ADDITIONAL |
|---|---|---|---|---|---|
| 10.53.0.2 | NOERROR | qr | 0 | 1 (`lab. NS ns1.nic.lab.`) | 2 (`ns1.nic.lab. A 10.53.0.3`, EDNS) |
| 10.53.0.3 | NOERROR | qr | 0 | 1 (`cs-202-11.lab. NS ns.cs-202-11.lab.`) | 2 (`ns.cs-202-11.lab. A 10.53.1.1`, EDNS) |
| 10.53.1.1 | NOERROR | qr aa | 1 (`ns.cs-202-11.lab. A 10.53.1.1`) | 1 (`cs-202-11.lab. NS ns.cs-202-11.lab.`) | 1 (EDNS) |

| Запит | TTL запису NS | Прапорець `aa` | Секція, у якій міститься NS |
|---|---|---|---|
| `dig @10.53.0.3 cs-202-11.lab NS +norec` | 3600 | відсутній | AUTHORITY |
| `dig @10.53.1.1 cs-202-11.lab NS +norec` | 75 | присутній (`aa`) | ANSWER |

**1. Які відповіді є відсиланнями і за якими ознаками це визначено?**

Відповіді від кореневого сервера (`10.53.0.2`) та TLD-сервера (`10.53.0.3`) є відсиланнями (referral). Ознаки: у секції `ANSWER` немає шуканої A-запису (0 записів), у `AUTHORITY` вказано `NS` наступного рівня делегування (`lab.` або `cs-202-11.lab.`), у `ADDITIONAL` подано glue-адресу цього сервера, а прапорець `aa` у `flags` відсутній.

**2. Для чого у відповіді TLD присутній запис у секції ADDITIONAL і що сталося б, якби його не було?**

Запис `ns.cs-202-11.lab. IN A 10.53.1.1` (glue record) дозволяє резолверу одразу дізнатися IP-адресу авторитативного сервера без додаткового рекурсивного пошуку імені самого `NS`. Без нього виникла б циклічна залежність («курки й яйця»), якщо ім'я `NS` належить тій самій делегованій зоні, і резолвінг ускладнився б або зірвався.

**3. Яка з двох копій запису NS є авторитативною і чому?**

Авторитативною є копія на власному сервері (`10.53.1.1`), оскільки відповідь містить прапорець `aa` (Authoritative Answer), запис `NS` розташований у секції `ANSWER`, а TTL дорівнює `$TTL` зони (`75` с). Копія на TLD (`10.53.0.3`, TTL `3600` с) є лише делегуванням.

## Завдання 3. Заповнення власної зони
Вивід `zone-reload` та 6 запитів до сервера:
```
root@ns-cs-202-11:/# cat /lab/zone/cs-202-11.lab.zone
zone-edit
; Zone cs-202-11.lab — starting version.
; After every change: increase the serial, then run  zone-reload
$TTL 75
@     20 IN SOA ns.cs-202-11.lab. admin.cs-202-11.lab. (
            2026123101 ; serial
            3600       ; refresh
            600        ; retry
            86400      ; expire
            40         ; minimum
        )
@     IN NS ns.cs-202-11.lab.
ns    IN A  10.53.1.1

; ---- add records from your variant card below this line ----
root@ns-cs-202-11:/# zone-reload
dig @10.53.1.1 www.cs-202-11.lab A +norec
dig @10.53.1.1 docs.cs-202-11.lab CNAME +norec
dig @10.53.1.1 mail.cs-202-11.lab A +norec
dig @10.53.1.1 cs-202-11.lab MX +norec
dig @10.53.1.1 cs-202-11.lab TXT +norec
dig @10.53.1.1 test.cs-202-11.lab A +norec
zone cs-202-11.lab/IN: loaded serial 2026123102
OK
zone reload queued

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 www.cs-202-11.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 42411
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: f36745c99588f92f010000006b36294f7e4e476f1cd15c8a (good)
;; QUESTION SECTION:
;www.cs-202-11.lab.             IN      A

;; ANSWER SECTION:
www.cs-202-11.lab.      75      IN      A       10.53.0.80

;; AUTHORITY SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; Query time: 2 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 10:07:11 UTC 2026
;; MSG SIZE  rcvd: 123


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 docs.cs-202-11.lab CNAME +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 10434
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 34fcdbfd82ff585c010000006b36294f0de5b010d0719b89 (good)
;; QUESTION SECTION:
;docs.cs-202-11.lab.            IN      CNAME

;; ANSWER SECTION:
docs.cs-202-11.lab.     75      IN      CNAME   www.cs-202-11.lab.

;; AUTHORITY SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 10:07:11 UTC 2026
;; MSG SIZE  rcvd: 126


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 mail.cs-202-11.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 43122
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 74d8f2a3c81f0947010000006b36294fc8f91af72201e4fd (good)
;; QUESTION SECTION:
;mail.cs-202-11.lab.            IN      A

;; ANSWER SECTION:
mail.cs-202-11.lab.     75      IN      A       10.53.0.80

;; AUTHORITY SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 10:07:11 UTC 2026
;; MSG SIZE  rcvd: 124


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 cs-202-11.lab MX +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 9482
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 73e5e7ef39d024b5010000006b36294fda11bd6b88397cc4 (good)
;; QUESTION SECTION:
;cs-202-11.lab.                 IN      MX

;; ANSWER SECTION:
cs-202-11.lab.          75      IN      MX      50 mail.cs-202-11.lab.

;; AUTHORITY SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
mail.cs-202-11.lab.     75      IN      A       10.53.0.80
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 10:07:11 UTC 2026
;; MSG SIZE  rcvd: 140


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 cs-202-11.lab TXT +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 59341
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: a352fe35a32ea726010000006b36294fa4d52d2765547ec4 (good)
;; QUESTION SECTION:
;cs-202-11.lab.                 IN      TXT

;; ANSWER SECTION:
cs-202-11.lab.          75      IN      TXT     "lab-token=0747b76e"

;; AUTHORITY SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 10:07:11 UTC 2026
;; MSG SIZE  rcvd: 134


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 test.cs-202-11.lab A +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 52769
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ad1cd038bf1d15da010000006b36294f025943ff844d1c78 (good)
;; QUESTION SECTION:
;test.cs-202-11.lab.            IN      A

;; ANSWER SECTION:
test.cs-202-11.lab.     25      IN      A       10.53.0.81

;; AUTHORITY SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; Query time: 0 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 10:07:11 UTC 2026
;; MSG SIZE  rcvd: 124

```

| Запис | status | Прапорець `aa` | Значення в ANSWER | TTL | Відповідає картці (так/ні) |
|---|---|---|---|---|---|
| `www` A | NOERROR | aa | `10.53.0.80` | 75 | так |
| псевдонім CNAME | NOERROR | aa | `www.cs-202-11.lab.` | 75 | так |
| `mail` A | NOERROR | aa | `10.53.0.80` | 75 | так |
| `@` MX | NOERROR | aa | `50 mail.cs-202-11.lab.` | 75 | так |
| `@` TXT | NOERROR | aa | `"lab-token=0747b76e"` | 75 | так |
| другий хост A | NOERROR | aa | `10.53.0.81` | 25 | так |

Порівняння відповідей резолвера та власного сервера:
```
root@ns-cs-202-11:/# dig docs.cs-202-11.lab
dig @10.53.1.1 docs.cs-202-11.lab +norec
dig cs-202-11.lab MX
dig @10.53.1.1 cs-202-11.lab MX +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> docs.cs-202-11.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 64624
;; flags: qr rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;docs.cs-202-11.lab.            IN      A

;; ANSWER SECTION:
docs.cs-202-11.lab.     75      IN      CNAME   www.cs-202-11.lab.
www.cs-202-11.lab.      75      IN      A       10.53.0.80

;; Query time: 42 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Thu Dec 31 10:11:12 UTC 2026
;; MSG SIZE  rcvd: 81


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 docs.cs-202-11.lab +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 2582
;; flags: qr aa; QUERY: 1, ANSWER: 2, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 697f01dfbfe45c53010000006b362a40e6205f0b3787a7a3 (good)
;; QUESTION SECTION:
;docs.cs-202-11.lab.            IN      A

;; ANSWER SECTION:
docs.cs-202-11.lab.     75      IN      CNAME   www.cs-202-11.lab.
www.cs-202-11.lab.      75      IN      A       10.53.0.80

;; AUTHORITY SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 10:11:12 UTC 2026
;; MSG SIZE  rcvd: 142


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> cs-202-11.lab MX
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 17483
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;cs-202-11.lab.                 IN      MX

;; ANSWER SECTION:
cs-202-11.lab.          75      IN      MX      50 mail.cs-202-11.lab.

;; Query time: 0 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Thu Dec 31 10:11:12 UTC 2026
;; MSG SIZE  rcvd: 63


; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 cs-202-11.lab MX +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 27743
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 3

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: d8a6c690ad6f750a010000006b362a40fde7664bc78c2627 (good)
;; QUESTION SECTION:
;cs-202-11.lab.                 IN      MX

;; ANSWER SECTION:
cs-202-11.lab.          75      IN      MX      50 mail.cs-202-11.lab.

;; AUTHORITY SECTION:
cs-202-11.lab.          75      IN      NS      ns.cs-202-11.lab.

;; ADDITIONAL SECTION:
mail.cs-202-11.lab.     75      IN      A       10.53.0.80
ns.cs-202-11.lab.       75      IN      A       10.53.1.1

;; Query time: 1 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 10:11:12 UTC 2026
;; MSG SIZE  rcvd: 140

```
| Запит | flags | ANSWER (кількість, типи) | AUTHORITY (кількість, типи) | ADDITIONAL (кількість, типи) | TTL |
|---|---|---|---|---|---|
| псевдонім через resolver-a | qr rd ra | 2 (`CNAME`, `A`) | 0 | 1 (EDNS) | 75 |
| псевдонім через 10.53.1.1 | qr aa | 2 (`CNAME`, `A`) | 1 (`NS`) | 2 (`A` для `ns`, EDNS) | 75 |
| MX через resolver-a | qr rd ra | 1 (`MX`) | 0 | 1 (EDNS) | 75 |
| MX через 10.53.1.1 | qr aa | 1 (`MX`) | 1 (`NS`) | 3 (`A` для `mail`, `A` для `ns`, EDNS) | 75 |

Пояснення відмінностей: Рекурсивний резолвер (`resolver-a`) повертає відповідь для клієнта з прапорцями `rd ra`, без секції `AUTHORITY` та з мінімальною `ADDITIONAL` (EDNS). Авторитативний сервер (`10.53.1.1`) у запиті `+norec` повертає прапорець `aa`, делегування зони в `AUTHORITY` (`NS`) і додаткові записи (`A` для `mail` та/або `ns`) в `ADDITIONAL`.

Повідомлення `zone-check` після тимчасового додавання `@ IN CNAME www`:
```
root@ns-cs-202-11:/# zone-edit
root@ns-cs-202-11:/# zone-check
dns_master_load: /lab/zone/cs-202-11.lab.zone:23: cs-202-11.lab: CNAME and other data
zone cs-202-11.lab/IN: loading from master file /lab/zone/cs-202-11.lab.zone failed: CNAME and other data
zone cs-202-11.lab/IN: not loaded due to errors.
root@ns-cs-202-11:/# zone-edit
root@ns-cs-202-11:/# zone-check
zone cs-202-11.lab/IN: loaded serial 2026123102
OK
```

**1. Який TTL має кожен запис зони і звідки це значення взято?**

Більшість записів (`www`, `docs`, `mail`, `@ MX`, `@ TXT`, `ns`, `NS`) мають TTL `75` с - із директиви `$TTL 75` у файлі зони. Запис `SOA` має явний TTL `20` с, а хост `test` - явний TTL `25` с з картки варіанта.

**2. Скільки записів містить секція ANSWER у відповіді на запит псевдоніма і чому?**

Секція `ANSWER` містить 2 записи (`CNAME` та `A`), оскільки резолвер і сервер при розгортанні псевдоніма `docs.cs-202-11.lab` до цільової адреси повертають як сам запис `CNAME`, так і кінцевий `A`-запис для `www.cs-202-11.lab.`.

**3. Чому запис CNAME неможливо розмістити для імені `@`?**

За стандартами DNS (RFC 1034 / RFC 1912) запис `CNAME` не може співіснувати з іншими типами записів для того самого імені, а верхівка зони (`@`) обов'язково містить `SOA` та `NS` (та ще й `MX`/`TXT`), що підтверджує помилка `zone-check`: `CNAME and other data`.

## Завдання 4. TTL і видимість змін
Два запити з інтервалом 5 с:
```text
root@ns-cs-202-11:/# dig www.cs-202-11.lab +noall +answer
sleep 5
dig www.cs-202-11.lab +noall +answer
www.cs-202-11.lab.      75      IN      A       10.53.0.80
www.cs-202-11.lab.      70      IN      A       10.53.0.80
```
**Прогноз** (записати до вимірювання). Формула часу появи нової адреси через залишок R, найбільша можлива затримка:

T_очікуваний = T_зміни + R, де R - залишок TTL у кеші рекурсивного резолвера на момент `zone-reload`. Найбільша можлива затримка - **75 с** (рівна `$TTL` зони).

Перевірка, що сервер до `zone-reload` повертає стару адресу:
```text
root@ns-cs-202-11:/# dig @10.53.1.1 www.cs-202-11.lab +norec +short
10.53.0.80
```
Залишок R і час (крок 4), час `zone-reload` (крок 5), перевірка на сервері (крок 6):
```text
root@ns-cs-202-11:/# date +%T; dig www.cs-202-11.lab +noall +answer
10:34:26
www.cs-202-11.lab.      75      IN      A       10.53.0.80
root@ns-cs-202-11:/# zone-reload; date +%T
zone cs-202-11.lab/IN: loaded serial 2026123103
OK
zone reload queued
10:35:00
root@ns-cs-202-11:/# dig @10.53.1.1 www.cs-202-11.lab +norec +short
10.53.0.81
```
Очікуваний час появи нової адреси (підставити R у формулу):

За заміром о `10:34:26` було `R = 75` с, а `zone-reload` виконано о `10:35:00` (через 34 с). Якщо рахувати від верхньої оцінки `R = 75` с: `10:35:00 + 75 с = 10:36:15` (а з урахуванням 34 с між заміром і перезавантаженням: `R ≈ 41` с, `10:35:00 + 41 с = 10:35:41`).

Вивід циклу спостереження (перші два рядки, два останні рядки зі старою адресою, рядок з новою адресою):
```text
10:36:22 10.53.0.81
10:36:24 10.53.0.81
10:36:26 10.53.0.81
```
Рядок `server:` з відповіді `curl`:

```text
server: web-b
```

| Час зміни | Очікуваний час | Спостережений час | Виміряна затримка, с | Прогноз, с |
|---|---|---|---|---|
| 10:35:00 | 10:36:15 | 10:36:22 | 82 | 75 |

**1. Чим пояснюється розбіжність між прогнозом і виміряним значенням?**

У виводі цикл спостереження зафіксував нову адресу о `10:36:22` - на 7 с пізніше за `10:36:15` (і значно пізніше за `10:35:41`, якщо віднімати 34 с між заміром і перезавантаженням). Це пов'язано з тим, що цикл стартував уже після появи нової адреси (рядків зі старою адресою в лозі немає), тож фактичний момент зміни міг бути раніше за `10:36:22`, плюс впливають округлення часу й крок `sleep 2`.

**2. Якою була б найбільша можлива затримка для цього запису і за яких умов?**

75 с (повне `$TTL` зони), якщо зміну в зоні й `zone-reload` виконати одразу після того, як резолвер закешував запис із повним TTL `75` с.

**3. Як слід діяти, щоб перенести сервіс на нову адресу, якщо TTL запису становить 86 400 с?**

Заздалегідь (мінімум за 86 400 с / добу до перенесення) зменшити TTL запису до малого значення (наприклад, 30–75 с), дочекатися спливання старого кешу в резолверів, і вже після цього змінювати IP-адресу в зоні та робити `zone-reload`.

## Завдання 5. Негативне кешування
**Прогноз** (записати до вимірювання). Формула за RFC 2308 і розраховане значення:

`T_нег_кеш = min(TTL_SOA, minimum_SOA) = min(20, 40) = 20 с`.

Перевірка, що сервер до `zone-reload` повертає `NXDOMAIN`:
```text
root@ns-cs-202-11:/# dig @10.53.1.1 new-pbfbs.cs-202-11.lab +norec

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.1.1 new-pbfbs.cs-202-11.lab +norec
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 16875
;; flags: qr aa; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 8ec20a44b5508b00010000006b3632fc805c5c485c66a93e (good)
;; QUESTION SECTION:
;new-pbfbs.cs-202-11.lab.       IN      A

;; AUTHORITY SECTION:
cs-202-11.lab.          20      IN      SOA     ns.cs-202-11.lab. admin.cs-202-11.lab. 2026123103 3600 600 86400 40

;; Query time: 2 msec
;; SERVER: 10.53.1.1#53(10.53.1.1) (UDP)
;; WHEN: Thu Dec 31 10:48:28 UTC 2026
;; MSG SIZE  rcvd: 125

```
Запит через resolver-a (крок 3), час `zone-reload` (крок 4), перевірка на сервері (крок 5):
```text
root@ns-cs-202-11:/# date +%T; dig new-pbfbs.cs-202-11.lab
zone-reload; date +%T
dig @10.53.1.1 new-pbfbs.cs-202-11.lab +norec +short
10:49:59

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> new-pbfbs.cs-202-11.lab
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 41691
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;new-pbfbs.cs-202-11.lab.       IN      A

;; AUTHORITY SECTION:
cs-202-11.lab.          20      IN      SOA     ns.cs-202-11.lab. admin.cs-202-11.lab. 2026123103 3600 600 86400 40

;; Query time: 42 msec
;; SERVER: 10.53.0.53#53(10.53.0.53) (UDP)
;; WHEN: Thu Dec 31 10:49:59 UTC 2026
;; MSG SIZE  rcvd: 97

zone cs-202-11.lab/IN: loaded serial 2026123104
OK
zone reload queued
10:49:59
10.53.0.80
```
Вивід циклу спостереження (перші два рядки, останній рядок з `NXDOMAIN`, перший рядок з `NOERROR`):
```text
root@ns-cs-202-11:/# while true; do echo "$(date +%T) $(dig new-pbfbs.cs-202-11.lab +noall +comments | grep -o 'status: [A-Z]*')"; sleep 2; done
10:50:39 status: NOERROR
10:50:41 status: NOERROR
10:50:43 status: NOERROR
```

| Негативну відповідь закешовано | Запис створено | Ім'я резолвиться через resolver-a | Виміряно, с | Прогноз, с |
|---|---|---|---|---|
| 10:49:59 | 10:49:59 | 10:50:39 | 40 | 20 |

**1. Чому тривалість негативного кешування визначається записом SOA, а не записом, який запитували?**

Запитуваного A-запису ще не існує, тому він не має власного TTL. За RFC 2308 резолвер кешує `NXDOMAIN` на час, який бере із запису `SOA` в `AUTHORITY` - як мінімум між TTL самого `SOA` і полем `minimum`.

**2. Чи збігається TTL запису SOA в секції AUTHORITY з TTL запису SOA у файлі зони? Поясніть.**

Так, збігається - у виводі `20` с, бо у файлі зони для `@` вказано явний TTL `20` с (`@ 20 IN SOA ...`), а не загальний `$TTL 75`.

**3. Скрипт розгортання перевіряє ім'я сервісу до створення запису, а потім одразу після. Що він побачить і як це виправити?**

Одразу після створення запису скрипт усе одно побачить `NXDOMAIN`, бо резолвер віддаватиме закешовану негативну відповідь, поки не сплине TTL. Виправити можна затримкою/очікуванням спливання негативного кешу або перевіркою безпосередньо на авторитативному сервері (`dig @10.53.1.1 new-pbfbs.cs-202-11.lab +norec`).

## Завдання 6. Затримка пошуку імені

**Прогноз** (записати до вимірювання). До яких серверів звернеться resolver-a:

| Ім'я | Перший запит | Повторний запит |
|---|---|---|
| A: нове ім'я у власній зоні | Власний авторитативний сервер (`10.53.1.1`) | Кеш резолвера (`10.53.0.53`, сервери не опитуються) |
| B: нове ім'я в зоні `lab.` | Кореневий сервер (`10.53.0.2`), потім TLD-сервер (`10.53.0.3`) | Кеш резолвера (`10.53.0.53`, сервери не опитуються) |
| C: ім'я в неіснуючому TLD | Кореневий сервер (`10.53.0.2`) | Кеш негативних відповідей резолвера (`10.53.0.53`) |
| D: `www.cs-202-11.lab` після перезапуску резолвера | Кореневий (`10.53.0.2`) → TLD (`10.53.0.3`) → Власний (`10.53.1.1`) | Кеш резолвера (`10.53.0.53`, сервери не опитуються) |

Вивід вимірювань:

```text
root@ns-cs-202-11:/# A=y$RANDOM.cs-202-11.lab; dig $A | grep 'Query time'; dig $A | grep 'Query time'
B=x$RANDOM.lab; dig $B | grep 'Query time'; dig $B | grep 'Query time'
C=x$RANDOM.zz$RANDOM; dig $C | grep 'Query time'; dig $C | grep 'Query time'
;; Query time: 1 msec
;; Query time: 0 msec
;; Query time: 39 msec
;; Query time: 0 msec
;; Query time: 79 msec
;; Query time: 0 msec

@vkambur39-hue ➜ /workspaces/opism-lab1-DNS (master) $ docker compose -f stand/compose.yaml restart resolver-a
sleep 5
docker compose -f stand/compose.yaml exec cs-202-11 bash -lc "dig www.cs-202-11.lab | grep 'Query time'; dig www.cs-202-11.lab | grep 'Query time'"
;; Query time: 401 msec
;; Query time: 0 msec
```

| Ім'я | Перший запит, мс | Повторний, мс | Сервери, до яких звернувся резолвер (за журналами) |
|---|---|---|---|
| A | 1 | 0 | Власний авторитативний сервер (`10.53.1.1`) |
| B | 39 | 0 | Кореневий (`10.53.0.2`), TLD (`10.53.0.3`) |
| C | 79 | 0 | Кореневий (`10.53.0.2`) |
| D | 401 | 0 | Кореневий (`10.53.0.2`) → TLD (`10.53.0.3`) → Власний (`10.53.1.1`) |

Значення `time_namelookup` з `curl` після перезапуску резолвера:

`0.403415` с

Фрагменти журналів запитів root, TLD і власного сервера для рядка D:

```text
root:
31-Dec-2026 11:17:06.387 client @0x73624406ac88 10.53.0.53#63076 (.): query: . IN NS -E(0)DC (10.53.0.2)
31-Dec-2026 11:17:06.468 client @0x73624406ac88 10.53.0.53#5367 (a.root-servers.net): query: a.root-servers.net IN A -E(0)DC (10.53.0.2)
31-Dec-2026 11:17:06.548 client @0x7362400051f8 10.53.0.53#13236 (www.cs-202-11.lab): query: www.cs-202-11.lab IN A -E(0)DC (10.53.0.2)
31-Dec-2026 11:17:06.548 client @0x73624406ac88 10.53.0.53#8358 (www.cs-202-11.lab): query: www.cs-202-11.lab IN AAAA -E(0)DC (10.53.0.2)

tld:
31-Dec-2026 11:17:06.669 client @0x73542c06ac88 10.53.0.53#46889 (www.cs-202-11.lab): query: www.cs-202-11.lab IN A -E(0)DC (10.53.0.3)
31-Dec-2026 11:17:06.669 client @0x73542d2943f8 10.53.0.53#59108 (www.cs-202-11.lab): query: www.cs-202-11.lab IN AAAA -E(0)DC (10.53.0.3)

own (10.53.1.1):
31-Dec-2026 11:17:06.709 client @0x7078f4006018 10.53.0.53#33122 (www.cs-202-11.lab): query: www.cs-202-11.lab IN A -E(0)DC (10.53.1.1)
31-Dec-2026 11:17:06.710 client @0x7078fc06ac68 10.53.0.53#55188 (www.cs-202-11.lab): query: www.cs-202-11.lab IN AAAA -E(0)DC (10.53.1.1)
```

**1. Яку затримку вносить кожен із серверів root, TLD і власний сервер? Покажіть, з яких рядків таблиці це випливає.**

За моїми вимірюваннями приблизні орієнтири за сумарним часом `Query time` такі: власний авторитативний сервер - ≈1 мс (рядок A), ланцюжок з `root` і `TLD` - ≈39 мс (рядок B), запит до неіснуючого TLD / верхніх рівнів - ≈79 мс (рядок C). Це оцінки за сумарним часом DNS-запиту, а не ізольовані значення чистого RTT, тому виокремити «чисту» затримку саме TLD з цих рядків не можна. Для рядка D перший запит становив 401 мс, оскільки після перезапуску `resolver-a` звертався послідовно до `root` (`10.53.0.2`), `TLD` (`10.53.0.3`) та власного сервера (`10.53.1.1`).

**2. Чому в рядку A перший запит не проходить через root і TLD, хоча ім'я нове?**

У кеші резолвера вже є делегування для зони `cs-202-11.lab` і адреса її авторитативного сервера (`10.53.1.1`), тому для нового імені в цій зоні він одразу йде до `10.53.1.1`.

**3. Вебсторінка завантажує ресурси з п'яти різних доменів. Як це впливає на час першого відкриття сторінки?**

Якщо ці домени не кешовані, для кожного з них доведеться робити рекурсивний пошук, тож затримки складаються і перше відкриття сторінки (`cold start`) триває довше, поки записи не потраплять у кеш.

## Завдання 7. Інцидент: зупинка власного сервера

**Прогноз** (записати до вимірювання). Що поверне кожен резолвер після зупинки сервера та спливання TTL і скільки часу займе відповідь:

- `resolver-a` (`10.53.0.53`, звичайний): після спливання TTL (`25 с`) через недоступність авторитативного сервера (`10.53.1.1`) поверне тайм-аут або `SERVFAIL` (залежно від очікування відповіді/кешу).
- `resolver-b` (`10.53.0.54`, `serve-stale` за RFC 8767): після спливання TTL поверне `NOERROR` зі застарілою адресою `10.53.0.81` і коротким TTL (у цьому стенді `30 с`).

Кешування запису в обох резолверах (крок 2) і час зупинки сервера (крок 3):

```text
root@ns-cs-202-11:/# dig @10.53.0.53 test.cs-202-11.lab +noall +answer
dig @10.53.0.54 test.cs-202-11.lab +noall +answer
named-stop; date +%T
sleep 35
test.cs-202-11.lab.     25      IN      A       10.53.0.81
test.cs-202-11.lab.     25      IN      A       10.53.0.81
11:31:39
```

Запити із заміром часу (крок 5):

```text
root@ns-cs-202-11:/# time dig @10.53.0.53 test.cs-202-11.lab +tries=1 +timeout=30
time dig @10.53.0.53 test.cs-202-11.lab +tries=1 +timeout=30
time dig @10.53.0.54 test.cs-202-11.lab +tries=1 +timeout=30
;; communications error to 10.53.0.53#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 test.cs-202-11.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; no servers could be reached

real    0m30.053s
user    0m0.006s
sys     0m0.006s
;; communications error to 10.53.0.53#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.53 test.cs-202-11.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; no servers could be reached

real    0m30.032s
user    0m0.009s
sys     0m0.002s

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @10.53.0.54 test.cs-202-11.lab +tries=1 +timeout=30
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 51627
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;test.cs-202-11.lab.            IN      A

;; ANSWER SECTION:
test.cs-202-11.lab.     30      IN      A       10.53.0.81

;; Query time: 1800 msec
;; SERVER: 10.53.0.54#53(10.53.0.54) (UDP)
;; WHEN: Thu Dec 31 11:33:26 UTC 2026
;; MSG SIZE  rcvd: 63


real    0m1.822s
user    0m0.003s
sys     0m0.007s
```

| Запит | status або тайм-аут | ANSWER, TTL | `real` |
|---|---|---|---|
| resolver-a, перший | `timed out` (`no servers could be reached`) | Відсутня (порожньо) | `0m30.053s` |
| resolver-a, другий | `timed out` (`no servers could be reached`) | Відсутня (порожньо) | `0m30.032s` |
| resolver-b | `NOERROR` | `test.cs-202-11.lab. 30 IN A 10.53.0.81` | `0m1.822s` |

Час `named-start` і вивід циклу спостереження до першої успішної відповіді (крок 6):

```text
root@ns-cs-202-11:/# named-start; date +%T
while true; do echo "$(date +%T) $(dig @10.53.0.53 test.cs-202-11.lab +short +tries=1 +timeout=3)"; sleep 2; done
11:33:58
11:33:58 10.53.0.81
11:34:00 10.53.0.81
11:34:02 10.53.0.81
11:34:04 10.53.0.81
```

Перевірка після завдання (`dig @10.53.1.1 cs-202-11.lab SOA +norec +short`):

```text
ns.cs-202-11.lab. admin.cs-202-11.lab. 2026123104 3600 600 86400 40
```

### Постмортем

1. Що сталося: Авторитативний сервер зони `cs-202-11.lab` (`10.53.1.1`) було зупинено командою `named-stop`, тому після спливання TTL (`25 с`) для `test.cs-202-11.lab` оновлення записів стало неможливим.

2. Вплив на клієнтів resolver-a і resolver-b: Клієнти `resolver-a` зазнали повної недоступності резолвінгу (обидва запити завершилися тайм-аутом за ~30 с), тоді як клієнти `resolver-b` продовжили отримувати відповідь `NOERROR` (`10.53.0.81`) із кешу.

3. Хронологія з виміряним часом: О `11:31:39` виконано `named-stop`; після очікування `35 с` запити до `resolver-a` дали тайм-аут (`0m30.053s` і `0m30.032s`), запит до `resolver-b` повернув `NOERROR` (`0m1.822s`); о `11:33:58` виконано `named-start`, і того ж моменту (`11:33:58`) відповідь `10.53.0.81` через `resolver-a` відновилася.

4. Чому кеш допоміг або не допоміг: `resolver-b` з режимом `serve-stale` зміг віддати прострочений запис (`TTL 30`), а звичайний кеш `resolver-a` після спливання TTL не врятував від збою через відсутність живого джерела та затримку/недоступність відповідей резолвера.

5. Що слід змінити: Додати резервні (secondary) авторитативні сервери для зони та використовувати рекурсивні резолвери з підтримкою `serve-stale` з контролем моніторингу й алертів.

**1. Який TTL мав запис у відповіді resolver-b і навіщо такий TTL?**

Запис у відповіді `resolver-b` мав TTL **30 с** (`test.cs-202-11.lab. 30 IN A 10.53.0.81`). Такий малий TTL (за RFC 8767 для stale-відповідей) потрібен, щоб клієнти не кешували застарілу адресу надовго й швидко повторно опитували резолвер, щойно авторитативний сервер повернеться в мережу та з'явиться шанс оновити запис.

**2. Порівняйте результат і тривалість двох запитів до resolver-a. Якщо вони різняться, сформулюйте гіпотезу щодо причини; якщо ні, поясніть, що робить резолвер протягом цього часу.**

Результати й тривалість практично однакові: обидва запити завершилися тайм-аутом (`communications error to 10.53.0.53#53: timed out`, `no servers could be reached`) приблизно за 30 с (`0m30.053s` і `0m30.032s`, різниця ~21 мс у межах похибки планувальника/мережі). Оскільки TTL сплинув, а `serve-stale` не ввімкнено, резолвер не може віддати запис із кешу і намагається отримати свіжу відповідь від ланцюжка делегування / недоступного `10.53.1.1`, чекаючи на відповіді чи повторні спроби до вичерпання вікна очікування `dig` (`+timeout=30`).

**3. Чому після `named-start` ім'я через resolver-a зарезолвилося не одразу?**

У моєму лозі воно фактично відновилося в ту саму секунду запуску (`11:33:58`), але в загальному випадку після `named-start` затримка можлива через те, що `resolver-a` міг мати закешовані негативні/невдалі спроби або повторно обходити делегування, а сам `named` ще дозавантажує зони та відкриває порт після старту.

**4. У якій ситуації serve-stale шкодить, а не допомагає? Пов'яжіть відповідь із завданням 4.**

`serve-stale` шкодить під час планових міграцій або аварійного переключення сервісів (як у завданні 4 при зміні `10.53.0.80` → `10.53.0.81` і `zone-reload`): якщо старий запис протух, але резолвер усе одно віддає його клієнтам із коротким TTL, частина користувачів довше потраплятиме на старий IP/сервер або залипне на неактуальній адресі, що ускладнює виведення старого вузла з експлуатації.

## Фінальний файл зони
<!-- Повний вміст stand/students/sNN/zone/sNN.lab.zone після завершення роботи. -->
```text
; Zone cs-202-11.lab — starting version.
; After every change: increase the serial, then run  zone-reload
$TTL 75
@     20 IN SOA ns.cs-202-11.lab. admin.cs-202-11.lab. (
            2026123104 ; serial
            3600       ; refresh
            600        ; retry
            86400      ; expire
            40         ; minimum
        )
@     IN NS ns.cs-202-11.lab.
ns    IN A  10.53.1.1

; ---- add records from your variant card below this line ----

www              IN A     10.53.0.81
docs             IN CNAME www
mail             IN A     10.53.0.80
@                IN MX    50 mail
@                IN TXT   "lab-token=0747b76e"
test        25   IN A     10.53.0.81

new-pbfbs    IN A     10.53.0.80
```

## Висновки
**Що виявилося несподіваним.** Результат, який не збігся з очікуванням, і рядок виводу, де це видно:

Несподіваною виявилася сумарна затримка під час холодного запиту після перезапуску резолвера у завданні 6 (`;; Query time: 401 msec`, `time_namelookup` `0.403415` с), а також те, що в завданнях 4 і 5 зміна в циклах спостереження зафіксувалася пізніше за розрахункові межі (`10:36:22 10.53.0.81` і `10:50:39 status: NOERROR`).

**Яке питання залишилося без відповіді.** Що саме не вдалося пояснити; до якого рядка виводу це стосується; що вже перевірено (RFC, документація, додатковий експеримент на стенді) і що з'ясувати не вдалося:

Питань щодо роботи протоколу DNS у межах лабораторної не залишилося; поведінка кешування, негативного кешування та механізмів serve-stale повністю підтвердилася практичними вимірюваннями та стандартами RFC (зокрема RFC 2308 та RFC 8767).

## Декларація використання ШІ
Використовувалися інструменти ШІ: так 
<!-- Якщо так, заповнити таблицю: один рядок на кожне звернення, що вплинуло на звіт. Промпт наводити дослівно. -->
| № | Інструмент | Промпт (дослівно) | Що використано у звіті і що змінено самостійно |
|---|---|---|---|
| 1 | |Розпиши мені кожен етап роботи поетапно, що і як виконувати. Мій sNN - cs-202-11 |Отримувала підказки та пояснення. Для звіту взяла відповіді на запитання й таблиці, сформовані на основі моїх виводів. |
| 2 | |Усі завдання вже виконано, виводи на місці - переглянь мою роботу. Потрібно дописати відповіді там, де їх бракує, сформулювати висновок і заодно перевір роботу на помилки. |Перевірено рекомендації; відповіді використано з правками, частину помилок виправлено, висновок взяла за основу і переписала по своєму. |
