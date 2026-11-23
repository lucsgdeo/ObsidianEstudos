# Um pouco sobre DNS
Há uma confusão natural sobre o *protocolo DNS* e a *configuração de DNS* feita no aparelho. Basicamente, DNS é o protocolo usado para **traduzir o domínio em um IP** para que ele possa ser acessível na web.

A configuração de DNS que fazemos no dispositivo é o apontamento para um servidor que vai fazer essa *"tradução"*. 

Por exemplo: eu uso um DNS específico que retira os ads da rede. Configuro ele nos aparelhos e no roteador (o que é redundante). 

O processo é o seguinte: aparelho faz a requisição -> requisição é enviada para o servidor DNS configurado -> ele faz a tradução do domínio -> retorna o conteúdo para o aparelho que fez a requisição;

# Como funciona o PI Hole
Basicamente, o PI Hole vai configurar um domínio do servidor que funcionará apenas na rede. Ele cria esse domínio para que o servidor possa ser acessado mais facilmente, porém este não é o único intuito!

O PI Hole também funciona no protocolo DNS, traduzindo sites para o host, mas ele também possui filtros de rede, ou seja, ele pode bloquear ips/domínios indesejados. Isso é interessante, pois é com base nesse serviço que ele consegue fazer o filtro do conteúdo na rede, podendo bloquear ADS ou sites indesejados.