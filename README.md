# 💧 Astra Launcher 2.0

*feito por blackoutnancer*

Instalador e launcher para Windows, feito por fã, com foco em **rodar jogo em PC fraco**.
Um único `.exe`, com três versões à escolha.

| | Astra: Carton | Astra: Norcall | Astra: Horse |
|---|---|---|---|
| Jogo | Gears of War 3 (Project Jacinto) | Gears of War 2: Hollow | Red Dead Redemption 1 e 2 |
| Traz ou baixa o jogo? | Não | Não | Não |
| O que faz | Instala, corrige e configura | Só gráficos e abre o jogo | Só gráficos e abre o jogo |

Carton e Norcall são o mesmo programa: dá para trocar nas configurações avançadas.

## Avisos importantes

- Projeto **não oficial**, sem vínculo com Microsoft, Xbox, The Coalition, Epic, Rockstar ou Valve.
- **Nenhum jogo vem junto** e este repositório não indica onde baixar.
- O Project Jacinto e o Gears of War 2: Hollow são projetos não autorizados pela dona do jogo. Use por sua conta e risco.
- O `.exe` **não é assinado**, então o Windows pode mostrar um aviso.
- A versão 2.0 **foi testada só fora do Windows**. Norcall, RDR1 e o tradutor ainda não foram testados com o jogo de verdade.

## O que cada versão trouxe

### 2.0
- **Astra: Norcall** para o Gears of War 2: Hollow, com presets, gráficos e abertura própria (a gota cai na lava e vira rocha)
- **Horse agora tem RDR1**, com botão para trocar entre RDR2 e RDR1
- Aceita Steam, Epic, Rockstar Games Launcher ou a pasta escolhida na mão
- Tradutor opcional e **bem experimental** para o RDR1 em PC fraco
- Aberturas refeitas, com cenas pré-renderizadas em 3D e sons novos
- Menu com cara de jogo, fontes próprias e **som ambiente** (dá para desligar)
- Logos novos do Horse e do Norcall
- Correções: texturas presas no mínimo depois do preset Experimental, aviso de versão nova com tags diferentes, download do medidor de FPS, resolução que não voltava no Horse e Horse abrindo duas vezes

### 1.6
- Visual **AQUARIUS**: vidro, luz e movimento nos botões, chaves, listas, barras e fundos
- Revólver muito mais detalhado

### 1.5
- Carton com tema de mar e Horse com tema velho-oeste
- Aberturas novas: gota no mar e revólver
- Preset **Experimental** e opção de desligar os efeitos

### 1.3 e 1.4
- Interface renovada e animada
- Desenho de controle novo para o remapeamento

### 1.1 e 1.2
- **Astra: Horse**, só gráficos do RDR2, com conferência da instalação
- Extras: perfis salvos, teste de PC, medidor de FPS e aviso de versão nova

### 1.0
- Instalador e launcher do Project Jacinto: aceita ZIP, RAR, 7z ou pasta, confere arquivos, aplica o patch de campanha, presets e gráficos

## Astra: Carton

- Gráficos, resolução, FPS, campo de visão e idioma
- Remapeamento de teclado e mouse em um desenho de controle
- Backup de saves e restauração das configurações
- Online só com o Jacinto 2 adicionado por você

## Astra: Norcall

- Escolha a pasta `Gears of War 2 - Hollow` que você já tem
- Altera a seção de vídeo dos `.ini` do jogo, com cópia do original
- Algumas opções podem não ter efeito nessa versão do jogo

## Astra: Horse

- Na Steam, confere o manifesto e a assinatura da DLL; em todas, procura arquivos típicos de crack. A checagem ajuda, mas não é infalível
- Não há versão de PC na Microsoft Store; se você tem o jogo instalado de outro jeito oficial, escolha a pasta
- Altera só o arquivo de gráficos em Documentos, com cópia do original
- No RDR2, sangue e ferimentos ficam sempre ligados
- Resoluções muito baixas podem ser ignoradas pelo jogo

### Tradutor do RDR1 (bem experimental)

Não existe tradutor de DirectX 12 para 11 ou 10. A opção usa o
[vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton) 2.14.1 (LGPL 2.1), que troca o DirectX 12 por Vulkan.
Precisa de placa com Vulkan 1.3, os autores não dão suporte no Windows e o jogo pode não abrir.
O botão **Remover tradutor** desfaz. O RDR2 continua no DirectX 12.

## O que o programa faz no seu PC (transparência)

- **Internet:** ao abrir, o launcher consulta as Releases deste repositório. O medidor de FPS baixa o [PresentMon](https://github.com/GameTechDev/PresentMon) quando você usa. O Carton baixa o patch de campanha de [DryreL/GOW3_Jacinto_Launcher](https://github.com/DryreL/GOW3_Jacinto_Launcher) (MIT), confere o SHA-256 informado pelo GitHub e executa o programa do patch.
- **Arquivos:** grava em `%LOCALAPPDATA%\AstraLauncher` ou `AstraLauncher2` (ou na pasta que você escolher), nas configurações do jogo, em um atalho na Área de Trabalho e, para as fontes, em uma pasta temporária `AstraFontes`. O tradutor grava duas DLLs na pasta do RDR1.
- **Dados:** não coleta nem envia nada. O diagnóstico só é copiado se você clicar.

## Como usar

1. Abra o `AstraSetup.exe`.
2. Escolha Carton, Norcall ou Horse.
3. Siga a tela. No Horse, abra o jogo ao menos uma vez antes de aplicar.

Requer Windows com .NET Framework 4.x.

## Compilar você mesmo

Não confia no `.exe`? Baixe o código-fonte e rode o `build.bat` no Windows (ou `build.sh` com mono).

## Licenças de terceiros

- vkd3d-proton: LGPL 2.1 (`art/LICENSE-vkd3d-proton.txt`)
- Fontes Russo One e Rye: SIL OFL 1.1 (`art/LICENSE-fontes-OFL.txt`)

## Encontrou um problema?

Abra uma *Issue* dizendo a versão, o que você fez e o que apareceu. No Carton, cole o diagnóstico da aba Ajuda.
