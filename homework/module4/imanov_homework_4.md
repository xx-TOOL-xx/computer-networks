# Домашнє завдання 4. Інфраструктура та мережі в DevOps

**Виконав:** Іманов Мурад

**Середовище:** ізольований лабораторний хост — Docker-контейнер з Alpine Linux 3.24.4, усередині якого працює власний Docker Engine 29.10.1 (Docker-in-Docker); `iptables v1.8.13 (nf_tables)`, `curl 8.23.0`, образ `nginx` 1.31.10. Так усі команди, зокрема `iptables` і `docker run`, виконано на окремій «машині» з власними мережевими інтерфейсами, маршрутами й правилами firewall. У цьому середовищі я працюю як `root`, тому команди з `sudo` у завданні виконано без `sudo`.

## Завдання 1. Аналіз таблиці маршрутизації

```console
$ ip route
default via 172.17.0.1 dev eth0 
172.17.0.0/16 dev eth0 proto kernel scope link src 172.17.0.2 
172.18.0.0/16 dev docker0 proto kernel scope link src 172.18.0.1 linkdown 
```

- **Default route:** `default via 172.17.0.1 dev eth0`.
- **Default Gateway:** `172.17.0.1`.
- **Мережевий інтерфейс основного трафіку:** `eth0` (адреса хоста на ньому — `172.17.0.2/16`).

**Що означає `default via ...`.** Це маршрут за замовчуванням, тобто маршрут до мережі `0.0.0.0/0`. Ядро обирає для пакета маршрут з найдовшим збігом префікса; якщо адреса призначення не потрапляє в жодну конкретнішу мережу з таблиці, спрацьовує саме `default`. `via 172.17.0.1` означає, що пакет не доставляється адресатові напряму, а передається наступному вузлу (next hop) — шлюзу `172.17.0.1`, який уже знає, куди його переслати далі. `dev eth0` вказує, через який інтерфейс відправити пакет до шлюзу.

Інші два рядки — це мережі, до яких хост підключений безпосередньо, тому `via` в них немає:

