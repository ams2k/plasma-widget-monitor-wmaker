# Monitor WMaker (KDE Plasma 6)

Widget de monitoramento do Clima, CPU (uso e temperatura, Memória, Diso, Rede,
ao estilo do Window Maker

### Crie uma conta no fornecedor do clima para obter uma KEY agratuíta.

 Permite 500 consultas diárias gratuítas.

 https://www.worldweatheronline.com/weather-api/signup/

 Se fizer alterações, compactar pastas, estando dentro da pasta monitor-wmaker,
 para recriar o arquivo monitor-wmaker.plasmoid

 zip -r ../monitor-wmaker.plasmoid metadata.json contents


Escrito em QML: **não precisa compilar**. Basta empacotar ou instalar a pasta.

## Dependências (BigLinux / Arch)
    sudo pacman -S --needed plasma-workspace libksysguard ksystemstats kirigami kcmutils \ 
    kpackage qt6-declarative breeze-icons zip
    
Opcional, para testar em janela com plasmoidviewer:
    sudo pacman -S --needed plasma-sdk

## Estrutura
    metadata.json                   identificação do widget
    contents/ui/main.qml            sensores, clima e interface
    contents/ui/Meter.qml           barra de memória e disco
    contents/ui/configGeneral.qml   tela de configurações
    contents/config/main.xml        valores padrão
    contents/config/config.qml      abas da configuração

## Comandos (dentro desta pasta)
Testar:     plasmoidviewer -a .  
Instalar:   kpackagetool6 -t Plasma/Applet -i .  
Atualizar:  kpackagetool6 -t Plasma/Applet -u .  
Recarregar: systemctl --user restart plasma-plasmashell  
Remover:    kpackagetool6 -t Plasma/Applet -r org.biglinux.monitorwmaker  
Empacotar:  zip -r ../monitor-wmaker.plasmoid metadata.json contents  

## Outras Informações


**1) Para instalar o widtget, digite:**

kpackagetool6 -t Plasma/Applet -i monitor-wmaker.plasmoid

Depois, entre no modo de edição da tela, adicionar Widtgets e
arraste o widget "Monitor WMaker" para a posição desejada
na tela.

Botão direito sobre o widget para editar.

**2) Atualizar para nova versão**

kpackagetool6 -t Plasma/Applet -u monitor-wmaker.plasmoid

systemctl --user restart plasma-plasmashell

**3) Compilação**

O código-fonte está em monitor-wmaker-fonte.zip, com um README.md. 
O widget é feito em QML, então não precisa compilar: o Plasma interpreta o código ao carregar.

**3.1) Instale as dependências**

sudo pacman -S --needed plasma-workspace libksysguard ksystemstats kirigami kcmutils kpackage qt6-declarative breeze-icons zip unzip

**3.2) Extraia e instale**

unzip monitor-wmaker-fonte.zip
cd monitor-wmaker
kpackagetool6 -t Plasma/Applet -i .

Se você já instalou a versão anterior, use -u no lugar de -i e recarregue o Plasma:

systemctl --user restart plasma-plasmashell

**3.3) Para testar alterações em uma janela (opcional)**

sudo pacman -S --needed plasma-sdk
plasmoidviewer -a .

**3.4) Para gerar o pacote .plasmoid**

zip -r ../monitor-wmaker.plasmoid metadata.json contents

A maior parte do que você talvez queira mudar (cores, tamanhos, sensores e intervalos de atualização) 
está em contents/ui/main.qml. 

A aparência das barras de memória e disco fica em contents/ui/Meter.qml.

