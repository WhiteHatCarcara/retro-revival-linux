### 1. `README.md`

```markdown
# RetroBox (MXQ H54 / Allwinner H3) — LibreELEC & Armbian

Documentação do processo de transformação de uma TV Box **RetroBox
(placa MXQ H54, SoC Allwinner H3)** em um dispositivo de mídia e mini
computador Linux funcional utilizando **LibreELEC** e **Armbian**,
executados **100% via cartão SD externo** para manter a memória interna
original intacta.

---

## Minha História com o Projeto

Este aparelho começou como uma **RetroBox** cheia de jogos em Android,
mas acabou ficando inutilizado por conta da realocação do dispositivo de
memória (Pendrive). Em vez de encostá-lo ou descartá-lo, decidi dar uma
segunda vida ao hardware e transformá-lo em um **mini PC Linux**
dedicado principalmente ao **YouTube e reprodução de mídia**.

Durante o processo de adaptação, esbarrei na falha do chip Wi-Fi
interno (**SDIO/XR819**), o que impediu o uso normal da rede sem fio
nativa e me forçou a buscar soluções práticas — como recorrer ao
**cabo de rede / repetidor** e realizar **ajustes no sistema** para
contornar a limitação e manter o dispositivo estável no dia a dia.

---

## 📌 Introdução

Este projeto documenta os testes, cuidados de segurança, identificação
de hardware e passos de instalação para reaproveitar a RetroBox
(carcaça clássica estilo MXQ Pro) como:

- **Central de mídia** com **LibreELEC** (Kodi);
- **Ambiente Linux / mini PC leve ou servidor doméstico** com
  **Armbian** (Debian/Ubuntu).

Todo o processo prioriza o **boot externo via cartão microSD**,
evitando modificações permanentes ou risco de perda do sistema
original gravado na memória interna.

---

## 🛠️ Especificações de Hardware Identificadas

| Componente | Especificação / Observação |
| :--- | :--- |
| **Modelo / Carcaça** | RetroBox (carcaça estilo MXQ Pro) |
| **Placa-mãe** | MXQ H54 |
| **SoC (Processador)** | Allwinner H3 |
| **Wi-Fi** | XR819 *(ver alertas abaixo)* |
| **Portas USB** | 4× portas USB |
| **Armazenamento** | Slot para cartão SD/MMC |
| **Vídeo / Áudio** | HDMI (HD), AV e SPDIF |
| **Rede cabeada** | Ethernet (RJ45) |
| **Alimentação** | Entrada 5V |
| **Controle físico** | Botão traseiro + reset na AV |

**Nota de manutenção:** a inspeção visual, as fotos da placa, os
testes das portas USB e a limpeza/troca da pasta térmica foram
registrados no log do projeto.

![Especificação das portas da RetroBox](https://i.imgur.com/f58Rg4l.jpg)

---

## ⚠️ Alertas Importantes: Boot e Risco na Memória Interna

- **NÃO grave imagens diretamente na memória interna (NAND/eMMC):**
  carcaças idênticas do tipo MXQ podem conter placas e SoCs diferentes
  (Rockchip RK3228A/RK3229/RK3318/RK3328, Amlogic S905W/S905X ou
  Allwinner H3/H616). Gravar a imagem errada na memória interna pode
  inutilizar (*brick*) o aparelho.
- **Execute sempre pelo cartão SD:** o boot externo mantém o sistema
  original da RetroBox 100% preservado.
- **Compatibilidade do chip Wi-Fi XR819:**
  - No **LibreELEC**, o chip XR819 apresenta desafios de compatibilidade
    — recomenda-se o uso de **cabo Ethernet**.
  - No **Armbian**, o Wi-Fi pode exigir ajustes manuais de driver; para
    maior estabilidade inicial, utilize **Ethernet** durante a
    configuração.
- **Confiabilidade do cartão SD:** falhas de inicialização são comuns
  com cartões defeituosos ou lentos. Se o boot falhar, teste outro
  cartão microSD de boa qualidade antes de assumir problema no
  hardware.

---

## 🚀 Passos para Boot Externo via Cartão SD

### 1. Pré-requisitos

- Cartão **microSD** de boa qualidade (mínimo de **4 GB a 8 GB**
  recomendado);
- Computador com leitor de cartão SD;
- Utilitário de gravação: **Rufus**, **Balena Etcher**, **Raspberry Pi
  Imager** ou **Win32 Disk Imager**;
- Cabo **HDMI**, cabo **Ethernet** (recomendado para o primeiro boot) e
  teclado USB.

### 2. Gravação da Imagem

1. Baixe a imagem estável compatível com o SoC **Allwinner H3**:
   - **Armbian:** versão Minimal (linha de comando) ou com interface
     gráfica leve (ex.: XFCE, i3WM ou IceWM);
   - **LibreELEC:** versão compatível com Allwinner H3 para uso como
     central de mídia (Kodi).
2. Abra o gravador de imagem (**Balena Etcher**, **Rufus**, **Raspberry
   Pi Imager** ou **Win32 Disk Imager**).
3. Selecione a imagem baixada (`.img` ou `.img.xz`) e o cartão microSD
   correto.
4. Inicie a gravação e aguarde a verificação ser concluída com
   segurança.

![Gravação da imagem Armbian no Rufus](https://i.imgur.com/LRtyQIU.jpg)

### 3. Inicialização Externa na RetroBox

1. Desconecte a fonte de energia **5V** da RetroBox.
2. Insira o cartão microSD gravado no slot **SD/MMC**.
3. Caso o aparelho não inicie automaticamente pelo cartão:
   - Mantenha pressionado o **botão físico adaptado na traseira** (ou o
     botão de **reset** dentro da porta AV, com um palito);
   - Reconecte a fonte **5V**;
   - Continue segurando por cerca de **5 a 10 segundos** e solte.
4. Aguarde o primeiro carregamento via HDMI (o primeiro boot pode levar
   alguns minutos para expandir partições).

---

## 💻 Comandos Utilizados no Armbian

Após o primeiro login no terminal (definindo senha `root`, criação de
usuário e fuso horário):

### 1. Atualização do Sistema

```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Configuração de Idioma (Locale `pt_BR.UTF-8`)

