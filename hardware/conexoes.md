# Conexões de Hardware

## Barramento I2C

| Sensor | Pino do sensor | Pino no microcontrolador |
|---|---|---|
| AHT21 | SDA | GPIO4 / D2 |
| AHT21 | SCL | GPIO5 / D1 |
| ENS160 | SDA | GPIO4 / D2 |
| ENS160 | SCL | GPIO5 / D1 |

## Sensor acústico MAX9814

| Pino MAX9814 | Ligação |
|---|---|
| VCC | 3.3V |
| GND | GND |
| OUT | Entrada ADC |
| GAIN | 3.3V, ganho fixo em 40 dB |

## Observações

- O AHT21 e o ENS160 compartilham o mesmo barramento I2C.
- O MAX9814 utiliza leitura analógica.
- Recomenda-se testar cada sensor individualmente antes da integração completa.
