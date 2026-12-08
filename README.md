# RPM Bluetooth Control PRO — V1.0 experimental

Aplicativo Android nativo para controle local BLE GATT do próprio aparelho. Interface em português, 9 modos digitais aproximados, intensidade relativa 0–9, 9 modos nativos alternativos, timer, preferências e parada. Sem internet e sem broadcast.

Protocolo experimental AAA0/AAA1: https://buttplug.io/stpihkal/protocols/muse/. O modelo XKD2Y não foi testado. O LS Controller pode usar outro protocolo por anúncios Bluetooth; nesses casos este app não funcionará. A intensidade física não é medida. Os padrões digitais são aproximações, não os originais. Modos nativos não oferecem controle de potência independente. Se a conexão cair, a parada por Bluetooth não é garantida. Testar somente seu dispositivo, fora do corpo, com botão físico acessível e consentimento de qualquer usuário. Não é dispositivo de segurança.

Compilação GitHub Actions: JDK 17, Gradle 8.7, Android SDK 35. APK debug na aba Actions e, se a publicação funcionar, em Releases. Não validado em hardware.

## Versão 1.2
Busca passiva em quatro etapas (desligado, ligado, desligado, ligado), atualização de RSSI durante a busca, candidatos repetidos, lista recolhível e código do produto salvo apenas no telefone. Endereços BLE podem mudar; a comparação não comprova propriedade. A conexão de diagnóstico exige confirmação explícita; não há transmissão de comandos por anúncios. O controle GATT anterior permanece experimental. Nenhum comando de motor é enviado ao desconectar após diagnóstico inativo.

## Versão 1.3
A versão exibida no cabeçalho e rodapé é gerada pelo Gradle (BuildConfig.VERSION_NAME e VERSION_CODE). O nome do APK e da release deriva do manifesto compilado. O código de vinculação numérico continua sendo somente referência local; o painel diferencia cadastro e conexão GATT. Nenhuma nova compatibilidade de protocolo foi comprovada.
