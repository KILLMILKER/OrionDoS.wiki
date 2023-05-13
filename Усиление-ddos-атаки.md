> Примечание: Этим методам нужны отдельные VDS сервера!


***

> Атака с усилением отражения — это метод, который позволяет злоумышленникам как увеличить объем вредоносного трафика, который они могут генерировать, так и скрыть источники трафика атаки. 
>> Этот тип распределенной атаки типа «отказ в обслуживании» (DDoS) подавляет цель, вызывая нарушение работы или отключение систем и служб.

***
# IP-Спуфинг
**Wiki**: https://en.wikipedia.org/wiki/IP_address_spoofing<br>
**Checker**:https://github.com/KILLMILKER/Checker.git

***
# Scanning
```console
apt install zmap

zmap -p53 --output-filter='sport=53' -Mudp --probe-args=file:dns.pkt -f "saddr udp_pkt_size" -o dns.txt
```
Полная документация в [репозитории](https://github.com/Phenomite/AMP-Research)

