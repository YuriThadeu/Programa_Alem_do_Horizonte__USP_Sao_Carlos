← [Voltar ao índice](../README.md)

# 7. Solução de Problemas

Esta página reúne os obstáculos encontrados na prática durante a descaracterização das TV Boxes BTV11 do projeto. Todos os casos aqui descritos foram observados em equipamento real, não são hipóteses.

A maior parte dos tutoriais disponíveis descreve apenas o caminho feliz. Na prática, a etapa de instalação na eMMC falha com frequência e quase sempre **em silêncio**, sem mensagem de erro. As seções abaixo explicam como identificar cada falha e o que fazer.

---

## 7.1. Como ler a tela: o diagnóstico mais rápido

Antes de qualquer comando, observe o que a TV Box mostra ao ser ligada sem a mídia externa. Isso separa dois problemas completamente diferentes:

| Sintoma | Significado | Onde atacar |
|---|---|---|
| **Tela totalmente preta**, sem logotipo, por vários minutos | O bootloader (u-boot) não foi carregado. O processador não encontrou nada para executar. | Seções 7.5 e 7.6 |
| **Logotipo aparece** e a tela congela em seguida | O u-boot funciona e carregou o kernel, mas o kernel não encontrou a partição raiz. | Seção 7.4 |

Essa distinção economiza horas. Não faz sentido mexer no `armbianEnv.txt` se o problema é ausência de bootloader, nem regravar o u-boot se ele já está funcionando.

---

## 7.2. Colisão de rótulos entre o pendrive e a eMMC

**Sintoma:** o `/boot` do sistema em execução aparece montado em `/dev/mmcblk2p1` (eMMC) mesmo com o sistema rodando pelo pendrive (`/` em `/dev/sda2`).

**Causa:** as duas mídias possuem partições com rótulos idênticos. Uma saída típica do `blkid` mostra isso:

```
/dev/mmcblk2p2: LABEL="ROOT_EMMC"  ...  (eMMC)
/dev/mmcblk2p1: LABEL="BOOT_EMMC"  ...  (eMMC)
/dev/sda2:      LABEL="ROOT_EMMC"  ...  (pendrive)
/dev/sda1:      LABEL="BOOT_EMMC"  ...  (pendrive)
```

Como o `fstab` monta o `/boot` por `LABEL=BOOT_EMMC`, o sistema pode escolher a partição errada.

**Por que é grave:** se o script `install-aml.sh` for executado nessa condição, ele lê os arquivos de boot de dentro da própria eMMC que está reparticionando. O resultado é uma instalação que copia o sistema corretamente mas não configura o boot, e que não emite nenhum erro.

**Correção:**

```bash
df -h /boot
```

Se aparecer `/dev/mmcblk2p1`:

```bash
sudo umount /boot
sudo mount /dev/sda1 /boot
df -h /boot
```

Confirme que passou a mostrar `/dev/sda1` antes de rodar qualquer coisa.

**Endurecimento opcional:** depois que a instalação estiver funcionando, é possível substituir no `/etc/fstab` da eMMC a linha `LABEL=BOOT_EMMC` pelo UUID específico daquela partição, eliminando a ambiguidade de forma permanente.

---

## 7.3. O script parece travado em `Copy USR`

**Sintoma:** o `install-aml.sh` imprime `Copy USR` e não sai dali por muitos minutos.

**Causa:** não é travamento. A pasta `/usr` tem de 3 a 4 GB em milhares de arquivos pequenos, e o script não exibe progresso. Em eMMC de TV Box a cópia leva de **10 a 40 minutos**.

**O que NÃO fazer:** interromper com `Ctrl+C`, fechar o terminal, ou desligar a caixa. Esta é a causa mais comum de instalação incompleta, e o estado resultante é enganoso: as partições existem, o sistema está parcialmente copiado, mas o boot nunca foi configurado.

**Como confirmar que está progredindo:** em uma segunda aba do terminal (`Ctrl+Shift+T`):