- `172.17.0.0/16 dev eth0 proto kernel scope link src 172.17.0.2` — локальна мережа на `eth0`. `proto kernel` означає, що маршрут створило ядро автоматично, коли інтерфейсу призначили адресу; `scope link` — адресати досяжні напряму в межах цього каналу; `src` — адреса, яку хост підставляє як відправника.
- `172.18.0.0/16 dev docker0 ... linkdown` — внутрішній міст Docker на цьому хості. `linkdown` означає, що до мосту ще не підключено жодного контейнера (у завданні 3 вони з'являться саме в цій мережі).

На звичайному ноутбуці маршрут за замовчуванням зазвичай вказує на домашній роутер (наприклад, `default via 192.168.1.1 dev wlan0`); у лабораторному хості шлюзом є віртуальний міст Docker зовнішнього рівня, через який хост виходить в інтернет.

## Завдання 2. Дослідження ланцюгів Firewall

```console
$ iptables -L -n
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         
DOCKER-USER  all  --  0.0.0.0/0            0.0.0.0/0           
DOCKER-FORWARD  all  --  0.0.0.0/0            0.0.0.0/0           

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         

Chain DOCKER (1 references)
target     prot opt source               destination         
DROP       all  --  0.0.0.0/0            0.0.0.0/0           

Chain DOCKER-BRIDGE (1 references)
target     prot opt source               destination         
DOCKER     all  --  0.0.0.0/0            0.0.0.0/0           

Chain DOCKER-CT (1 references)
target     prot opt source               destination         
ACCEPT     all  --  0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED

Chain DOCKER-FORWARD (1 references)
target     prot opt source               destination         
DOCKER-CT  all  --  0.0.0.0/0            0.0.0.0/0           
DOCKER-INTERNAL  all  --  0.0.0.0/0            0.0.0.0/0           
DOCKER-BRIDGE  all  --  0.0.0.0/0            0.0.0.0/0           
ACCEPT     all  --  0.0.0.0/0            0.0.0.0/0           

Chain DOCKER-INTERNAL (1 references)
target     prot opt source               destination         

Chain DOCKER-USER (1 references)
target     prot opt source               destination         
```

1. **Три основні ланцюги таблиці `filter`:** `INPUT`, `FORWARD`, `OUTPUT`. Решта ланцюгів (`DOCKER`, `DOCKER-USER`, `DOCKER-FORWARD` тощо) — це користувацькі ланцюги, які створив Docker Engine; вони не мають власної політики й викликаються з `FORWARD`.
2. **Default Policy ланцюга INPUT:** `ACCEPT` — пакет, який не збігся з жодним правилом ланцюга, приймається. У `INPUT` правил немає, тож хост приймає весь вхідний трафік.
3. **Різниця між INPUT і FORWARD:**
   - `INPUT` обробляє пакети, адресовані **самому хосту** (одній з його IP-адрес): наприклад, SSH-підключення до сервера чи запит до процесу, що слухає порт на хості.
   - `FORWARD` обробляє **транзитні** пакети, які хост лише пересилає далі з одного інтерфейсу на інший, виступаючи маршрутизатором. Саме через `FORWARD` проходить трафік між зовнішньою мережею та контейнерами: для хоста це трафік не до нього, а через нього (з `eth0` на `docker0`). Тому Docker вбудовує свої правила саме в `FORWARD`.
   - Для повноти: `OUTPUT` обробляє пакети, які створює сам хост.

Цікава деталь цієї версії Docker: політика `FORWARD` — `ACCEPT`, але ланцюг `DOCKER` закінчується правилом `DROP` для всього трафіку. Отже, до контейнерів пропускається лише те, що дозволено явно. Після публікації порту в завданні 4 перед цим `DROP` з'явилося правило, яке пропускає лише опублікований порт:

```console
$ iptables -L DOCKER -n
Chain DOCKER (1 references)
target     prot opt source               destination         
ACCEPT     tcp  --  0.0.0.0/0            172.18.0.3           tcp dpt:80
DROP       all  --  0.0.0.0/0            0.0.0.0/0           
```

## Завдання 3. Мережева ізоляція в Docker

```console
$ docker run -d --name test-net nginx
# (рядки завантаження образу nginx пропущено)
Status: Downloaded newer image for nginx:latest
ca6cf81e2459fcf7910b4aadd6d33bb05ba85097f18106189d5fc2a7b81a3d48
```

Повний вивід `docker inspect test-net` займає 222 рядки, нижче — секція `NetworkSettings`:

```console
$ docker inspect test-net
        "NetworkSettings": {
            "SandboxID": "56923fedf4c0c9c4afe454c39642da95262e67956a14f4f16c0217473f805fe1",
            "SandboxKey": "/var/run/docker/netns/56923fedf4c0",
            "Ports": {
                "80/tcp": null
            },
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "DriverOpts": null,
                    "GwPriority": 0,
                    "NetworkID": "7e73312eadc4fcf968d812f017cf13af50448c7f686edd14a867c0946a706536",
                    "EndpointID": "2860a0dbcd4915d3629350ee23b19d3d896196312309e87105b8e82807016142",
                    "Gateway": "172.18.0.1",
                    "IPAddress": "172.18.0.2",
                    "MacAddress": "9e:4f:c3:91:41:95",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "DNSNames": null
                }
            }
        },
```

1. **IPAddress контейнера:** `172.18.0.2` (шлюз — `172.18.0.1`, тобто міст `docker0` хоста; маска `/16`).
2. **Docker network:** `bridge` (ключ у `Networks`; у конфігурації контейнера також `"NetworkMode": "bridge"`). Це стандартна мережа Docker:

```console
$ docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
7e73312eadc4   bridge    bridge    local
b9d45ae06c9d   host      host      local
65349a81f223   none      null      local
```

3. **Чому цей IP недоступний напряму з інтернету:**
   - `172.18.0.2` належить до приватного діапазону `172.16.0.0/12` (RFC 1918). Маршрутизатори в інтернеті такі адреси не маршрутизують, тож пакет з інтернету до `172.18.0.2` просто нікуди не доставити.
   - Ця мережа існує лише всередині одного хоста: це віртуальний міст `docker0` і пара віртуальних інтерфейсів (`veth`), що з'єднує його з окремим **мережевим простором імен** контейнера (`SandboxKey: /var/run/docker/netns/...`). У контейнера власні інтерфейси, маршрути й таблиця ARP, а ззовні про цю мережу знає лише сам хост.
   - Назовні контейнер виходить через NAT хоста: правило `MASQUERADE` для `172.18.0.0/16` у ланцюгу `POSTROUTING` (див. завдання 4) підміняє адресу контейнера на адресу хоста. Зворотні відповіді на його запити повертаються, але нові вхідні з'єднання ззовні до контейнера не дійдуть, поки порт не опубліковано явно. У виводі це видно: `"Ports": {"80/tcp": null}` — порт 80 контейнер оголошує, але на хост він не прокинутий.

## Завдання 4. Port Mapping та NAT на практиці

```console
$ docker run -d -p 8080:80 --name web-server nginx
db3821df303cf2e1cef11ceb8b87fd79bde31cda7edf5aeb06000fb03342432d
```

```console
$ docker ps --format 'table {{.Names}}\t{{.Ports}}'
NAMES        PORTS
web-server   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
test-net     80/tcp
```

**1. Перевірка доступності сервісу:**

```console
$ curl -sI localhost:8080
HTTP/1.1 200 OK
Server: nginx/1.31.10
Date: Sun, 06 Dec 2026 12:44:24 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Thu, 19 Nov 2026 16:56:13 GMT
Connection: keep-alive
ETag: "6aff2a2d-380"
Accept-Ranges: bytes
```

```console
$ curl -s localhost:8080 | head -n 4
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
```

- **Результат curl:** `HTTP/1.1 200 OK` — nginx у контейнері віддав стартову сторінку «Welcome to nginx!».

**2. NAT-правило:**

```console
$ iptables -t nat -L -n
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination         
DOCKER     all  --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL

Chain INPUT (policy ACCEPT)
target     prot opt source               destination         

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         
DOCKER     all  --  0.0.0.0/0           !127.0.0.0/8          ADDRTYPE match dst-type LOCAL

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination         
MASQUERADE  all  --  172.18.0.0/16        0.0.0.0/0           

Chain DOCKER (2 references)
target     prot opt source               destination         
DNAT       tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:8080 to:172.18.0.3:80
```

- **Результат iptables:** `DNAT       tcp  --  0.0.0.0/0            0.0.0.0/0            tcp dpt:8080 to:172.18.0.3:80` у ланцюгу `DOCKER` таблиці `nat`.
- Правило означає: TCP-пакет з будь-якої адреси на порт `8080` хоста отримує нову адресу призначення `172.18.0.3:80` — це IP контейнера `web-server` у мережі `bridge` і порт, на якому слухає nginx.

**3. Як Port Mapping дозволяє зовнішньому клієнту дістатися контейнера.** Щоб перевірити саме зовнішнього клієнта, я запустив окремий контейнер у зовнішній мережі лабораторного хоста (адреса `172.17.0.3`) і звернувся з нього до адреси хоста `172.17.0.2:8080`, порівнявши лічильники пакетів правила до і після запиту:

```console
$ iptables -t nat -L DOCKER -n -v
Chain DOCKER (2 references)
 pkts bytes target     prot opt in     out     source               destination         
    1    60 DNAT       tcp  --  !docker0 *       0.0.0.0/0            0.0.0.0/0            tcp dpt:8080 to:172.18.0.3:80
```

```console
$ wget -S -O /dev/null http://172.17.0.2:8080    # з контейнера-клієнта
client IP: 172.17.0.3
Connecting to 172.17.0.2:8080 (172.17.0.2:8080)
  HTTP/1.1 200 OK
  Server: nginx/1.31.10
```

```console
$ iptables -t nat -L DOCKER -n -v
Chain DOCKER (2 references)
 pkts bytes target     prot opt in     out     source               destination         
    2   120 DNAT       tcp  --  !docker0 *       0.0.0.0/0            0.0.0.0/0            tcp dpt:8080 to:172.18.0.3:80
```

Лічильник правила збільшився на 1 пакет: через таблицю `nat` проходить лише перший пакет нового з'єднання (SYN), а решту пакетів цього з'єднання ядро обробляє за записом у таблиці відстеження з'єднань (conntrack). Шлях запиту:

1. Клієнт надсилає пакет на `172.17.0.2:8080` — адресу хоста, яку він бачить і може маршрутизувати. Про `172.18.0.3` клієнт нічого не знає.
2. На хості пакет потрапляє в ланцюг `PREROUTING` таблиці `nat`. Правило `DOCKER ... ADDRTYPE match dst-type LOCAL` передає в ланцюг `DOCKER` пакети, адресовані самому хосту.
3. Правило `DNAT ... tcp dpt:8080 to:172.18.0.3:80` змінює адресу й порт призначення на `172.18.0.3:80` (це і є Destination NAT). Оскільки адреса тепер не належить хосту, пакет іде не в `INPUT`, а маршрутизується далі — у `FORWARD`.
4. У таблиці `filter` ланцюг `DOCKER` дозволяє `ACCEPT tcp ... 172.18.0.3 tcp dpt:80` (завдання 2), і пакет через міст `docker0` доходить до nginx у контейнері.
5. Відповідь nginx іде у зворотному напрямку, і conntrack автоматично виконує зворотне перетворення: для клієнта відповідь приходить від `172.17.0.2:8080`, тобто від хоста.

Отже, контейнер лишається в ізольованій приватній мережі, а хост працює для нього як маршрутизатор з NAT: відкритий назовні лише один явно опублікований порт, і лише він веде до одного конкретного порту контейнера.

Окремо про запит `curl localhost:8080` з пункту 1: правило в ланцюгу `OUTPUT` має умову `!127.0.0.0/8`, тобто трафік на `localhost` через DNAT не проходить. Такі запити приймає процес `docker-proxy`, який Docker запускає для кожного опублікованого порту і який пересилає з'єднання в контейнер:

```console
$ ss -tlnp | grep 8080
LISTEN 0      4096         0.0.0.0:8080      0.0.0.0:*    users:(("docker-proxy",pid=601,fd=8))
LISTEN 0      4096            [::]:8080         [::]:*    users:(("docker-proxy",pid=609,fd=8))
```

## Завдання 5. Архітектура Kubernetes: Pod vs Service

**1. Чому контейнери одного Pod спілкуються через `localhost`.** Усі контейнери одного Pod-а працюють в одному спільному мережевому просторі імен (network namespace). Його створює і утримує службовий контейнер `pause`, а робочі контейнери Pod-а приєднуються до нього. Тому в них спільні інтерфейс `lo`, одна IP-адреса Pod-а і один набір портів: для контейнерів Pod-а це ніби процеси на одній машині, і `localhost:<порт>` веде до сусіднього контейнера. Звідси й обмеження: два контейнери одного Pod-а не можуть слухати той самий порт.

**2. Навіщо Service (ClusterIP), якщо в кожного Pod-а є IP.** IP Pod-а нестабільний: Pod-и смертні, і при перезапуску, оновленні, масштабуванні чи переїзді на інший вузол новий Pod отримує нову адресу. Крім того, зазвичай працює кілька реплік, і клієнту потрібна одна точка входу до всіх. Service дає:
   - стабільну віртуальну адресу (ClusterIP) і DNS-ім'я (наприклад, `backend.default.svc.cluster.local`), які не змінюються весь час існування Service;
   - вибір Pod-ів за мітками (`selector`): до Service автоматично потрапляють усі здорові Pod-и з потрібними мітками, а актуальний список їхніх адрес зберігається в EndpointSlice;
   - розподіл навантаження між цими Pod-ами.

   Клієнт звертається до імені Service і не залежить від того, які саме Pod-и зараз працюють і які в них адреси.

**3. Роль kube-proxy.** ClusterIP — віртуальна адреса: її не призначено жодному інтерфейсу. Щоб вона працювала, на кожному вузлі кластера працює `kube-proxy`. Він стежить через API-сервер за Service-ами та їхніми EndpointSlice і програмує на вузлі правила ядра (у режимі `iptables`, `ipvs` або `nftables`). Ці правила перехоплюють пакети на `ClusterIP:порт` і виконують DNAT на адресу одного з робочих Pod-ів, обираючи його з розподілом навантаження. Коли Pod-и з'являються чи зникають, `kube-proxy` оновлює правила, тож доступ за стабільною адресою Service зберігається. По суті це той самий механізм DNAT, що й у Docker port mapping із завдання 4, лише розподілений на всі вузли кластера й автоматично синхронізований зі станом кластера.