```bash
sudo locale-gen pt_BR.UTF-8
sudo update-locale LANG=pt_BR.UTF-8
```

### 3. Configurações e Ajustes Gerais do Armbian

Use a ferramenta oficial para ajustar fuso horário, rede, SSH, Wi-Fi e
otimizações do sistema:

```bash
sudo armbian-config
```

### 4. Comandos Úteis de Diagnóstico

```bash
# Verificar dispositivos USB conectados
lsusb

# Verificar interfaces de rede e endereço IP
ip a

# Verificar espaço em disco (cartão SD)
df -h

# Verificar uso de memória RAM
free -h
```

---

## 📖 Guia de Uso

### Alternando entre Sistemas

- **Para usar o Armbian ou LibreELEC:** desligue a fonte 5V, insira o
  cartão microSD correspondente e ligue novamente.
- **Para voltar ao sistema original:** desligue a fonte 5V, remova o
  cartão microSD e ligue normalmente.

### Recomendações por Cenário de Uso

- **Central de mídia:** **LibreELEC** (Kodi) conectado via HDMI e
  Ethernet.
- **Mini PC leve:** **Armbian** com interface leve (**XFCE**, **i3WM**
  ou **IceWM**).
- **Servidor doméstico (Pi-hole, NAS, monitoramento etc.):** **Armbian
  Minimal** (sem interface gráfica).
- **Jogos retrô (alternativa):** **EmuELEC** ou **Batocera**,
  validando previamente a imagem compatível com o chip Allwinner H3.

### Boas Práticas

- Evite desligar a RetroBox direto da tomada durante o uso do Armbian
  ou LibreELEC; sempre utilize o comando de desligamento
  (`sudo poweroff`) ou o menu do sistema para evitar corrupção do
  cartão SD.
- Mantenha a ventilação livre e acompanhe o aquecimento do
  dissipador.

---

## 📂 Documentação de Apoio

- **Log do Projeto:** *Log do Projeto - Hardware, Testes USB, Fotos e
  Instalação (LibreELEC e Armbian)*

