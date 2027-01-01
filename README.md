# 💧 Astra Launcher

Instalador e launcher para Windows, feito por fã, com foco em **rodar jogo em PC fraco**.
Um único `.exe`, com duas versões à escolha.

| | Astra 1.0 | Astra 2.0 |
|---|---|---|
| Jogo | Project Jacinto | Red Dead Redemption 2 (Steam, original) |
| Baixa o jogo? | Não | Não |
| O que faz | Instala, corrige e configura | Só gráficos |
| Presets | Batata a Ultra | Batatinha a Ultra |

## Avisos importantes

- Projeto **não oficial**, sem vínculo com Microsoft, Xbox, The Coalition, Rockstar ou Valve.
- **Nenhum jogo vem junto** e este repositório não indica onde baixar.
- O Project Jacinto é baseado em uma versão de desenvolvimento vazada, não autorizada pela dona do jogo. Use por sua conta e risco.
- O `.exe` **não é assinado**, então o Windows pode mostrar um aviso.
- **O 2.0 é experimental e ainda não foi testado com o jogo de verdade.**

## Astra 1.0

- Aceita ZIP, RAR, 7z ou pasta já extraída
- Confere arquivos essenciais antes de instalar
- Gráficos, resolução, FPS, campo de visão e idioma
- Remapeamento de teclado e mouse em um desenho de controle
- Backup de saves e restauração das configurações
- Online só com o Jacinto 2 adicionado por você

## Astra 2.0

- Confere se a instalação é a da Steam: manifesto, assinatura da DLL da Steam e arquivos típicos de crack
- Resoluções de 256x144 até 4K (as muito baixas podem ser ignoradas pelo jogo)
- Altera apenas o `system.xml` em Documentos, com cópia do original
- Sangue e ferimentos ficam sempre ligados

A checagem ajuda, mas não é infalível.

## O que o programa faz no seu PC (transparência)

- **Internet:** só o 1.0, para baixar o patch de campanha de [DryreL/GOW3_Jacinto_Launcher](https://github.com/DryreL/GOW3_Jacinto_Launcher) (MIT). O SHA-256 é conferido com o informado pelo GitHub, e o programa do patch é executado.
- **Arquivos:** grava em `%LOCALAPPDATA%\AstraLauncher` ou `AstraLauncher2` (ou na pasta que você escolher), nas configurações do jogo e em um atalho na Área de Trabalho.
- **Dados:** não coleta nem envia nada. O diagnóstico só é copiado se você clicar.

## Como usar

1. Abra o `AstraSetup.exe`.
2. Escolha 1.0 ou 2.0.
3. Siga a tela. No 2.0, abra o jogo pela Steam ao menos uma vez antes.

Requer Windows com .NET Framework 4.x.

## Compilar você mesmo

Não confia no `.exe`? Compile do código. Na pasta `src`:

```bat
%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe /codepage:65001 /target:winexe /win32icon:..\gota.ico /resource:..\gota.ico,gota.ico /resource:..\gota.png,gota.png /out:AstraSetup.exe /r:System.Windows.Forms.dll,System.Drawing.dll,System.IO.Compression.dll,System.IO.Compression.FileSystem.dll,System.Web.Extensions.dll *.cs
```

## Encontrou um problema?

Abra uma *Issue* dizendo a versão, o que você fez e o que apareceu. No 1.0, cole o diagnóstico da aba Ajuda.