```bash
df -h | grep mmcblk2
```

Execute a cada dois minutos. A coluna "Usado" precisa crescer.

<details>
<summary><strong>Como saber se uma instalação anterior foi interrompida</strong></summary>

O arquivo `/root/u-boot-default-aml.img` existe (criado no primeiro passo do script) e a eMMC já tem as partições `BOOT_EMMC` e `ROOT_EMMC`, mas o `armbianEnv.txt` da eMMC contém um `rootdev` inconsistente. Nesse caso, execute o script novamente do começo.

</details>

---

## 7.4. `rootdev` apontando para o pendrive após a instalação

**Sintoma:** a caixa liga sem a mídia externa, mostra o logotipo e congela. Nenhuma mensagem de erro.

**Causa:** o `armbianEnv.txt` gravado na eMMC ficou com o `rootdev` apontando para o UUID da partição do pendrive. O u-boot da eMMC carrega o kernel corretamente, mas o kernel recebe `root=UUID=<pendrive>` e, por causa do parâmetro `rootwait`, espera **indefinidamente** por um dispositivo que não está conectado. Sem timeout e sem mensagem.

**Como confirmar:** boote pelo pendrive com o botão de reset e inspecione o arquivo da eMMC:

```bash
sudo mkdir -p /mnt/bootemmc
sudo mount /dev/mmcblk2p1 /mnt/bootemmc
grep rootdev /mnt/bootemmc/armbianEnv.txt
```

**Correção:**

```bash
sudo sed -i 's|^rootdev=.*|rootdev=/dev/mmcblk2p2|' /mnt/bootemmc/armbianEnv.txt
grep rootdev /mnt/bootemmc/armbianEnv.txt
```

Confirme visualmente que a linha mudou **antes** de desligar. Editar com `sudo mousepad` costuma falhar silenciosamente ao salvar; prefira `sed` ou `nano`, e sempre verifique com `grep` depois.

Certifique-se também de que existe apenas uma linha `rootdev=` ativa. Se você adicionou uma nova sem comentar a antiga, a primeira é a que vale.

---

## 7.5. u-boot da família errada

**Sintoma:** tela totalmente preta ao ligar sem a mídia externa, mesmo com a instalação aparentemente concluída.

**Causa:** a imagem traz vários binários de u-boot, um por família de SoC. O script deveria copiar o correto com o nome `u-boot.emmc`, mas em algumas versões ele não pergunta a placa e usa um padrão que não corresponde ao S905X3.

O **S905X3 pertence à família SM1** e precisa do `u-boot-s905x2-s922`. Um `u-boot.emmc` com 646455 bytes indica que foi gravado o binário errado.

<details>
<summary><strong>Arquivos de u-boot disponíveis em <code>/boot</code> e tamanho de cada um</strong></summary>

Tamanhos observados na imagem Armbian 23.8.1:

| Arquivo | Tamanho | Família de SoC |
|---|---|---|
| `u-boot-s905` | 609247 | S905 (gxbb) |
| `u-boot-s905x-s912` | 646455 | S905X / S912 (gxl) |
| `u-boot-s905x2-s922` | **740080** | **S905X2 / S905X3 / S922 (g12a, g12b, sm1)** |

</details>

**Como conferir:**

```bash
ls -l /mnt/bootemmc/u-boot.emmc
```

**Correção:**

```bash
sudo cp /boot/u-boot-s905x2-s922 /mnt/bootemmc/u-boot.emmc
ls -l /mnt/bootemmc/u-boot.emmc
```

---

## 7.6. Gravar o u-boot manualmente na eMMC

Quando o script não completa a gravação do bootloader, é possível fazê-la à mão. É exatamente o que ele executa internamente.

**Pré-requisito:** o `/boot` precisa estar montado no **pendrive** (seção 7.2).

```bash
sudo dd if=/boot/u-boot-s905x2-s922 of=/dev/mmcblk2 conv=fsync bs=1 count=444
```
```bash
sudo dd if=/boot/u-boot-s905x2-s922 of=/dev/mmcblk2 conv=fsync bs=512 skip=1 seek=1
```

