← [Voltar ao índice](../README.md) | [← Etapa anterior](02-verificacao-hardware.md)

# 3. Preparação da Mídia Bootável

Esta é a etapa mais visual do tutorial: você vai baixar a imagem do sistema operacional e gravá-la em um pendrive (ou cartão microSD) usando o **BalenaEtcher**. Essa mídia será usada para iniciar a TV Box pela primeira vez, sem alterar a memória interna.

## 3.1. Baixando a imagem do sistema

Escolha **um** dos sistemas, de acordo com o uso pretendido (veja a comparação em [Apresentação do projeto](01-apresentacao.md)):

As três imagens testadas no projeto estão reunidas na **[Release `imagens-v1`](https://github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos/releases/tag/imagens-v1)** deste repositório. São os mesmos arquivos usados nos testes, sem nenhuma modificação, redistribuídos com crédito aos projetos de origem. A coluna "Fonte original" aponta para onde cada imagem é publicada pelos próprios projetos.

| Sistema | Arquivo de imagem testado na BTV11 (S905X3) | Tamanho | Download | Fonte original |
|---|---|---|---|---|
| **Armbian** | `Armbian_23.8.1_Aml-s9xx-box_bookworm_current_6.1.50_xfce_desktop.img.xz` | 1,41 GB | [Baixar da Release](https://github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos/releases/download/imagens-v1/Armbian_23.8.1_Aml-s9xx-box_bookworm_current_6.1.50_xfce_desktop.img.xz) | [Arquivo de imagens Aml-s9xx-box](https://armbian.lv.auroradev.org/archive/aml-s9xx-box/archive/) (veja a observação abaixo) |
| **EducaBox** | `Educabox_Armbian_23.8.1_Aml-s905X3_bookworm_current_6.1.50_xfce_desktop.img.gz` | 1,89 GB | [Baixar da Release](https://github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos/releases/download/imagens-v1/Educabox_Armbian_23.8.1_Aml-s905X3_bookworm_current_6.1.50_xfce_desktop.img.gz) | Tabela "Download Educabox [Armbian]" do [tutorial oficial do EducaBox](https://github.com/educabox/educabox/blob/main/instalacao/instalacao-educabox-live.md), linha dos modelos BTV11/HTV7/PLAY TV (S905X3) |
| **Batocera** | `batocera-s905gen3-tvbox-gen3-35-20220910.img.gz` | 1,20 GB | [Baixar da Release](https://github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos/releases/download/imagens-v1/batocera-s905gen3-tvbox-gen3-35-20220910.img.gz) | [Download direto da versão 35](https://updates.batocera.org/tvbox-gen3/stable/last/batocera-s905gen3-tvbox-gen3-35-20220910.img.gz), ou a versão mais recente em [batocera.org/download](https://batocera.org/download). Detalhes na [página do Batocera](08-batocera.md). |

> **Sobre a versão do Armbian:** a imagem 23.8.1 usada nos testes não está mais disponível no arquivo público do Armbian, e por isso foi publicada na Release do projeto. A versão mais próxima publicada lá é a `Armbian_23.11.1_Aml-s9xx-box_bookworm_current_6.1.63_xfce_desktop.img.xz`, que usa a mesma família de imagem, mas **ainda não foi testada na BTV11** pelo projeto. Se usar essa ou outra versão, confira se o arquivo `install-aml.sh` e os DTBs citados na [etapa 4](04-procedimento-boot.md) existem na imagem.

> **Sobre o EducaBox:** na fonte original, o link de download aponta para um arquivo no Google Drive mantido pela equipe do EducaBox. Se ele estiver indisponível, use a Release do projeto, consulte o [repositório do EducaBox](https://github.com/educabox/educabox) ou o contato do IFMS indicado lá.

Outras fontes e materiais de apoio estão em [referencias.md](referencias.md).

> Após o download, **não extraia** o arquivo `.xz`/`.gz` manualmente — o BalenaEtcher lê o arquivo compactado diretamente.

**Conferindo o arquivo baixado (opcional).** Um download interrompido pode gerar um arquivo incompleto, que o BalenaEtcher grava sem reclamar e que depois não inicia. Para descartar esse problema, compare o código SHA-256 do arquivo com o da tabela abaixo (maiúsculas e minúsculas não fazem diferença). No Windows, abra o PowerShell na pasta do arquivo e rode `Get-FileHash .\NOME_DO_ARQUIVO -Algorithm SHA256`. No Linux, use `sha256sum NOME_DO_ARQUIVO`; no macOS, `shasum -a 256 NOME_DO_ARQUIVO`.

| Arquivo | SHA-256 |
|---|---|
| `Armbian_23.8.1_Aml-s9xx-box_bookworm_current_6.1.50_xfce_desktop.img.xz` | `9a87dafd4c13c2a6b852add502dfc9d088564e50346de8dc448700d4e0b6718f` |
| `Educabox_Armbian_23.8.1_Aml-s905X3_bookworm_current_6.1.50_xfce_desktop.img.gz` | `2471b730f5436566e439b084a402f28b20bbc6f86b6a832999a5a8a4b2e07da6` |
| `batocera-s905gen3-tvbox-gen3-35-20220910.img.gz` | `9c0bd0bd18b026239315c06a04fce521cec4c309bff53bbe111febcc24490a2f` |

## 3.2. Instalando o BalenaEtcher

Baixe e instale o [BalenaEtcher](https://etcher.balena.io/) no seu computador (disponível para Windows, Linux e macOS).

## 3.3. Gravando a imagem — passo a passo

Conecte o pendrive (mínimo 8 GB) ao computador e abra o BalenaEtcher.

### Passo 1 — Selecionar o arquivo de imagem

Clique em **"Flash from file"** e selecione o arquivo `.img.xz` (Armbian) ou `.img.gz` (EducaBox e Batocera) baixado no passo 3.1. Depois de escolhido, o nome e o tamanho da imagem aparecem na primeira coluna.

![Imagem do Armbian selecionada no BalenaEtcher](../images/03-etcher-iso.jpg)

> Nos prints desta seção a imagem já estava extraída (arquivo `.img`). Com o arquivo compactado, como recomendado acima, as telas e o procedimento são os mesmos.

### Passo 2 — Selecionar a unidade USB/SD

Clique em **"Select target"** e escolha o pendrive ou cartão SD correto. **Confira atentamente** o nome e a capacidade da unidade — todo o conteúdo dela será apagado. No exemplo, a unidade é um dispositivo USB de 32 GB, que o Etcher mostra como 31,9 GB.

![Unidade USB selecionada no BalenaEtcher, com o botão Flash! liberado](../images/03-etcher-drive.jpg)

### Passo 3 — Gravar e validar

Clique em **"Flash!"** e aguarde a conclusão. O BalenaEtcher grava a imagem e mostra o progresso e a velocidade de gravação.

![Gravação em andamento no BalenaEtcher](../images/03-etcher-gravando.jpg)

Em seguida, ele valida automaticamente os dados gravados. Aguarde a mensagem **"Flash Completed!"** antes de remover o pendrive.

![Gravação do EducaBox concluída no BalenaEtcher](../images/03-etcher-flash.jpg)

## Próximo passo

Com o pendrive gravado, é necessário adicionar alguns arquivos de inicialização específicos para o processador Amlogic S905X3 antes de ligar a TV Box. Siga para: [4. Procedimento de Boot →](04-procedimento-boot.md)