---

## 📺 Central Multimídia para TV LCD (Armbian + Falkon + VLC)

### Descrição Técnica

Além do uso com LibreELEC (Kodi), a **RetroBox (MXQ H54 / Allwinner
H3)** foi transformada em uma **central multimídia leve para TV LCD**
rodando **Armbian** a partir do cartão microSD, combinando dois
aplicativos principais:

- **Falkon:** navegador web leve baseado em Qt WebEngine, adequado ao
  consumo reduzido de RAM e CPU do SoC Allwinner H3, permitindo acesso a
  plataformas web, vídeos e serviços online diretamente na TV LCD.
- **VLC Media Player:** reprodutor multimídia versátil para arquivos de
  vídeo e áudio locais ou em rede (pendrive USB, HDs externos e
  streams), mantendo boa compatibilidade de codecs e controle simples
  pela tela da TV.

### Resultados Obtidos

- **Boot externo estável via cartão microSD**, preservando a memória
  interna (NAND/eMMC) original intacta.
- **Integração funcional com TV LCD via HDMI**, transformando uma TV
  box antiga em estação multimídia e de navegação básica.
- **Alternativa leve ao navegador pesado** com o uso do Falkon, somada
  à reprodução direta de mídia local ou em rede com o VLC.
- **Conectividade:** devido às limitações de compatibilidade do chip
  Wi-Fi interno **XR819**, o uso de **cabo Ethernet (RJ45)** ou de um
  **adaptador Wi-Fi USB compatível com Linux** é recomendado para
  conexão estável.

---

## 📶 Verificação e Configuração de Adaptador Wi-Fi USB no Armbian

Como o chip Wi-Fi interno **XR819** pode apresentar instabilidade ou
falta de driver, um adaptador Wi-Fi USB pode ser usado para habilitar a
conexão sem fio. Execute os comandos abaixo diretamente no terminal da
RetroBox (ou via SSH):

```bash
# 1. Verificar se o adaptador Wi-Fi USB foi reconhecido
lsusb

# 2. Listar interfaces de rede disponíveis (ex.: wlan0, wlx...)
ip link show
nmcli device status

# 3. Escanear redes Wi-Fi próximas
nmcli device wifi list

# 4. Conectar a uma rede Wi-Fi
sudo nmcli device wifi connect "NOME_DA_REDE" password "SENHA_DA_REDE"

# 5. Confirmar endereço IP obtido
ip a
```

**Alternativa interativa:** você também pode usar `sudo armbian-config`
(em *Network*) ou `sudo nmtui` para configurar a rede Wi-Fi pela
interface de texto.

---

## 🔬 Registro Cronológico de Comandos Executados (Terminal)

Registro cronológico, integrado e técnico de todos os comandos
executados e deduzidos no terminal do Armbian na RetroBox,
documentando o boot inicial, a resolução de problemas de *locales* e
fuso horário, a instalação do ambiente gráfico XFCE, a configuração do
navegador Falkon, o diagnóstico de rede e o contorno de limitações de
hardware e teclado.

### 1. Identificação do Hardware e Boot Inicial (Allwinner H3 / MXQ_H54_V2.4)

O sistema operacional utilizado para o boot externo via cartão SD foi o
**Armbian Community v26.11.0-trunk.137** (Debian Trixie, kernel
`6.10.64-current-sunxi`, perfil de hardware Orange Pi PC, ~960 MB de
RAM utilizável, partição raiz redimensionada para 3.4 GB, IP LAN
`192.168.⬛.⬛` e temperatura da CPU monitorada em 52 °C).

- **Evidências de cruzamento cronológico (registros de boot):**
  - Redimensionamento automático da partição raiz
    (`armbian-resize-filesystem.service`);
  - Primeiro boot concluído com `orangepipc login: root (automatic login)`;
  - Verificação do alvo gráfico ativo (`graphical.target`);
  - Endereço IP local atribuído à interface cabeada (`192.168.⬛.⬛`);
  - Criação do usuário não privilegiado `usuario` e alerta de fuso
    horário inicial em `null`;
  - Travamento no script de primeiro boot em `Generating locales:`,
    resultando em caracteres `???` após pressionamentos de Enter;
  - Recuperação de acesso via segundo terminal virtual (`tty2`)
    logando diretamente como `root`, após falha inicial de login devido ao
    uso de maiúscula (`Usuario`).

