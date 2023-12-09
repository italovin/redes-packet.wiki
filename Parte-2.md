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

<p align="justify">Entrando em detalhes ao prédio 2, destacamos três redes, uma de classe A e duas de classe B. A rede 1 de classe A tem um servidor de endereço 11.0.0.2 com serviço de DHCP, para endereçar automaticamente endereços a partir de 11.0.0.3, e uma junção de 15 computadores ligados por um switch. As duas outras redes de classe B, 172.17.0.0 e 172.18.0.0, são redes conectadas por pontos de acesso (access point) ligados ao roteador central do prédio 2. A primeira rede wireless tem SSID "RedeWifi" e senha "passwordwifi" e a segunda SSID "RedeWifi2" e senha "passwordwifi2".</p>