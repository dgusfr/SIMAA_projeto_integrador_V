# SIMAA-I — Sistema Inteligente de Monitoramento Ambiental e Acústico

Projeto Integrador V — Bacharelado em Engenharia de Computação — UNIVESP

O **SIMAA-I** é um sistema IoT de baixo custo para monitoramento ambiental e acústico em espaços coletivos, como igrejas, auditórios, escolas e centros comunitários. O protótipo coleta dados de temperatura, umidade, qualidade do ar e nível sonoro, envia as medições para a plataforma **ThingsBoard Cloud** via **MQTT** e apresenta os resultados em dashboards web em tempo real.

## Objetivo

Desenvolver um protótipo funcional capaz de coletar, transmitir, armazenar e visualizar dados ambientais e acústicos em tempo real, apoiando a tomada de decisão sobre conforto térmico, qualidade do ar e controle de ruído em ambientes fechados.

## Funcionalidades

- Leitura de temperatura e umidade.
- Monitoramento de qualidade do ar.
- Estimativa de dióxido de carbono equivalente, eCO₂.
- Leitura de compostos orgânicos voláteis, TVOC.
- Índice de qualidade do ar, AQI.
- Medição de nível sonoro em decibéis.
- Envio de telemetria via MQTT.
- Visualização dos dados no ThingsBoard.
- Exportação de dados históricos para análise.

## Arquitetura da solução

```text
Sensores ambientais e acústicos
        ↓
Microcontrolador NodeMCU / ESP
        ↓
Conexão Wi-Fi
        ↓
Protocolo MQTT
        ↓
ThingsBoard Cloud
        ↓
Dashboard web e análise de dados
```

## Componentes utilizados

| Componente | Função | Interface |
|---|---|---|
| NodeMCU ESP8266 / ESP32-C2 | Processamento, Wi-Fi e envio de dados | Wi-Fi / GPIO |
| AHT21 | Temperatura e umidade relativa | I2C |
| ENS160 | eCO₂, TVOC e AQI | I2C |
| MAX9814 | Captação sonora | Analógica / ADC |
| ThingsBoard Cloud | Armazenamento e visualização da telemetria | MQTT |

> Observação: o relatório acadêmico utiliza a arquitetura baseada no NodeMCU ESP8266. O firmware incluído neste repositório está na versão `V1.6A`, adaptada para ESP32-C2, mantendo a lógica de sensores, telemetria e integração MQTT.

## Estrutura do repositório

```text
SIMAA-I/
├── README.md
├── LICENSE
├── .gitignore
├── firmware/
│   ├── PI_V_SIMAA_I_V1.6A.ino
│   └── README.md
├── hardware/
│   └── conexoes.md
├── dashboard/
│   └── thingsboard.md
├── data/
│   ├── README.md
│   └── raw/
│       ├── telemetria_teste_01.xlsx
│       ├── telemetria_teste_02.xlsx
│       ├── telemetria_teste_03.xlsx
│       └── telemetria_teste_04.xlsx
└── docs/
    ├── relatorio/
    │   ├── Relatorio_Final_SIMAAI_ABNT.docx
    │   ├── RelatorioPI-5_original.docx
    │   └── Relatorio_Parcial_PI5.pdf
    ├── video/
    │   └── roteiro_video.md
    └── imagens/
        ├── ambiente_aplicacao_auditorio.jpeg
        ├── dashboard_notebook_thingsboard.jpeg
        ├── teste_decibelimetro_83db.jpeg
        ├── dashboard_mobile_temperatura.jpeg
        ├── prototipo_breadboard_visao_geral.jpeg
        ├── estrutura_fisica_sensor_caixa.jpeg
        ├── sensores_ens160_max9814_close.jpeg
        ├── dashboard_completo_indicadores.jpeg
        ├── dashboard_completo_series_temporais.jpeg
        └── teste_pratico_som_dashboard.jpeg
```

## Dados enviados ao ThingsBoard

O firmware envia um payload JSON com os seguintes campos principais:

| Campo | Descrição |
|---|---|
| `timestamp` | Data e hora da leitura |
| `temperatura` | Temperatura em graus Celsius |
| `umidade` | Umidade relativa do ar |
| `eco2` | Dióxido de carbono equivalente, em ppm |
| `tvoc` | Compostos orgânicos voláteis, em ppb |
| `aqi` | Índice de qualidade do ar |
| `som_max_adc` | Maior valor ADC capturado na janela de leitura |
| `som_min_adc` | Menor valor ADC capturado na janela de leitura |
| `som_vpp` | Tensão pico a pico calculada |
| `som_db` | Nível sonoro estimado em decibéis |

## Como executar o firmware

1. Instale a Arduino IDE.
2. Instale o pacote de placas correspondente ao microcontrolador utilizado.
3. Instale as bibliotecas necessárias:
   - `Adafruit AHTX0`
   - `DFRobot_ENS160`
   - `PubSubClient`
   - `ArduinoJson`
4. Abra o arquivo `firmware/PI_V_SIMAA_I_V1.6A.ino`.
5. Substitua os placeholders de configuração:
   ```cpp
   const char* ssid = "SUA_REDE_WIFI";
   const char* password = "SUA_SENHA_WIFI";
   const char* mqtt_token = "SEU_TOKEN_DO_THINGSBOARD";
   ```
6. Selecione a placa correta na Arduino IDE.
7. Faça o upload para o microcontrolador.
8. Abra o Monitor Serial para acompanhar as leituras e o envio MQTT.

## Segurança

As credenciais de Wi-Fi e o token MQTT foram removidos do firmware incluído neste repositório. Antes de publicar qualquer código no GitHub, confirme que não existem senhas, tokens, chaves de API ou dados sensíveis nos arquivos.

## Integrantes

- Cláudio Bráulio dos Santos
- Diego Gustavo Franco
- Luciana de Paula
- Marcos Luis Gomes
- Matheus Henrique do Valle Cardoso
- Peterson Pereira da Silva Junior
- Reginaldo Aparecido Matioli
- Vinicius Schnoor Faustino dos Santos

## Orientador

Professor Everton Diniz dos Santos.

## Polos

Campinas, Hortolândia, Itatiba, Rio Claro, Socorro, Valinhos e Araras.

## Licença

Este repositório foi organizado para fins acadêmicos no contexto do Projeto Integrador V da UNIVESP.
