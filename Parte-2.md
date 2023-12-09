## Apresentação

<p align="justify">Na Empresa EHNOS, o proprietário “É o cara” gostou muito do seu trabalho e toda a rede
está funcionando perfeitamente! A empresa cresceu tanto que agora tem FILIAIS! E
NOVAMENTE o proprietário quer contar com você para ampliar a rede!!!
A empresa agora conta com um novo prédio que agora é uma filial! E ele pediu para
você que quer uma nova rede no segundo prédio com novamente 25 computadores.
Ele confia no seu trabalho, e quer comunicação total entre os dois prédios! Ou seja,
você deve colocar todas as duas redes comunicando uma com a outra. Ele é ambicioso e quer
os dois prédios com internet! Compartilhando arquivos! E dois ambientes para reuniões com
roteadores sem fio.
Tome nota:

a) Mais 20 computadores, sendo 1 com serviço de endereços automáticos para esta nova rede, e mais 2 roteadores WiFi.

b) Dos 20 computadores, 15 são computadores e 5 são por Wifi (notebooks).

c) Dos 20 computadores, 15 com IP Classe A, e 5 com WiFi classe B.

d) Realizar os testes de Ping entre todos os novos computadores e descrever os resultados (Resposta ou Tempo Esgotado).

e) Entre em modo simulação, realize os testes de Ping entre todos os novos computadores e descrever os resultados.</p>

## Configuração

<p align="justify">Com base na arquitetura da rede do prédio 1, isto é, com base na parte 1, construímos uma conexão com as redes do prédio 2 por meio de um roteador de ISP (provedor de internet) contratado que configura as rotas de tal forma que as redes dos dois prédios podem se comunicar diretamente. Esse roteador se comunica com os os roteadores principais de cada prédio, um de cada, com cabeamento de fibra óptica, provendo uma conexão ainda mais veloz e estável, além de se comunicar com a rede global.</p>

