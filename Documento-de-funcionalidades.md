# Documento de Funcionalidades

## Requisito 1 - Comunicação entre Celular e placa Arduíno.
  O celular devera se conectar a placa de Arduíno através de rede Wifi conectada a placa, para assim poder efetuar as funções.

## Funcionalidade 1 - Requisito 1
* Sendo um usuário conectado à rede do Arduíno posso Acessar o sistema via Web ou App para Utilizar o Equipamento;

**Cenário 1. Conectado com Sucesso**
Dado que o Celular está conectado ao Arduíno e o estado do sistema consta como conectado, quando atuo conectando à rede do equipamento      então o sistema emite uma mensagem de "conectado", e o equipamento conecta - se ao celular.

**Cenário 2 - Falha na Conexão**
Dado que o equipamento não está conectado a rede quando executo qualquer função do equipamento então o sistema transmite uma mensagem para o equipamento e o equipamento retorna uma mensagem que não foi possível encontrar o equipamento na rede ou mostra uma mensagem de que o equipamento não respondeu.

## Requisito 2 - Enviar Comandos para Equipamentos
Os comandos serão disparados através de app no celular ou via Web para ligar e desligar.

## Funcionalidade 2 - Requisito 2
* Sendo um usuário conectado ao equipamento posso enviar comandos através de botões para utilizar as funções do equipamento.

***Cenário 2 - Atuar com Sucesso***
Dado no momento de ligar o equipamento e o estado do equipamento encontra-se desligado no sistema quando ligo o equipamento através de um botão então o sistema transmite o comando para o equipamento e o equipamento liga ao receber os comandos.