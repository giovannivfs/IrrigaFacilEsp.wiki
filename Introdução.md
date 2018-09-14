# Introdução

## ESP8266

O ESP8266 é um chip que revolucionou o movimento maker por seu baixo
custo e rápida disseminação. O que mais chama atenção é que ele possui WiFi
possibilitando a conexão de diversos dispositivos a internet (ou rede local) como
sensores, atuadores e etc.
Comparando diretamente com o Arduino, o ESP8266 tem um poder de processamento
maior, porem há poucas GPIO’s para usar nesta versão. Esta versão, conta apenas com 4
GPIO’s para uso, sendo que dois são para comunicação Serial.

## Sensor de Umidade e Temperatura DHT11

O DHT11 é um sensor de temperatura e umidade que permite fazer leituras de
temperaturas entre 0 a 50 Celsius e umidade entre 20 a 90%.
O elemento sensor de temperatura é um termistor do tipo NTC e o sensor de Umidade é
do tipo HR202, o circuito interno faz a leitura dos sensores e se comunica a um
microcontrolador através de um sinal serial de uma via.
O interessante neste componente é o protocolo usado para transferir dados entre o
MCDU e DHT11, pois as leituras do sensor são enviadas usando apena um único fio de
barramento.