> O destino é `/dev/mmcblk2`, o disco inteiro, **sem** número de partição no final. Confira antes de executar.

**Risco:** baixo. Os SoCs Amlogic sempre conseguem iniciar por USB com o botão de reset, independentemente do conteúdo da eMMC. A caixa permanece recuperável.

### Verificar se a eMMC realmente aceitou a escrita

Este teste é importante porque algumas memórias aceitam o comando sem gravar nada:

```bash
sudo dd if=/dev/mmcblk2 bs=1 count=444 2>/dev/null | md5sum
```
```bash
sudo dd if=/boot/u-boot-s905x2-s922 bs=1 count=444 2>/dev/null | md5sum
```

Os dois códigos MD5 precisam ser **idênticos**. Se forem diferentes, a área de boot da eMMC está protegida contra escrita.

---

## 7.7. Estudo de caso: BTV11 que não inicia pela eMMC

A BTV11 usada no projeto passou por todo o procedimento acima, com todas as verificações aprovadas, e ainda assim não iniciou pela memória interna: o aparelho sempre precisou de um cartão microSD para dar o boot e carregar o sistema. Em outros modelos de TV Box a instalação direta na memória interna é possível, mas o projeto só teve acesso ao modelo BTV11.

<details>
<summary><strong>Estado final verificado na unidade</strong></summary>

| Item | Situação |
|---|---|
| Sistema copiado para a eMMC | 5,1 GB, estrutura completa ✓ |
| Partições `BOOT_EMMC` e `ROOT_EMMC` | criadas e formatadas ✓ |
| `emmc_autoscript` | presente ✓ |
| `u-boot.emmc` | presente, 740080 bytes (SM1) ✓ |
| u-boot gravado em `/dev/mmcblk2` | confirmado por MD5 idêntico ✓ |
| `rootdev` | `/dev/mmcblk2p2` ✓ |
| `fdtfile` | `meson-sm1-sei610-ethfix.dtb`, arquivo presente ✓ |
| **Resultado ao ligar sem mídia externa** | **tela totalmente preta** |

</details>

**Hipótese técnica:** o `lsblk` da unidade mostra as partições de hardware da eMMC como somente leitura:

```
mmcblk2boot0  179:32  0  4M  1  disk
mmcblk2boot1  179:64  0  4M  1  disk
```

A coluna `RO` com valor `1` indica proteção contra escrita. Em muitos SoCs Amlogic o bootloader é lido dessas partições de hardware, e não da área de usuário `/dev/mmcblk2` onde a gravação manual é feita. Se essa unidade lê o bootloader do `boot0`, ele continua contendo o carregador original da Android TV, que só sabe iniciar Android, e o Android não existe mais no aparelho.

Existe um procedimento adicional que desbloqueia o `boot0` via `force_ro` e grava o u-boot diretamente ali. **Ele não é recomendado** neste projeto: é a única operação de toda a sequência com risco real de inutilizar o aparelho de forma não recuperável, e existe uma solução funcional sem esse risco.

<details>
<summary><strong>Recomendação de verificação para quem replicar</strong></summary>

Este projeto não repetiu o teste em outra unidade, então a causa continua sendo uma hipótese. Quem tiver mais de uma BTV11 pode aplicar o mesmo procedimento em uma **segunda unidade**. Esse teste distingue duas conclusões diferentes:

- Se a segunda unidade iniciar pela eMMC, o procedimento está correto e a primeira é uma exceção de fábrica.
- Se as duas se comportarem igual, a característica é do lote, e quem replicar o projeto com aparelhos da mesma origem deve planejar a solução da seção 7.8 desde o início.

Testar outros modelos de TV Box, além da BTV11, é uma das propostas futuras do projeto.

</details>

---

## 7.8. Solução recomendada: cartão microSD permanente