![Screenshot_20231209_163013](https://github.com/italovin/redes-packet/assets/141502370/dcb9d72c-a22b-4963-b197-4fe8950fe02c)

<p align="justify">Entrando em detalhes ao prédio 2, destacamos três redes, uma de classe A e duas de classe B. A rede 1 de classe A tem um servidor de endereço 11.0.0.2 com serviço de DHCP, para endereçar automaticamente endereços a partir de 11.0.0.3, e uma junção de 15 computadores ligados por um switch. As duas outras redes de classe B, 172.17.0.0 e 172.18.0.0, são redes conectadas por pontos de acesso (access point) ligados ao roteador central do prédio 2. A primeira rede wireless tem SSID "RedeWifi" e senha "passwordwifi" e a segunda SSID "RedeWifi2" e senha "passwordwifi2", com a primeira ligada por 3 laptops e a segunda por 2.
Para a comunicação entre os dois prédios é preciso configurar as rotas estáticas dos roteadores dos dois prédios e do roteador do ISP. Dessa forma:

Para o roteador do prédio 1, mapeamos as redes do prédio 2 e a outra sub-rede do roteador ISP pela interface imediata que se a conecta a esse roteador, que é a 200.0.101.1.

![Screenshot_20231209_164404](https://github.com/italovin/redes-packet/assets/141502370/a433fcb5-6314-4622-b5e9-dbf8c399ea65)

Para o roteador do prédio 2, mapeamos as redes do prédio 1 e a outra sub-rede roteador ISP pela interface imediata que se conecta a esse roteador, que é a 200.0.102.1.

![Screenshot_20231209_164434](https://github.com/italovin/redes-packet/assets/141502370/de5d80b9-caa4-411a-9621-e8d96d684f20)

Já para o roteador do ISP, temos que mapear as redes do prédio 1 e 2 conforme as interfaces imediatas dos roteadores dos prédios, 200.0.101.2 e 200.0.102.2 respectivamente

![Screenshot_20231209_164519](https://github.com/italovin/redes-packet/assets/141502370/90bf5d3c-bba6-43f0-a54a-782fdb2a910a)

</p>

## Testes de Ping

Além dos testes entre a mesma rede de computadores e outras redes do mesmo prédio, precisamos realizar o teste de ping entre as redes do outro prédio, ou seja, do prédio 1 para o 2 e vice-versa.

### Prédio 1 - Computador de classe A

--- Para Prédio 1

- Para A

C:\>ping 10.0.0.3

Pinging 10.0.0.3 with 32 bytes of data:

Reply from 10.0.0.3: bytes=32 time<1ms TTL=128
Reply from 10.0.0.3: bytes=32 time<1ms TTL=128
Reply from 10.0.0.3: bytes=32 time<1ms TTL=128
Reply from 10.0.0.3: bytes=32 time<1ms TTL=128

Ping statistics for 10.0.0.3:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 10.0.0.4

Pinging 10.0.0.4 with 32 bytes of data:

Reply from 10.0.0.4: bytes=32 time<1ms TTL=128
Reply from 10.0.0.4: bytes=32 time<1ms TTL=128
Reply from 10.0.0.4: bytes=32 time<1ms TTL=128
Reply from 10.0.0.4: bytes=32 time<1ms TTL=128

Ping statistics for 10.0.0.4:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 10.0.0.5

Pinging 10.0.0.5 with 32 bytes of data:

Reply from 10.0.0.5: bytes=32 time<1ms TTL=128
Reply from 10.0.0.5: bytes=32 time<1ms TTL=128
Reply from 10.0.0.5: bytes=32 time<1ms TTL=128
Reply from 10.0.0.5: bytes=32 time<1ms TTL=128

Ping statistics for 10.0.0.5:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 10.0.0.6

Pinging 10.0.0.6 with 32 bytes of data:

Reply from 10.0.0.6: bytes=32 time<1ms TTL=128
Reply from 10.0.0.6: bytes=32 time<1ms TTL=128
Reply from 10.0.0.6: bytes=32 time<1ms TTL=128
Reply from 10.0.0.6: bytes=32 time<1ms TTL=128

Ping statistics for 10.0.0.6:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 10.0.0.7

Pinging 10.0.0.7 with 32 bytes of data:

Reply from 10.0.0.7: bytes=32 time<1ms TTL=128
Reply from 10.0.0.7: bytes=32 time<1ms TTL=128
Reply from 10.0.0.7: bytes=32 time<1ms TTL=128
Reply from 10.0.0.7: bytes=32 time<1ms TTL=128

Ping statistics for 10.0.0.7:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 10.0.0.8

Pinging 10.0.0.8 with 32 bytes of data:

Reply from 10.0.0.8: bytes=32 time<1ms TTL=128
Reply from 10.0.0.8: bytes=32 time<1ms TTL=128
Reply from 10.0.0.8: bytes=32 time=9ms TTL=128
Reply from 10.0.0.8: bytes=32 time<1ms TTL=128

Ping statistics for 10.0.0.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 9ms, Average = 2ms

C:\>ping 10.0.0.9

Pinging 10.0.0.9 with 32 bytes of data:

Reply from 10.0.0.9: bytes=32 time<1ms TTL=128
Reply from 10.0.0.9: bytes=32 time=9ms TTL=128
Reply from 10.0.0.9: bytes=32 time<1ms TTL=128
Reply from 10.0.0.9: bytes=32 time<1ms TTL=128

Ping statistics for 10.0.0.9:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 9ms, Average = 2ms

C:\>ping 10.0.0.10

Pinging 10.0.0.10 with 32 bytes of data:

Reply from 10.0.0.10: bytes=32 time<1ms TTL=128
Reply from 10.0.0.10: bytes=32 time=14ms TTL=128
Reply from 10.0.0.10: bytes=32 time<1ms TTL=128
Reply from 10.0.0.10: bytes=32 time<1ms TTL=128

Ping statistics for 10.0.0.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 14ms, Average = 3ms

C:\>ping 10.0.0.11

Pinging 10.0.0.11 with 32 bytes of data:

Reply from 10.0.0.11: bytes=32 time<1ms TTL=128
Reply from 10.0.0.11: bytes=32 time<1ms TTL=128
Reply from 10.0.0.11: bytes=32 time=12ms TTL=128
Reply from 10.0.0.11: bytes=32 time<1ms TTL=128

Ping statistics for 10.0.0.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 12ms, Average = 3ms

- Para B

C:\>ping 172.16.0.2

Pinging 172.16.0.2 with 32 bytes of data:

Reply from 172.16.0.2: bytes=32 time<1ms TTL=127
Reply from 172.16.0.2: bytes=32 time<1ms TTL=127
Reply from 172.16.0.2: bytes=32 time<1ms TTL=127
Reply from 172.16.0.2: bytes=32 time<1ms TTL=127

Ping statistics for 172.16.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

- Para C

C:\>ping 192.168.0.2

Pinging 192.168.0.2 with 32 bytes of data:

Reply from 192.168.0.2: bytes=32 time<1ms TTL=127
Reply from 192.168.0.2: bytes=32 time<1ms TTL=127
Reply from 192.168.0.2: bytes=32 time<1ms TTL=127
Reply from 192.168.0.2: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

--- Para Prédio 2

- Para A

C:\>ping 11.0.0.2

Pinging 11.0.0.2 with 32 bytes of data:

Reply from 11.0.0.2: bytes=32 time<1ms TTL=125
Reply from 11.0.0.2: bytes=32 time=1ms TTL=125
Reply from 11.0.0.2: bytes=32 time<1ms TTL=125
Reply from 11.0.0.2: bytes=32 time<1ms TTL=125

Ping statistics for 11.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms

- Para B

C:\>ping 172.17.0.2

Pinging 172.17.0.2 with 32 bytes of data:

Reply from 172.17.0.2: bytes=32 time=15ms TTL=125
Reply from 172.17.0.2: bytes=32 time=18ms TTL=125
Reply from 172.17.0.2: bytes=32 time=22ms TTL=125
Reply from 172.17.0.2: bytes=32 time=14ms TTL=125

Ping statistics for 172.17.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 14ms, Maximum = 22ms, Average = 17ms

C:\>ping 172.18.0.2

Pinging 172.18.0.2 with 32 bytes of data:

Reply from 172.18.0.2: bytes=32 time=20ms TTL=125
Reply from 172.18.0.2: bytes=32 time=16ms TTL=125
Reply from 172.18.0.2: bytes=32 time=11ms TTL=125
Reply from 172.18.0.2: bytes=32 time=9ms TTL=125

Ping statistics for 172.18.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 9ms, Maximum = 20ms, Average = 14ms

### Prédio 1 - Computador de classe B

--- Para Prédio 1

- Para B

C:\>ping 172.16.0.3

Pinging 172.16.0.3 with 32 bytes of data:

Reply from 172.16.0.3: bytes=32 time<1ms TTL=128
Reply from 172.16.0.3: bytes=32 time<1ms TTL=128
Reply from 172.16.0.3: bytes=32 time<1ms TTL=128
Reply from 172.16.0.3: bytes=32 time<1ms TTL=128

Ping statistics for 172.16.0.3:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 172.16.0.4

Pinging 172.16.0.4 with 32 bytes of data:

Reply from 172.16.0.4: bytes=32 time<1ms TTL=128
Reply from 172.16.0.4: bytes=32 time<1ms TTL=128
Reply from 172.16.0.4: bytes=32 time<1ms TTL=128
Reply from 172.16.0.4: bytes=32 time<1ms TTL=128

Ping statistics for 172.16.0.4:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 172.16.0.5

Pinging 172.16.0.5 with 32 bytes of data:

Reply from 172.16.0.5: bytes=32 time=4ms TTL=128
Reply from 172.16.0.5: bytes=32 time<1ms TTL=128
Reply from 172.16.0.5: bytes=32 time<1ms TTL=128
Reply from 172.16.0.5: bytes=32 time<1ms TTL=128

Ping statistics for 172.16.0.5:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 4ms, Average = 1ms

C:\>ping 172.16.0.6

Pinging 172.16.0.6 with 32 bytes of data:

Reply from 172.16.0.6: bytes=32 time<1ms TTL=128
Reply from 172.16.0.6: bytes=32 time<1ms TTL=128
Reply from 172.16.0.6: bytes=32 time<1ms TTL=128
Reply from 172.16.0.6: bytes=32 time<1ms TTL=128

Ping statistics for 172.16.0.6:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 172.16.0.7

Pinging 172.16.0.7 with 32 bytes of data:

Reply from 172.16.0.7: bytes=32 time<1ms TTL=128
Reply from 172.16.0.7: bytes=32 time<1ms TTL=128
Reply from 172.16.0.7: bytes=32 time<1ms TTL=128
Reply from 172.16.0.7: bytes=32 time<1ms TTL=128

Ping statistics for 172.16.0.7:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 172.16.0.8

Pinging 172.16.0.8 with 32 bytes of data:

Reply from 172.16.0.8: bytes=32 time<1ms TTL=128
Reply from 172.16.0.8: bytes=32 time<1ms TTL=128
Reply from 172.16.0.8: bytes=32 time=15ms TTL=128
Reply from 172.16.0.8: bytes=32 time<1ms TTL=128

Ping statistics for 172.16.0.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 15ms, Average = 3ms

C:\>ping 172.16.0.9

Pinging 172.16.0.9 with 32 bytes of data:

Reply from 172.16.0.9: bytes=32 time<1ms TTL=128
Reply from 172.16.0.9: bytes=32 time<1ms TTL=128
Reply from 172.16.0.9: bytes=32 time<1ms TTL=128
Reply from 172.16.0.9: bytes=32 time<1ms TTL=128

Ping statistics for 172.16.0.9:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 172.16.0.10

Pinging 172.16.0.10 with 32 bytes of data:

Reply from 172.16.0.10: bytes=32 time<1ms TTL=128
Reply from 172.16.0.10: bytes=32 time<1ms TTL=128
Reply from 172.16.0.10: bytes=32 time<1ms TTL=128
Reply from 172.16.0.10: bytes=32 time<1ms TTL=128

Ping statistics for 172.16.0.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 172.16.0.11

Pinging 172.16.0.11 with 32 bytes of data:

Reply from 172.16.0.11: bytes=32 time<1ms TTL=128
Reply from 172.16.0.11: bytes=32 time<1ms TTL=128
Reply from 172.16.0.11: bytes=32 time=10ms TTL=128
Reply from 172.16.0.11: bytes=32 time<1ms TTL=128

Ping statistics for 172.16.0.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 10ms, Average = 2ms

- Para A

C:\>ping 10.0.0.2

Pinging 10.0.0.2 with 32 bytes of data:

Reply from 10.0.0.2: bytes=32 time<1ms TTL=127
Reply from 10.0.0.2: bytes=32 time=1ms TTL=127
Reply from 10.0.0.2: bytes=32 time<1ms TTL=127
Reply from 10.0.0.2: bytes=32 time<1ms TTL=127

Ping statistics for 10.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms

- Para C

C:\>ping 192.168.0.2

Pinging 192.168.0.2 with 32 bytes of data:

Reply from 192.168.0.2: bytes=32 time<1ms TTL=127
Reply from 192.168.0.2: bytes=32 time<1ms TTL=127
Reply from 192.168.0.2: bytes=32 time<1ms TTL=127
Reply from 192.168.0.2: bytes=32 time<1ms TTL=127

Ping statistics for 192.168.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

--- Para Prédio 2

- Para A

C:\>ping 11.0.0.2

Pinging 11.0.0.2 with 32 bytes of data:

Reply from 11.0.0.2: bytes=32 time<1ms TTL=125
Reply from 11.0.0.2: bytes=32 time<1ms TTL=125
Reply from 11.0.0.2: bytes=32 time<1ms TTL=125
Reply from 11.0.0.2: bytes=32 time<1ms TTL=125

Ping statistics for 11.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

- Para B

C:\>ping 172.17.0.2

Pinging 172.17.0.2 with 32 bytes of data:

Reply from 172.17.0.2: bytes=32 time=24ms TTL=125
Reply from 172.17.0.2: bytes=32 time=14ms TTL=125
Reply from 172.17.0.2: bytes=32 time=13ms TTL=125
Reply from 172.17.0.2: bytes=32 time=13ms TTL=125

Ping statistics for 172.17.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 13ms, Maximum = 24ms, Average = 16ms

C:\>ping 172.18.0.2

Pinging 172.18.0.2 with 32 bytes of data:

Reply from 172.18.0.2: bytes=32 time=1ms TTL=125
Reply from 172.18.0.2: bytes=32 time=26ms TTL=125
Reply from 172.18.0.2: bytes=32 time=9ms TTL=125
Reply from 172.18.0.2: bytes=32 time=19ms TTL=125

Ping statistics for 172.18.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 1ms, Maximum = 26ms, Average = 13ms

### Prédio 1 - Computador de classe C

--- Para Prédio 1

- Para C

C:\>ping 192.168.0.3

Pinging 192.168.0.3 with 32 bytes of data:

Reply from 192.168.0.3: bytes=32 time<1ms TTL=128
Reply from 192.168.0.3: bytes=32 time<1ms TTL=128
Reply from 192.168.0.3: bytes=32 time<1ms TTL=128
Reply from 192.168.0.3: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.0.3:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 192.168.0.4

Pinging 192.168.0.4 with 32 bytes of data:

Reply from 192.168.0.4: bytes=32 time=15ms TTL=128
Reply from 192.168.0.4: bytes=32 time<1ms TTL=128
Reply from 192.168.0.4: bytes=32 time<1ms TTL=128
Reply from 192.168.0.4: bytes=32 time=12ms TTL=128

Ping statistics for 192.168.0.4:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 15ms, Average = 6ms

C:\>ping 192.168.0.5

Pinging 192.168.0.5 with 32 bytes of data:

Reply from 192.168.0.5: bytes=32 time<1ms TTL=128
Reply from 192.168.0.5: bytes=32 time=12ms TTL=128
Reply from 192.168.0.5: bytes=32 time<1ms TTL=128
Reply from 192.168.0.5: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.0.5:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 12ms, Average = 3ms

C:\>ping 192.168.0.6

Pinging 192.168.0.6 with 32 bytes of data:

Reply from 192.168.0.6: bytes=32 time<1ms TTL=128
Reply from 192.168.0.6: bytes=32 time<1ms TTL=128
Reply from 192.168.0.6: bytes=32 time<1ms TTL=128
Reply from 192.168.0.6: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.0.6:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

- Para A

C:\>ping 10.0.0.2

Pinging 10.0.0.2 with 32 bytes of data:

Reply from 10.0.0.2: bytes=32 time<1ms TTL=127
Reply from 10.0.0.2: bytes=32 time<1ms TTL=127
Reply from 10.0.0.2: bytes=32 time<1ms TTL=127
Reply from 10.0.0.2: bytes=32 time<1ms TTL=127

Ping statistics for 10.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

- Para B

C:\>ping 172.16.0.2

Pinging 172.16.0.2 with 32 bytes of data:

Reply from 172.16.0.2: bytes=32 time<1ms TTL=127
Reply from 172.16.0.2: bytes=32 time<1ms TTL=127
Reply from 172.16.0.2: bytes=32 time<1ms TTL=127
Reply from 172.16.0.2: bytes=32 time<1ms TTL=127

Ping statistics for 172.16.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

--- Para Prédio 2

- Para A

C:\>ping 11.0.0.2

Pinging 11.0.0.2 with 32 bytes of data:

Reply from 11.0.0.2: bytes=32 time<1ms TTL=125
Reply from 11.0.0.2: bytes=32 time<1ms TTL=125
Reply from 11.0.0.2: bytes=32 time<1ms TTL=125
Reply from 11.0.0.2: bytes=32 time<1ms TTL=125

Ping statistics for 11.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

- Para B

C:\>ping 172.17.0.2

Pinging 172.17.0.2 with 32 bytes of data:

Reply from 172.17.0.2: bytes=32 time=8ms TTL=125
Reply from 172.17.0.2: bytes=32 time=3ms TTL=125
Reply from 172.17.0.2: bytes=32 time=19ms TTL=125
Reply from 172.17.0.2: bytes=32 time=24ms TTL=125

Ping statistics for 172.17.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 3ms, Maximum = 24ms, Average = 13ms

C:\>ping 172.18.0.2

Pinging 172.18.0.2 with 32 bytes of data:

Reply from 172.18.0.2: bytes=32 time=26ms TTL=125
Reply from 172.18.0.2: bytes=32 time=31ms TTL=125
Reply from 172.18.0.2: bytes=32 time=23ms TTL=125
Reply from 172.18.0.2: bytes=32 time=24ms TTL=125

Ping statistics for 172.18.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 23ms, Maximum = 31ms, Average = 26ms

### Prédio 2 - Computador de classe A

--- Para Prédio 2

- Para A

C:\>ping 11.0.0.4

Pinging 11.0.0.4 with 32 bytes of data:

Reply from 11.0.0.4: bytes=32 time<1ms TTL=128
Reply from 11.0.0.4: bytes=32 time<1ms TTL=128
Reply from 11.0.0.4: bytes=32 time=11ms TTL=128
Reply from 11.0.0.4: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.4:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 11ms, Average = 2ms

C:\>ping 11.0.0.5

Pinging 11.0.0.5 with 32 bytes of data:

Reply from 11.0.0.5: bytes=32 time=7ms TTL=128
Reply from 11.0.0.5: bytes=32 time=6ms TTL=128
Reply from 11.0.0.5: bytes=32 time=4ms TTL=128
Reply from 11.0.0.5: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.5:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 7ms, Average = 4ms

C:\>ping 11.0.0.6

Pinging 11.0.0.6 with 32 bytes of data:

Reply from 11.0.0.6: bytes=32 time<1ms TTL=128
Reply from 11.0.0.6: bytes=32 time=1ms TTL=128
Reply from 11.0.0.6: bytes=32 time<1ms TTL=128
Reply from 11.0.0.6: bytes=32 time=1ms TTL=128

Ping statistics for 11.0.0.6:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms

C:\>ping 11.0.0.7

Pinging 11.0.0.7 with 32 bytes of data:

Reply from 11.0.0.7: bytes=32 time<1ms TTL=128
Reply from 11.0.0.7: bytes=32 time=8ms TTL=128
Reply from 11.0.0.7: bytes=32 time<1ms TTL=128
Reply from 11.0.0.7: bytes=32 time=1ms TTL=128

Ping statistics for 11.0.0.7:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 8ms, Average = 2ms

C:\>ping 11.0.0.8

Pinging 11.0.0.8 with 32 bytes of data:

Reply from 11.0.0.8: bytes=32 time<1ms TTL=128
Reply from 11.0.0.8: bytes=32 time<1ms TTL=128
Reply from 11.0.0.8: bytes=32 time<1ms TTL=128
Reply from 11.0.0.8: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.8:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 11.0.0.9

Pinging 11.0.0.9 with 32 bytes of data:

Reply from 11.0.0.9: bytes=32 time=1ms TTL=128
Reply from 11.0.0.9: bytes=32 time<1ms TTL=128
Reply from 11.0.0.9: bytes=32 time<1ms TTL=128
Reply from 11.0.0.9: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.9:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms

C:\>ping 11.0.0.10

Pinging 11.0.0.10 with 32 bytes of data:

Reply from 11.0.0.10: bytes=32 time<1ms TTL=128
Reply from 11.0.0.10: bytes=32 time<1ms TTL=128
Reply from 11.0.0.10: bytes=32 time<1ms TTL=128
Reply from 11.0.0.10: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 11.0.0.11

Pinging 11.0.0.11 with 32 bytes of data:

Reply from 11.0.0.11: bytes=32 time<1ms TTL=128
Reply from 11.0.0.11: bytes=32 time<1ms TTL=128
Reply from 11.0.0.11: bytes=32 time<1ms TTL=128
Reply from 11.0.0.11: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 11.0.0.12

Pinging 11.0.0.12 with 32 bytes of data:

Reply from 11.0.0.12: bytes=32 time<1ms TTL=128
Reply from 11.0.0.12: bytes=32 time<1ms TTL=128
Reply from 11.0.0.12: bytes=32 time<1ms TTL=128
Reply from 11.0.0.12: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.12:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 11.0.0.13

Pinging 11.0.0.13 with 32 bytes of data:

Reply from 11.0.0.13: bytes=32 time<1ms TTL=128
Reply from 11.0.0.13: bytes=32 time<1ms TTL=128
Reply from 11.0.0.13: bytes=32 time<1ms TTL=128
Reply from 11.0.0.13: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.13:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 11.0.0.14

Pinging 11.0.0.14 with 32 bytes of data:

Reply from 11.0.0.14: bytes=32 time<1ms TTL=128
Reply from 11.0.0.14: bytes=32 time<1ms TTL=128
Reply from 11.0.0.14: bytes=32 time<1ms TTL=128
Reply from 11.0.0.14: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.14:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 11.0.0.15

Pinging 11.0.0.15 with 32 bytes of data:

Reply from 11.0.0.15: bytes=32 time<1ms TTL=128
Reply from 11.0.0.15: bytes=32 time<1ms TTL=128
Reply from 11.0.0.15: bytes=32 time<1ms TTL=128
Reply from 11.0.0.15: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.15:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 11.0.0.16

Pinging 11.0.0.16 with 32 bytes of data:

Reply from 11.0.0.16: bytes=32 time<1ms TTL=128
Reply from 11.0.0.16: bytes=32 time<1ms TTL=128
Reply from 11.0.0.16: bytes=32 time<1ms TTL=128
Reply from 11.0.0.16: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.16:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

C:\>ping 11.0.0.17

Pinging 11.0.0.17 with 32 bytes of data:

Reply from 11.0.0.17: bytes=32 time<1ms TTL=128
Reply from 11.0.0.17: bytes=32 time=8ms TTL=128
Reply from 11.0.0.17: bytes=32 time=11ms TTL=128
Reply from 11.0.0.17: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.17:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 11ms, Average = 4ms

C:\>ping 11.0.0.18

Pinging 11.0.0.18 with 32 bytes of data:

Reply from 11.0.0.18: bytes=32 time<1ms TTL=128
Reply from 11.0.0.18: bytes=32 time=1ms TTL=128
Reply from 11.0.0.18: bytes=32 time<1ms TTL=128
Reply from 11.0.0.18: bytes=32 time<1ms TTL=128

Ping statistics for 11.0.0.18:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 1ms, Average = 0ms

- Para B

C:\>ping 172.17.0.2

Pinging 172.17.0.2 with 32 bytes of data:

Reply from 172.17.0.2: bytes=32 time<1ms TTL=127
Reply from 172.17.0.2: bytes=32 time=16ms TTL=127
Reply from 172.17.0.2: bytes=32 time=18ms TTL=127
Reply from 172.17.0.2: bytes=32 time=36ms TTL=127

Ping statistics for 172.17.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 36ms, Average = 17ms

C:\>ping 172.18.0.2

Pinging 172.18.0.2 with 32 bytes of data:

Reply from 172.18.0.2: bytes=32 time=23ms TTL=127
Reply from 172.18.0.2: bytes=32 time=13ms TTL=127
Reply from 172.18.0.2: bytes=32 time=13ms TTL=127
Reply from 172.18.0.2: bytes=32 time=20ms TTL=127

Ping statistics for 172.18.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 13ms, Maximum = 23ms, Average = 17ms

--- Para Prédio 1

- Para A

C:\>ping 10.0.0.2

Pinging 10.0.0.2 with 32 bytes of data:

Reply from 10.0.0.2: bytes=32 time<1ms TTL=125
Reply from 10.0.0.2: bytes=32 time<1ms TTL=125
Reply from 10.0.0.2: bytes=32 time<1ms TTL=125
Reply from 10.0.0.2: bytes=32 time<1ms TTL=125

Ping statistics for 10.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

- Para B

C:\>ping 172.16.0.2

Pinging 172.16.0.2 with 32 bytes of data:

Reply from 172.16.0.2: bytes=32 time<1ms TTL=125
Reply from 172.16.0.2: bytes=32 time<1ms TTL=125
Reply from 172.16.0.2: bytes=32 time<1ms TTL=125
Reply from 172.16.0.2: bytes=32 time<1ms TTL=125

Ping statistics for 172.16.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

- Para C

C:\>ping 192.168.0.2

Pinging 192.168.0.2 with 32 bytes of data:

Reply from 192.168.0.2: bytes=32 time<1ms TTL=125
Reply from 192.168.0.2: bytes=32 time<1ms TTL=125
Reply from 192.168.0.2: bytes=32 time<1ms TTL=125
Reply from 192.168.0.2: bytes=32 time<1ms TTL=125

Ping statistics for 192.168.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms

### Prédio 2 - Computador de classe B

--- Para Prédio 2

- Para B

C:\>ping 172.17.0.3

Pinging 172.17.0.3 with 32 bytes of data:

Reply from 172.17.0.3: bytes=32 time=45ms TTL=128
Reply from 172.17.0.3: bytes=32 time=17ms TTL=128
Reply from 172.17.0.3: bytes=32 time=22ms TTL=128
Reply from 172.17.0.3: bytes=32 time=26ms TTL=128

Ping statistics for 172.17.0.3:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 17ms, Maximum = 45ms, Average = 27ms

C:\>ping 172.17.0.4

Pinging 172.17.0.4 with 32 bytes of data:

Reply from 172.17.0.4: bytes=32 time=46ms TTL=128
Reply from 172.17.0.4: bytes=32 time=16ms TTL=128
Reply from 172.17.0.4: bytes=32 time=28ms TTL=128
Reply from 172.17.0.4: bytes=32 time=24ms TTL=128

Ping statistics for 172.17.0.4:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 16ms, Maximum = 46ms, Average = 28ms

C:\>ping 172.18.0.2

Pinging 172.18.0.2 with 32 bytes of data:

Reply from 172.18.0.2: bytes=32 time=31ms TTL=127
Reply from 172.18.0.2: bytes=32 time=26ms TTL=127
Reply from 172.18.0.2: bytes=32 time=27ms TTL=127
Reply from 172.18.0.2: bytes=32 time=23ms TTL=127

Ping statistics for 172.18.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 23ms, Maximum = 31ms, Average = 26ms

C:\>ping 172.18.0.3

Pinging 172.18.0.3 with 32 bytes of data:

Request timed out.
Reply from 172.18.0.3: bytes=32 time=31ms TTL=127
Reply from 172.18.0.3: bytes=32 time=30ms TTL=127
Reply from 172.18.0.3: bytes=32 time=31ms TTL=127

Ping statistics for 172.18.0.3:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 30ms, Maximum = 31ms, Average = 30ms

- Para A

C:\>ping 11.0.0.2

Pinging 11.0.0.2 with 32 bytes of data:

Reply from 11.0.0.2: bytes=32 time=12ms TTL=127
Reply from 11.0.0.2: bytes=32 time=22ms TTL=127
Reply from 11.0.0.2: bytes=32 time=23ms TTL=127
Reply from 11.0.0.2: bytes=32 time=19ms TTL=127

Ping statistics for 11.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 12ms, Maximum = 23ms, Average = 19ms

--- Para Prédio 1

- Para A

C:\>ping 10.0.0.2

Pinging 10.0.0.2 with 32 bytes of data:

Reply from 10.0.0.2: bytes=32 time=31ms TTL=125
Reply from 10.0.0.2: bytes=32 time=26ms TTL=125
Reply from 10.0.0.2: bytes=32 time=30ms TTL=125
Reply from 10.0.0.2: bytes=32 time=17ms TTL=125

Ping statistics for 10.0.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 17ms, Maximum = 31ms, Average = 26ms

- Para B

C:\>ping 172.16.0.2

Pinging 172.16.0.2 with 32 bytes of data:

Reply from 172.16.0.2: bytes=32 time=19ms TTL=125
Reply from 172.16.0.2: bytes=32 time=8ms TTL=125
Reply from 172.16.0.2: bytes=32 time=16ms TTL=125
Reply from 172.16.0.2: bytes=32 time=23ms TTL=125

Ping statistics for 172.16.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 8ms, Maximum = 23ms, Average = 16ms

- Para C

C:\>ping 192.168.0.2

Pinging 192.168.0.2 with 32 bytes of data:

Reply from 192.168.0.2: bytes=32 time=27ms TTL=125
Reply from 192.168.0.2: bytes=32 time=24ms TTL=125
Reply from 192.168.0.2: bytes=32 time=26ms TTL=125
Reply from 192.168.0.2: bytes=32 time=31ms TTL=125

Ping statistics for 192.168.0.2:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 24ms, Maximum = 31ms, Average = 27ms

## Simulação

Realizando uma pequena simulação de pacotes pelo Packet Tracer.

[Screencast_20231209_165824.webm](https://github.com/italovin/redes-packet/assets/141502370/e829adf2-f9de-4878-a268-74918c6ec44f)