### 2. Configuração de Fuso Horário e Locales

Ajuste do fuso horário para o horário de Brasília (sem erros):

```bash
timedatectl set-timezone America/Sao_Paulo
```

Na sequência, ocorreram tentativas de ajuste de idioma com falhas
sucessivas decorrentes de gralhas de digitação e corrupção de arquivos:

- `dpkg-reconfigure locates`: erro de digitação (`t` no lugar de `e`),
  pacote não encontrado;
- `dpkg-reconfigure locales`: interface interativa aberta para seleção
  de `pt_BR.UTF-8 UTF-8`;
- `locale`: verificação indicando variáveis retidas em `C.UTF-8` e
  aviso do `sed` (`sed: -e expression #1, char 41: unknown command: 'u'`);
- `update-locale LANG=pt_BR.UTF-8`: retornou
  `*** update-locale: Error: invalid locale settings: LANG=pt_BR.UTF-8`;
- `locate-gen pt_BR.UTF-8`: erro `command not found`;
- `locale-gen pt_BR.UTF-8`: falhou com
  `[error] cannot open locale definition file 'This'`, por corrupção
  acidental provocada por aspas inseridas indevidamente no arquivo de
  configuração.

**Solução e contorno:** edição direta do arquivo via terminal com
`nano /etc/locale.gen`, usando `Ctrl + K` para limpar as linhas
inválidas e deixando habilitadas apenas `en_US.UTF-8 UTF-8` e
`pt_BR.UTF-8 UTF-8`. Salvamento com `Ctrl + O`, confirmação com `Enter`
e saída com `Ctrl + X`.

Em seguida, foi executada a compilação final dos idiomas:

```bash
sudo locale-gen
```

Com a geração concluída para `en_US.UTF-8` e `pt_BR.UTF-8`, o sistema
foi reiniciado e o login efetuado diretamente na conta `raimundo`.

### 3. Atualização do Sistema

Atualização completa dos índices de repositórios e pacotes básicos do
Debian Trixie:

```bash
sudo apt update && sudo apt upgrade -y
```

### 4. Instalação do Ambiente Gráfico (XFCE + LightDM + Xorg)

Instalação dos pacotes do ambiente de desktop leve:

```bash
sudo apt install xfce4 xfce4-goodies
```

Durante a ativação do gerenciador de display,
`sudo systemctl enable lightdm` acusou
`Unit lightdm.service does not exist`. Na tentativa seguinte, um
espaço indevido na flag (`sudo apt install - y lightdm`) gerou
`Unable to locate package y`, corrigido em seguida:

```bash
sudo apt install -y lightdm
sudo systemctl enable lightdm
```

Ao definir a inicialização padrão em modo gráfico, a falta de hífen
(`sudo systemctl set default graphical.target`) retornou
`Too many arguments.`, corrigida antes da reinicialização:

```bash
sudo systemctl set-default graphical.target
sudo reboot
```

**Diagnóstico do loop de tela preta e falha do X Server:** após
reiniciar, o LightDM entrou em falha contínua. A inspeção com
`systemctl status lightdm.service --no-pager -l` revelou falhas
reiteradas (`code=exited, status=1/FAILURE`). Sem a tecla pipe (`|`)
no teclado físico, usou-se `sudo tail -n 25 /var/log/lightdm/lightdm.log`,
identificando a causa raiz:

```text
XServer 0: Can't launch X server X, not found in path
```

Após contornar gralhas de digitação (como `xserevrxorg-video-fb dev` e
`x11-server-utils`), a pilha gráfica completa foi instalada:

```bash
sudo apt install -y xserver-xorg xserver-xorg-core \
  xserver-xorg-video-fbdev xserver-xorg-input-all
sudo systemctl restart lightdm
```

Com o servidor Xorg configurado, a interface gráfica XFCE subiu
normalmente na tela da TV.

