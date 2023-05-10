Para configurar o ESP8266 no Arduino IDE e acender o LED do próprio ESP8266, siga os seguintes passos:

Abra o Arduino IDE e vá em "Arquivo" > "Preferências". No campo "URLs adicionais para Gerenciadores de Placas", adicione a seguinte URL: http://arduino.esp8266.com/stable/package_esp8266com_index.json

Vá em "Ferramentas" > "Placa" > "Gerenciador de Placas". Na barra de pesquisa, digite "ESP8266" e instale o pacote "esp8266 by ESP8266 Community".

Selecione a placa "Generic ESP8266 Module" em "Ferramentas" > "Placa".

Conecte o ESP8266 ao computador via cabo USB.

Abra o exemplo "Blink" em "Arquivo" > "Exemplos" > "01.Basics" > "Blink".

Altere a constante LED_BUILTIN para GPIO2. Por padrão, o LED_BUILTIN é definido como o pino do LED no Arduino UNO, que não existe no ESP8266. O GPIO2 é o pino do LED no ESP8266. O código final deve ser assim: