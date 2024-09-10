# Documentação

## O espaço físico

<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O Laboratório de Automação Industrial (Labai) do IFSC Câmpus Itajaí foi o espaço físico escolhido para a execução do projeto de extensão. O Labai está localizado no 3° andar do bloco 3.</p>

<p align="center">Figura 1: instalação da infraestrutura de canaletas pelos participantes do projeto no Laboratório de Automação Industrial.</p>

![Laboratório de Automação Industrial](https://github.com/sergiopetrovcic/IFSC_PJ326-2023/blob/main/Images/IMG_20231205_190208818.jpg)

<p align="center">Fonte: autor.</p>

## Pontos monitorados

### Janelas

<p align="justify">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O Labai possui um total de 11 janelas, sendo 7 janelas basculantes para o lado externo da edificação e 4 janelas basculantes para a área interna da edificação.</p>

(foto das janelas externas)
(foto das janelas internas)

### Porta

O Labai possui apenas uma porta.

### Circuitos de iluminação

O Labai possui 2 circuitos de iluminação, cada um possui 3 luminárias com 2 lâmpadas. Cada circuito é comandado por um interruptor simples.

(foto das lunminárias)
(foto dos interrruptores)

### Projetor multimídia

O Labai possui 1 projetor multimídia localizado no teto da sala.

(foto do projetor multimídia)

### Aparelho de ar condicionado

O Labai possui 1 aparelho de ar condicionado.

(foto do aparelho de ar condicionado)

### Conputadores

O Labai possui 9 computadores tipo desktop, sendo 1 computador para o professor e 8 computadores para os alunos.

(foto dos computadores)

## Sensores utilizados

### Sensor magnético

(foto do sensor magnético instalado na janela)

### Sensor de tensão

(foto do sensor de tensão instalado)

### Sensor de corrente

(foto do sensor de corrente instalado)

### Serviço do Windows

(foto do serviço do windows)

## Controlador utilizado

(foto do esp32)

### Esquema de ligação

(foto do esquema de ligação)

### Código

(link para o código)

#### Atualização do status dos itens

A atualização do status dos itens é feita através do envio das informações para uma página PHP. Por questões de segurança, o endereço será propositalmente omitido, chamado apenas de update.php. Apenas a coluna _time_ é atualizada na tabela **sismef**. qqAs informações são enviadas através de três vetores de variáveis: location[], type[] e tag[]. Portanto, vários itens podem ser atualizados simultaneamente, bastando concatenar as informações no endereço.

Para _location_=Labai, são aceitos os seguintes valores de tag:
* _type_=ArCondicionado: AR01;
* _type_=Computador: PC00 a PC08;
* _type_=Janela: JN01 a JN11;
* _type_=Luminaria: LM01 e LM02;
* _type_=Porta: PT01;
* _type_=Projetor: PR01.

Para detecção das luzes acesas:
if(voltage1 > 180) { url = AddString(url, "&location[]=Labai&type[]=Luminaria&tag[]=LM01"); }

Para detecção de janela aberta:
if(estadoJanelaUm == LOW) { url = AddString(url, "&location[]=Labai&type[]=Janela&tag[]=JN01"); }

Ex: https://<domínio>/update.php?location[]=Labai&type[]=Computador&tag[]=PC01&location[]=Labai&type[]=ArCondicionado&tag[]=AR01

## Banco de dados

### Banco de dados MySQL

(foto das tabelas)
(link para os códigos de criação das tabelas)

### Códigos PHP para acesso ao banco de dados

(link para os códigos PHP)

## Instalação do sistema

### Cabos utilizados

(foto do cabo utilizado)

### Infraestrutura de canaletas

(foto das canaletas)

### Caixa utilizada

(foto externa da caixa de passagem)

(foto interna da caixa de passagem)