### 5. Atualização Posterior e Instalação do Navegador Leve (Falkon)

Após subir o XFCE, `sudo apt update && sudo apt upgrade` confirmou que
tudo estava atualizado (`All packages are up to date`). Ao instalar o
Falkon, ocorreu bloqueio por trava concorrente:

```text
Waiting for cache lock: Could not get lock /var/lib/dpkg/lock-frontend.
It is held by process 3820 (apt)
```

A pendência foi liberada com:

```bash
sudo dpkg --configure -a
```

Após concluir `Setting up shared-mime-info`, a instalação foi
finalizada:

```bash
sudo apt install -y falkon
```

### 6. Diagnóstico de Rede, USB e Wi-Fi Interno (XR819)

Investigação técnica da conectividade na placa MXQ H54:

- **Assistente oficial:** `sudo armbian-config` -> `Network` ->
  `Basic network setup` (rede cabeada ativa e `wlan0` sem IP);
- **Barramento USB (`lsusb`):** 6 controladores raiz USB internos do
  Allwinner H3, teclado USB e Air Mouse (Xenta); nenhum adaptador
  Wi-Fi USB detectado;
- **Interfaces de rede (`ip link`):** apenas `lo` e `end0` (Ethernet
  nativa do sunxi), sem interface sem fio exposta;
- **Módulos de kernel (`lsmod`):** ausência de drivers para SDIO
  associados ao chip sem fio.

Para registrar o buffer do kernel sem usar `|`:

```bash
dmesg > /tmp/log.txt
```

**Resultado:** sem saída na tela (comportamento esperado do
redirecionamento). Para leitura e filtragem sem `|`:

```bash
cat /tmp/log.txt
grep -i xr819 /tmp/log.txt
```

**Resultado:** retorno vazio — o kernel não detectou nem carregou
módulos ou firmwares para o chip XR819 no barramento SDIO.

**Conclusão técnica:** sem driver ou firmware funcional para o chip
interno **XR819** e sem adaptador Wi-Fi USB compatível, o uso sem fio
nativo é inviável nessa instalação. Alternativas para outros cômodos:

- **Cabo Ethernet (`end0`):** conexão física direta ao roteador;
- **Repetidor Wi-Fi com porta LAN/Ethernet:** capta o sinal da casa e
  liga à RetroBox por cabo curto RJ45;
- **Adaptadores Powerline (PLC):** tráfego de rede pela fiação
  elétrica residencial.

### 7. Etapa Final — Troca de Senha do Usuário

Redefinição da senha de `usuario` para um padrão prático, sem
caracteres especiais dependentes de layout de teclado:

```bash
passwd
```

**Observação:** o sistema pede a senha atual e a confirmação da nova
senha duas vezes; os caracteres ficam ocultos por segurança.

**Nota:** este registro consolida os diagnósticos de terminal e
resoluções incrementais executadas no projeto da RetroBox.
```

---

### 2. `docs/LOG_TERMINAL.md`

```markdown
# Registro Cronológico de Comandos Executados (Terminal)

RetroBox (MXQ H54 / Allwinner H3) — registro cronológico, integrado e
técnico dos comandos executados e deduzidos no terminal do Armbian,
cobrindo boot inicial, *locales*, fuso horário, XFCE, Xorg, Falkon,
diagnóstico de rede e contornos de hardware/teclado.

## 1. Identificação do Hardware e Boot Inicial (Allwinner H3 / MXQ_H54_V2.4)

Sistema usado no boot externo via SD: **Armbian Community
v26.11.0-trunk.137** (Debian Trixie, kernel `6.10.64-current-sunxi`,
perfil Orange Pi PC, ~960 MB de RAM utilizável, raiz em 3.4 GB, IP LAN
`192.168.⬛.⬛` e CPU a 52 °C).

- **Evidências de cruzamento cronológico (registros de boot):**
  - Redimensionamento automático da raiz
    (`armbian-resize-filesystem.service`);
  - Primeiro boot em `orangepipc login: root (automatic login)`;
  - Alvo gráfico ativo (`graphical.target`);
  - IP local na interface cabeada (`192.168.⬛.⬛`);
  - Usuário `raimundo` criado e fuso inicial em `null`;
  - Travamento em `Generating locales:` com saída `???` após Enter;
  - Acesso via `tty2` como `root`, após falha inicial por maiúscula.

