← [Voltar ao índice](../README.md) | [← Etapa anterior](03-midia-bootavel.md)

# 4. Procedimento de Boot

Processadores Amlogic, como o S905X3 da BTV11, **não** seguem o processo padrão de boot do Armbian (sem necessidade de editar o `u-boot`). Basta adicionar alguns arquivos de inicialização à mídia gravada e ajustar um arquivo de configuração de texto.

## 4.1. Copiando os arquivos de inicialização

Com o pendrive gravado (etapa 3) ainda conectado ao computador, copie os três arquivos abaixo para dentro da pasta `BOOT_EMMC/boot/` do pendrive:

- `aml_autoscript`
- `s905_autoscript`
- `gxl-fixup.scr`

> Esses arquivos são fornecidos junto ao pacote de instalação do EducaBox/Armbian para Amlogic (veja [docs/referencias.md](referencias.md)). Se já existir uma cópia desses arquivos em `BOOT_EMMC/boot/`, faça backup ou substitua.

## 4.2. Configurando o armbianEnv.txt

1. Na **raiz** do pendrive, crie (ou edite, se já existir) um arquivo chamado `armbianEnv.txt`.
2. Copie o conteúdo do modelo pronto em [docs/armbianEnv-exemplo.txt](armbianEnv-exemplo.txt) para dentro desse arquivo.
3. Confirme que a linha do DTB correto para o S905X3 (SoC da BTV11) está **descomentada**:

   ```
   fdtfile=amlogic/meson-sm1-sei610.dtb
   ```

4. Ajuste o valor de `rootdev=` para o UUID real da partição do seu pendrive. Para encontrá-lo, abra o arquivo `/extlinux/extlinux.conf` (também na raiz do pendrive) e copie o valor que aparece após `APPEND root=`.
5. Salve o arquivo e **remova o pendrive com segurança** do computador.

## 4.3. Ligando a TV Box pelo pendrive

1. Com a TV Box **desligada da energia**, conecte o pendrive/SD preparado a uma das entradas USB do aparelho.
2. Localize o orifício do botão **RESET** na carcaça da BTV11 (geralmente um pequeno furo próximo às entradas USB ou HDMI). É ele que faz a caixa iniciar pela mídia externa; o botão **UPDATE** da placa não é usado neste procedimento.
3. Antes de ligar a TV Box, introduza um clipe de papel ou uma ferramenta fina no orifício e **pressione e segure** o botão RESET.
4. Enquanto mantém o botão pressionado, conecte o cabo de energia à TV Box.
5. Continue segurando o botão por alguns segundos após ligar, até perceber que o dispositivo iniciou o processo de boot pelo pendrive (a luz do aparelho pode piscar de forma diferente do boot normal).
6. Solte o botão e aguarde — o sistema deve carregar a partir da mídia USB em vez do Android original.

![Placa da BTV11 com a carcaça aberta, mostrando os botões RESET e UPDATE](../images/04-botao-reset.jpg)

> A foto mostra a placa com a carcaça aberta apenas para identificar os botões **RESET** e **UPDATE**. No uso normal, o botão **RESET** é acionado pelo orifício da carcaça, com o clipe, antes de ligar a caixa, sem abrir o aparelho.

> Se a TV Box iniciar normalmente no Android (e não no Armbian/EducaBox), desligue, repita o procedimento do botão de reset e confirme se o pendrive foi gravado corretamente (etapa 3).

Com o sistema carregado a partir do pendrive, faça a conferência da [2. Verificação de Hardware](02-verificacao-hardware.md) e, em seguida, siga para: [5. Configurações Básicas →](05-configuracoes-basicas.md)
