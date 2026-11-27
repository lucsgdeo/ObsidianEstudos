---
Página do PDF:
  - "44"
---
# 1. Protocolos de comunicação
## 1.1 O que é?
É a maneira da qual os dispositivos se comunicam através da rede.

## 1.2 Tipos de protocolo

- **HTTP:** provavelmente o protocolo mais utilizado do mundo. Com ele, pode ser transmitido: hipertexto, áudio, vídeo, imagens e diversos outros tipos de formato.
- **SMTP:** mecanismo padrão de emails.
- **FTP:** protocolo padrão para transferência de arquivos de dois hosts na mesma rede.
- **SNMP:** protocolo usado para gerenciar dispositivos na rede.
- **DNS:** protocolo usado para traduzir um domínio em um IP acessível.
- **TCP:** protocolo responsável por oferecer uma comunicação confiável entre dispositivos.
- **UDP:** envia todos os dados sem a garantia de que serão recebidos.
- **IP:** principal protocolo nível inter-rede na arquitetura TCP/IP.
- **ICMP:** protocolo usado para diagnóstico, relatório e reporte dos dados transmitidos. 
- **ARP:** protocolo que linka o endereço IP com o endereço MAC.
- **RARP:** protocolo que mapeia um endereço MAC a um endereço IP.

## 1.3 Endereçamento IP
O endereço IP é divido em duas partes: os 6 primeiros números identificam a rede e os 6 últimos identificam o host.

Cada separação do IP é chamada de octeto (**192.168.002.001** -> 4 octetos). É chamado de octetos pois possuem ***8*** bits, indo de ***00000000*** até ***11111111*** (*binário*). Eles alcançam o range de ***0*** até ***255***.

### 1.3.1 Classes de IP
O IP é divido em várias classes indo de A até E, sendo D e E apenas para expansões futuras. 

A classe do IP é definida por qual octeto irá identificar a rede (não o host). 

- **Classe A:** O primeiro octeto identifica a rede e os demais identificam o host.
- **Classe B:** Os dois primeiros octetos identificam a rede e os outros dois identificam o host.
- **Classe C:** Os três primeiros são identificações da *rede* e apenas o último é identificação do *host*.

# 2. Elementos ativos de rede
Quando falamos de elementos ativos de rede, estamos falando sobre componentes que nos ajudam ou fazem com que as redes funcionem

## 2.1 Hub
O Hub não faz filtro, ele recebe e envia dados através de suas portas para todos os hosts conectados.

## 2.2 Switch
O Switch faz o filtro dos dados que são enviados para cada host, o que torna seu uso mais performático e eficaz para redes com vários aparelhos.

## 2.3 Roteador
É a base de toda conexão wireless. É com ele que é feita conexão e retransmissão de dados através de conexões com e sem fio.

## 2.4 Repetidor
Pega os dados e retransmite. Usado principalmente para aumentar o range de uma conexão.

## 2.5 Ponte/Bridge
É um repetidor inteligente. Ele consegue ler os quadros que estão sendo passados por uma conexão.

# 3. Internet, intranet e extranet
Tipos de redes e conexões

## 3.1 Internet
Vários computadores interligados pelo mundo utilizando o mesmo protocolo (TCP/IP).

## 3.2 Intranet
Uma rede interna de uma empresa com dados e acessos que funcionam apenas para aqueles que estão previamente conectados a ela.

## 3.3 Extranet
É uma rede interna que habilita acesso de certos recursos para redes externas, permitindo acesso com base em login ou algum tipo de camada de segurança.

# 4. Redes sem fio
São redes sem fio.

## 4.1 WPAN
Wireless Personal Area Network (**WPAN**) é uma rede pessoal e interna com alcance limitado. Ela é usada principalmente quando se quer estabelecer uma conexão de curta distância. Temos como exemplo o ***bluetooth*** e ***infravermelho***.

### 4.1.1 Bluetooth
Feito principalmente para substituir os cabos. Usado para trocar dados entre dispositivos

### 4.1.2 Infravermelho
Infravermelho. Eu já sei como funciona

## 4.2 WLAN
Conexão sem fio que usa ondas de rádio

### 6.2.1 Rádio
São