Para as unidades que não aceitam boot pela eMMC, a solução operacional adotada pelo projeto é manter a mídia de inicialização instalada de forma permanente no aparelho.

**Procedimento:**

1. Grave a imagem escolhida (Armbian, EducaBox ou Batocera) em um **cartão microSD de 16 GB**, seguindo a [etapa 3](03-midia-bootavel.md). Prefira cartão a pendrive: ele ocupa menos espaço, não fica exposto, e é menos sujeito a remoção acidental.
2. Aplique os arquivos de inicialização e o `armbianEnv.txt` conforme a [etapa 4](04-procedimento-boot.md).
3. Insira o cartão no slot microSD da TV Box e deixe-o instalado.
4. Ligue a caixa com o procedimento do botão de reset apenas na primeira vez. Nas ligações seguintes, o aparelho reconhece a mídia automaticamente.
5. Identifique a unidade com uma etiqueta indicando que o cartão não deve ser removido.

<details>
<summary><strong>Vantagens desta abordagem</strong></summary>

- Funciona de forma confiável em todas as unidades, inclusive nas de bootloader travado.
- O custo por aparelho é baixo, na faixa de um cartão de 16 GB.
- Manutenção simplificada: se um usuário corromper o sistema, basta trocar o cartão, sem necessidade de reinstalar a eMMC.
- Permite manter cartões preparados com sistemas diferentes (EducaBox para sala de aula, Batocera para atividades lúdicas) e alternar conforme a atividade.

</details>

**Limitação:** o cartão é um ponto de falha física e pode ser removido. Em ambiente escolar, recomenda-se fixá-lo com fita ou lacre, e manter cartões reserva já gravados.

Esta é a configuração recomendada pelo projeto para implantação em escolas.

---

## 7.9. Mensagens que não são erros

Durante todo o procedimento aparecem mensagens que assustam mas não indicam falha:

| Mensagem | Significado |
|---|---|
| `mount: (hint) your fstab has been modified, but systemd still uses the old version` | Aviso cosmético. O `mount` funcionou. Não é necessário rodar `daemon-reload`. |
| `tar: var/lib/BrlAPI/0: soquete ignorado` | O `tar` ignorou um socket, como esperado. |
| `rm: não foi possível remover '/ddbr/install/usr/bin/ddbr'` | Limpeza de arquivo temporário que já não existia. |
| `Failed to reload daemon: Access denied` | O comando foi executado sem `sudo`. Irrelevante para este procedimento. |
| `ls: não foi possível abrir o diretório '/root/'` | Falta `sudo`. Repita com `sudo ls -l /root/`. |

Regra prática: mensagens iniciadas por `hint:` nunca são erros, e qualquer reclamação de permissão significa apenas falta de `sudo`.

---

## 7.10. Boas práticas que evitam retrabalho

Erros de digitação foram responsáveis por vários ciclos perdidos durante o desenvolvimento deste material. Algumas recomendações práticas:

- **Use a tecla `Tab` para completar caminhos.** Digite `/mnt/boot` e pressione `Tab`: o terminal completa sozinho. Isso elimina erros como `bootmmc`, `booteemmc` e `u-uboot`.
- **Sempre verifique uma alteração com `grep` antes de desligar.** Editar não é o mesmo que salvar.
- **Evite editores gráficos com `sudo`.** O `sudo mousepad` pode abrir a janela e falhar ao gravar sem exibir aviso. Prefira `nano` ou `sed`.
- **Prefira `/dev/mmcblk2p2` a UUIDs** em edições manuais. É mais curto e elimina o risco de errar um caractere entre 36.
- **Grave a saída de comandos longos em log:** acrescente `2>&1 | tee ~/instalacao.log` ao final. Permite reler depois o que passou pela tela.
- **Não desmonte as partições antes de terminar as verificações.** Um `ls` em ponto de montagem desmontado retorna vazio e parece indicar que os arquivos sumiram.

---

Voltar ao [índice do tutorial](../README.md).
