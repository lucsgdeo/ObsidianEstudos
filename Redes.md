---
Página do PDF:
  - "35"
---
# Protocolos de comunicação
## O que é?
É a maneira da qual os dispositivos se comunicam através da rede.

## Tipos de protocolo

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

## Endereçamento IP
O endereço IP é divido em duas partes: os 6 primeiros números identificam a rede e os 6 últimos identificam o host.

Cada separação do IP é chamada de octeto (**192.168.002.001** -> 4 octetos). É chamado de octetos pois possuem ***8*** bits, indo de ***00000000*** até ***11111111*** (*binário*). Eles alcançam o range de ***0*** até ***255***.

### Classes de IP
O IP é divido em várias classes indo de A até E, sendo D e E apenas para expansões futuras. 

A classe do IP é definida por qual octeto irá identificar a rede (não o host). 

- **Classe A:** O primeiro octeto identifica a rede e os demais identificam o host.
- **Classe B:** Os dois primeiros octetos identificam a rede e os outros dois identificam o host.
- **Classe C:** Os três primeiros são identificações da *rede* e apenas o último é identificação do *host*.

# Outras notas
## Um pouco sobre DNS
Há uma confusão natural sobre o *protocolo DNS* e a *configuração de DNS* feita no aparelho. Basicamente, DNS é o protocolo usado para **traduzir o domínio em um IP** para que ele possa ser acessível na web.

A configuração de DNS que fazemos no dispositivo é o apontamento para um servidor que vai fazer essa *"tradução"*. 

Por exemplo: eu uso um DNS específico que retira os ads da rede. Configuro ele nos aparelhos e no roteador (o que é redundante). 

O processo é o seguinte: aparelho faz a requisição -> requisição é enviada para o servidor DNS configurado -> ele faz a tradução do domínio -> retorna o conteúdo para o aparelho que fez a requisição;

## Como funciona o PI Hole
Basicamente, o PI Hole vai configurar um domínio do servidor que funcionará apenas na rede. Ele cria esse domínio para que o servidor possa ser acessado mais facilmente, porém este não é o único intuito!

O PI Hole também funciona no protocolo DNS, traduzindo sites para o host, mas ele também possui filtros de rede, ou seja, ele pode bloquear ips/domínios indesejados. Isso é interessante, pois é com base nesse serviço que ele consegue fazer o filtro do conteúdo na rede, podendo bloquear ADS ou sites indesejados.