## 2. Configuração de Fuso Horário e Locales

```bash
timedatectl set-timezone America/Sao_Paulo
```

Tentativas e falhas registradas:
- `dpkg-reconfigure locates`: erro de digitação (`t` no lugar de `e`);
- `dpkg-reconfigure locales`: seleção interativa de `pt_BR.UTF-8 UTF-8`;
- `locale`: variáveis em `C.UTF-8` e aviso do `sed` (`unknown command: 'u'`);
- `update-locale LANG=pt_BR.UTF-8`: `Error: invalid locale settings`;
- `locate-gen pt_BR.UTF-8`: `command not found`;
- `locale-gen pt_BR.UTF-8`: `[error] cannot open locale definition file 'This'`
  por corrupção de aspas.

**Solução:** editar `/etc/locale.gen` no `nano`, manter apenas
`en_US.UTF-8 UTF-8` e `pt_BR.UTF-8 UTF-8`, salvar e rodar:

```bash
sudo locale-gen
```

## 3. Atualização do Sistema

```bash
sudo apt update && sudo apt upgrade -y
```

## 4. Instalação do Ambiente Gráfico (XFCE + LightDM + Xorg)

```bash
sudo apt install xfce4 xfce4-goodies
sudo apt install -y lightdm
sudo systemctl enable lightdm
sudo systemctl set-default graphical.target
sudo reboot
```

Correção do X Server (`XServer 0: Can't launch X server X, not found in path`):

```bash
sudo apt install -y xserver-xorg xserver-xorg-core \
  xserver-xorg-video-fbdev xserver-xorg-input-all
sudo systemctl restart lightdm
```

## 5. Atualização Posterior e Instalação do Navegador Leve (Falkon)

```bash
sudo apt update && sudo apt upgrade
sudo dpkg --configure -a
sudo apt install -y falkon
```

## 6. Diagnóstico de Rede, USB e Wi-Fi Interno (XR819)

```bash
sudo armbian-config
lsusb
ip link
lsmod
dmesg > /tmp/log.txt
cat /tmp/log.txt
grep -i xr819 /tmp/log.txt
```

**Conclusão:** sem driver/firmware funcional para `XR819` e sem
adaptador Wi-Fi USB compatível. Alternativas: cabo Ethernet (`end0`),
repetidor Wi-Fi com porta LAN/Ethernet ou Powerline (PLC).

## 7. Etapa Final — Troca de Senha do Usuário

```bash
passwd
```
***

## 🏁 Conclusão

A jornada de transformar uma TV box em um computador Linux funcional demonstra que, embora seja uma tarefa acessível, ela exige uma alta capacidade de resolução de problemas.

### Hardware e Manutenção

O processo começou com a desmontagem do dispositivo, checagem detalhada do hardware para identificar o processador (Allwinner H3) e cruzamento de referências na internet sobre compatibilidade de sistemas. Além disso, cuidados físicos como limpeza, troca de pasta térmica, manutenção do dissipador e a remontagem exigiram muita atenção, pois pequenos erros podem causar retrabalho e complicar o projeto.

### Software e Resolução de Problemas

Na parte de software, embora a implementação pareça mais simples teoricamente, ela requer atenção rigorosa aos detalhes. Um ponto central que ficou evidente é que o Linux oferece múltiplos caminhos para atingir o mesmo objetivo.

Se você não puder usar um comando específico — seja por uma limitação de teclado ou outra pendência — sempre existirá um comando alternativo, uma configuração diferente ou um ajuste preciso que leva ao mesmo resultado.

### Metodologia da Trilha

Em resumo, lidar com o Linux é como caminhar por uma trilha na floresta: mesmo que você não saiba o caminho exato, se você seguir a trilha e observar as dicas que o próprio caminho oferece, você chegará ao seu destino com sucesso. O segredo está em manter a atenção, consultar a documentação e ter paciência para aprender e superar cada desafio.
