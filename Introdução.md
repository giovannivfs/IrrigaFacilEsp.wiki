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

## Higrometro

Um higrômetro, é um instrumento que serve para medir a umidade presente nos gases,
mais especificamente na atmosfera. É utilizado principalmente em estudos do clima,
mas também em locais fechados onde a presença de umidade excessiva ou abaixo do
normal poderia causar danos, por exemplo em peças de museus, documentos de
bibliotecas e elementos de laboratórios.
Os higrômetros são compostos, em sua maioria, de substâncias com capacidade de
absorver a umidade atmosférica. Entre elas estão o cabelo humano e sais de lítio.
Outra maneira de medir a umidade relativa é calcular a velocidade de evaporação da
água (psicrômetro). Para isso, dois termômetros idênticos são expostos ao ar: um traz o
bulbo descoberto; outro tem o bulbo coberto por gaze umedecida. A temperatura do
segundo termômetro é, pelo arranjo, inferior à do primeiro, porque a água evaporada da
gaze arrefece o bulbo. Quanto menor a umidade do ar, tanto maior é o arrefecimento da
gaze. A partir da diferença de leitura entre os dois termômetros, e com a ajuda de uma
tabela, pode ser encontrado o valor da umidade relativa.