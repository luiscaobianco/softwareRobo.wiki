## **1. Introdução**

Este documento tem como objetivo listar os requisitos para a construção de um robô autônomo com hardware e software livre (open source) aliado ao algoritmo PID (Proporcional Integral Derivado).

## **2. Materiais e componentes necessários**
Uma das principais intenções deste trabalho será a construção do robô de forma que o custo monetário seja reduzido ao máximo, para atingir esse objetivo optou-se pela escolha de sucatas, materiais recicláveis, material usado e quando necessário, será necessário a utilização de parafusos, porcas, arruelas, rodas, motores elétricos, baterias, chapas metálicas, placa arduino mega 2560, raspberry pi model b, monster motor shield,ESP8266, sensor ultrassônico, sensor reflexivo infravermelho, correntes e engrenagens de moto, display lcd 7”.

## **3. Requisitos Funcionais**

**3.1** - 
O Arduino mega 2560 deve acoplar os sensores infravermelho e ultrassônico para que o robô tenha uma performance autônoma seguindo o trajeto determinado para sua locomoção, e acionar frenagem caso algo ou alguém cruze o seu trajeto para evitar que ocorra colisão. 

**3.2** - 
O Monster motor shield deverá transmitir a potência necessária aos motores elétricos que irão tracionar as esteiras, na programação do arduino será implementada os conceitos PWM e PID unindo estes dois recursos para que o funcionamento do robô possa obter os melhores resultados possíveis minimizando os erros em seu funcionamento.

**3.3** - 
O robô irá enviar informações para nuvem, para que isso possa ter um retorno rápido irá utilizar o controlador ESP8266 que tem uma boa capacidade de processamento devido seu processador e memória embutido, as informações que será enviada serão: velocidade do robô, distância de objetos próximos, qual é a cor dos olhos do robô e tensão da bateria. Toda essa comunicação com o mundo exterior será feita através da rede WI-FI, proporcionando uma vasta lista de informações ao operador. Ao mesmo tempo em que é lida uma informação de um sensor por exemplo.

**3.4** - 
Será desenvolvido um aplicativo para monitorar as informações enviadas para nuvem e também para enviar comandos, para alterar a coloração dos olhos e mostrar informações sobre o curso de Sistemas de Informação da Unipar enquanto o robô anda pelas dependências da faculdade, nela será conectado um display LCD de 7” polegadas através da saída de vídeo composto do Raspberry.

















