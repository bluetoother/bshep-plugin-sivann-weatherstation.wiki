|  Service Name  |  Service ID  |   Char. Name     |  Char. ID  |  Char. Value                                                     |
|----------------|--------------|------------------|------------|------------------------------------------------------------------|
|  **Weather**   |   0xBB80     |  Barometer       |  0xCC11    | id(uint8), flags(uint8), sensorValue(float), units(string)       |
|                |              |  Temperature     |  0xCC07    | id(uint8), flags(uint8), sensorValue(float), units(string)       |
|                |              |  Humidity        |  0xCC08    | id(uint8), flags(uint8), sensorValue(float), units(string)       |
|                |              |  Illuminance     |  0xCC05    | id(uint8), flags(uint8), sensorValue(float), units(string)       |
|                |              |  Illuminance     |  0xCC05    | id(uint8), flags(uint8), sensorValue(float), units(string)       |
|                |              |  Loudness        |  0xCC1A    | id(uint8), flags(uint8), sensorValue(float), units(string)       |
|                |              |  Concentration   |  0xCC1B    | id(uint8), flags(uint8), sensorValue(float), units(string)       |
|                |              |  Weather Conf.   |  0xBB81    | config(boolean)                                                  |
|                |              |  Weather Peri.   |  0xBB82    | period(uint8)                                                    |
|  **DIN**       |   0xBB00     |  Digital Input   |  0xCC00    | id(uint8), flags(uint8), dInState(boolean)                       |
|  **AIN**       |   0xBB10     |  Analogue Input  |  0xCC02    | id(uint8), flags(uint8), aInCurrValue(float), sensorType(string) |
|                |              |  AIN Conf.       |  0xBB11    | config(boolean)                                                  |
|                |              |  AIN Peri.       |  0xBB12    | period(uint8)                                                    |
