# CT7ASY S-Meter

Medidor de sinal independente para rádios FlexRadio, com leitura contínua e retenção de pico. Testado apenas no FLEX-6400.

**Desenvolvido por Eduardo Arraia.**

[**Descarregar a versão mais recente para Windows**](https://github.com/CT7ASY/FlexMeter/releases/latest)

![Demonstração com valores simulados, captada antes da mudança de nome](FlexMeter/images/flex-meter.png)

## Funcionalidades

- Ponteiro branco para leitura contínua e ponteiro encarnado para retenção de pico.
- Escala proporcional: 6 dB por unidade S e indicação numérica do pico.
- Leituras em microvolts e dBm, com conversão para uma entrada de 50 Ω.
- Retenção de pico durante 2 segundos.
- Ligação direta por IP ou por porta série do SmartSDR CAT.
- Indicativo personalizável no cabeçalho.
- Português, Espanhol e Inglês selecionáveis na Configuração.
- Janela redimensionável, proporcional e sempre à frente das outras aplicações.
- Memória da posição, do tamanho e da configuração.
- Verificação de novas versões ao abrir o programa e em **Configuração → Sobre → Verificar atualizações**.

## Instalar

1. Abre [Releases](https://github.com/CT7ASY/FlexMeter/releases/latest) e descarrega o ficheiro **Instalar-Flex-Meter-…exe**.
2. Executa o instalador. O programa fica em **`C:\CT7ASY\Flex Meter`**. Ao atualizar versões anteriores, o instalador propõe esta pasta em vez de reutilizar a localização antiga.
3. A versão 0.69 cria o atalho **Flex Meter**; a partir da versão 0.70, o novo atalho chama-se **CT7ASY S-Meter**.
4. Na Configuração, escolhe **Ligação por IP** e introduz o IP do rádio e a slice; ou escolhe **Porta série CAT** e seleciona uma COM dedicada do SmartSDR CAT.
5. O campo **Indicativo** é opcional. Depois de guardar, o programa liga automaticamente.

## Requisitos

- Windows 10 ou Windows 11.
- Microsoft .NET Framework 4.8 ou posterior. Se faltar, o instalador descarrega o componente oficial da Microsoft; é necessária Internet e pode ser preciso reiniciar.
- FlexRadio acessível por rede local, ou SmartSDR CAT instalado e configurado para ligação por COM.

O SmartSDR CAT é disponibilizado separadamente pela FlexRadio. O programa não cria slices nem comanda transmissão. A ligação direta por IP destina-se à rede local; não inclui SmartLink.

## Atualizações

O nome visível muda de Flex Meter para CT7ASY S-Meter na versão 0.70. Para manter a compatibilidade das atualizações, o endereço do repositório, o padrão do nome do instalador e a pasta das definições mantêm-se.

O CT7ASY S-Meter consulta a última Release estável deste repositório ao arrancar. A consulta é feita em segundo plano e uma falha de Internet não impede a utilização do medidor. Quando existe uma versão nova, podes descarregar o instalador dentro da aplicação. O CT7ASY S-Meter verifica o tamanho e o SHA-256 antes de permitir a instalação e pede confirmação antes de fechar o programa. A atualização preserva as definições do utilizador.

Também podes verificar manualmente em **Configuração → Sobre → Verificar atualizações**.

## Notas

O programa e o instalador ainda não têm assinatura digital comercial. O Windows pode apresentar um aviso de reputação ou analisar o executável. O ficheiro **SHA256SUMS.txt** da Release permite conferir a integridade do download.

As definições são guardadas em `%LOCALAPPDATA%\CT7ASY\FlexMeter`. Não são incluídas nos ficheiros publicados neste repositório.

O código-fonte, os recursos e os ficheiros de compilação estão disponíveis neste repositório. As definições pessoais, backups e ferramentas locais não são publicados.

## Tecnologias e créditos

C#, Windows Forms, System.Drawing e Microsoft .NET Framework 4.8. Instalador criado com [Inno Setup](https://jrsoftware.org/).

FlexRadio e SmartSDR são marcas dos respetivos titulares. O CT7ASY S-Meter é um programa independente, sem afiliação à FlexRadio.



## Compilar

Requer Windows com .NET Framework 4.8 ou posterior. Abrir o PowerShell na pasta `FlexMeter` e executar:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

O executável é criado em `build/FlexMeter.exe`. Para criar também o instalador, instalar Inno Setup 6. O script procura-o na localização habitual ou aceita o caminho explícito:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -InnoCompiler 'C:\Program Files (x86)\Inno Setup 6\ISCC.exe'
```

O instalador fica em `dist`. O PowerShell é apenas a ferramenta de compilação; a aplicação é desenvolvida em C#.



