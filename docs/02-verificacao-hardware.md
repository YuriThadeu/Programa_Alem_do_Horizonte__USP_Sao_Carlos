← [Voltar ao índice](../README.md) | [← Etapa anterior](01-apresentacao.md)

# 2. Verificação de Hardware

Antes de instalar o sistema na memória interna, é fundamental confirmar que o hardware está íntegro e identificar corretamente o processador. Isso evita instalar uma imagem incompatível e ajuda a descartar aparelhos com defeito antes de investir tempo no processo.

## Quando fazer esta verificação

A verificação é feita **pelo próprio Linux**, logo depois do primeiro boot pelo pendrive ([etapa 4](04-procedimento-boot.md)) e **antes** da instalação na eMMC ([etapa 5](05-configuracoes-basicas.md)). Como o boot pelo pendrive não altera a memória interna, nada se perde se o aparelho não for o esperado.

Leia esta página agora para saber o que conferir e volte a ela quando o sistema estiver rodando a partir do pendrive.

## Por que verificar?

Nem toda TV Box com aparência de BTV11 possui exatamente as mesmas especificações internas — variações de lote são comuns. Etiquetas e anúncios de TV Box pirata também costumam exagerar a memória e o armazenamento. O que vale é o que o sistema mede.

## 2.1. Anote o que diz a etiqueta

Antes de ligar o aparelho, anote o que está impresso na caixa ou na etiqueta da TV Box: modelo, memória RAM e armazenamento anunciados. Esses valores serão comparados com os medidos no passo seguinte. Quando divergirem, registre no inventário o valor medido, nunca o da etiqueta.

## 2.2. Conferência pelo terminal

Com o Linux iniciado pelo pendrive, abra o terminal e execute:

```bash
cat /proc/device-tree/model ; echo   # modelo da placa descrito pelo DTB carregado
lscpu                                # arquitetura, número de núcleos e frequências
free -h                              # memória RAM total e em uso
lsblk                                # discos: a eMMC aparece como mmcblk2 e o pendrive como sda
```

O que esperar em uma BTV11 com S905X3:

| Comando | Resultado esperado |
|---|---|
| `cat /proc/device-tree/model` | `SEI Robotics SEI610`, a placa de referência descrita pelo DTB `meson-sm1-sei610.dtb` |
| `lscpu` | Arquitetura `aarch64` e 4 núcleos (CPUs 0 a 3) |
| `free -h` | Cerca de 1,8 GiB no total nas unidades de 2 GB (parte da memória fica reservada para a GPU e o sistema) |
| `lsblk` | Um dispositivo `mmcblk2`, que é a eMMC, além do pendrive |

## 2.3. Resumo em uma tela com o neofetch

Para ver tudo de uma vez, use o `neofetch` (se não estiver instalado, rode `sudo apt install neofetch`):

```bash
neofetch
```

![neofetch no EducaBox rodando em uma BTV11](../images/02-linux-neofetch.jpg)

No print acima, tirado de uma BTV11 do projeto com EducaBox:

- **Host: SEI Robotics SEI610** é o nome da placa de referência descrita pelo DTB `meson-sm1-sei610.dtb`, usado pelo S905X3. Ver esse nome confirma que o DTB certo foi carregado.
- **CPU: ARMv8 (4) @ 1.908GHz** mostra os quatro núcleos do S905X3.
- **Memory: 575MiB / 1824MiB** indica 2 GB de RAM.
- **OS: Armbian (23.8.1)** e **Kernel: 6.1.50** confirmam a versão da imagem.

## O que fazer com essas informações

- Anote o processador, a quantidade de RAM e o armazenamento de cada unidade — isso ajuda a padronizar o processo de instalação em lote, caso você esteja descaracterizando várias TV Boxes. O inventário sugerido está na [etapa 0](00-descaracterizacao.md).
- Se o sistema não iniciar pelo pendrive, ou se os valores medidos forem muito diferentes do esperado, separe o aparelho antes da instalação na eMMC e registre o motivo no inventário.
- Todas as instruções deste tutorial são específicas para o SoC **Amlogic S905X3**. Se o aparelho identificado for diferente (ex.: S905X2, S905W), consulte a tabela de DTBs em [docs/armbianEnv-exemplo.txt](armbianEnv-exemplo.txt) antes de prosseguir, pois o arquivo de configuração de boot muda.

Siga para a próxima etapa: [3. Preparação da Mídia Bootável →](03-midia-bootavel.md)
