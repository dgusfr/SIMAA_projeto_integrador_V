# Firmware

Esta pasta contém o código-fonte do protótipo SIMAA-I.

## Arquivo principal

- `PI_V_SIMAA_I_V1.6A.ino`: firmware responsável por ler os sensores, conectar à rede Wi-Fi, enviar os dados ao ThingsBoard via MQTT e exibir logs no Monitor Serial.

## Configuração obrigatória

Antes de compilar, altere os valores abaixo no arquivo `.ino`:

```cpp
const char* ssid = "SUA_REDE_WIFI";
const char* password = "SUA_SENHA_WIFI";
const char* mqtt_token = "SEU_TOKEN_DO_THINGSBOARD";
```

Nunca publique credenciais reais no GitHub.
