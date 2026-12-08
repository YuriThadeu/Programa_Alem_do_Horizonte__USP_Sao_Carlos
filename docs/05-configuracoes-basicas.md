← [Voltar ao índice](../README.md) | [← Etapa anterior](04-procedimento-boot.md)

# 5. Configurações Básicas e Instalação na eMMC

Nesta etapa o sistema (Armbian ou EducaBox) já está rodando **a partir do pendrive**. O objetivo agora é configurar o usuário inicial e migrar a instalação para a memória interna (eMMC) da TV Box, para que ela ligue sozinha, sem depender da mídia externa.

> **Na BTV11 do projeto, a instalação na eMMC não funcionou.** Mesmo com todas as verificações aprovadas, o aparelho só iniciou com o cartão microSD ([estudo de caso](07-troubleshooting.md#77-estudo-de-caso-btv11-que-não-inicia-pela-emmc)). O procedimento continua documentado para quem trabalhar com outras unidades ou outros modelos de TV Box. Se a sua caixa também não iniciar pela eMMC, use o [cartão microSD permanente](07-troubleshooting.md#78-solução-recomendada-cartão-microsd-permanente).

> **Leia antes de começar.** Este procedimento tem quatro armadilhas que fazem a instalação falhar de forma silenciosa, sem mensagem de erro. Elas estão sinalizadas ao longo do texto com o marcador **⚠** e detalhadas em [7. Solução de Problemas](07-troubleshooting.md). Pular essas verificações custa horas de retrabalho.

## 5.1. Primeira inicialização

1. Aguarde o ambiente desktop (XFCE) carregar completamente.
2. Caso o sistema solicite, siga o assistente inicial para criar um **usuário** e definir uma **senha**.
3. Confirme o idioma do teclado e o fuso horário, se solicitado.

## 5.2. ⚠ Verificar onde o `/boot` está montado

**Esta é a verificação mais importante de toda a etapa.**

O pendrive e a eMMC têm partições com **rótulos idênticos** (`BOOT_EMMC` e `ROOT_EMMC`). Como o `fstab` do sistema monta o `/boot` por rótulo, o Linux pode acabar montando em `/boot` a partição da **eMMC** em vez da do pendrive. Se o script de instalação rodar nessa condição, ele lê os arquivos de boot de dentro do próprio disco que está apagando, e a instalação termina incompleta sem avisar.

Confira:

```bash
df -h /boot
```

O resultado precisa mostrar a partição do **pendrive**, normalmente `/dev/sda1`:

```
Sist. Arq.  Tam.  Usado  Disp.  Uso%  Montado em
/dev/sda1   488M   81M   408M   17%   /boot
```

Se aparecer `/dev/mmcblk2p1` (a eMMC), corrija antes de prosseguir. **Só continue quando aparecer `/dev/sda1`.**

<details>
<summary><strong>Apareceu <code>/dev/mmcblk2p1</code>? Veja como corrigir</strong></summary>

```bash
sudo umount /boot
```
```bash
sudo mount /dev/sda1 /boot
```
```bash
df -h /boot
```

> Se o `mount` exibir a mensagem `(hint) your fstab has been modified, but systemd still uses the old version`, ignore. É um aviso, não um erro, e não afeta o procedimento. Não é necessário rodar `systemctl daemon-reload`.

</details>

## 5.3. Localizar o script de instalação

> **Atenção:** processadores Amlogic **não são compatíveis** com o utilitário padrão `armbian-install` do Armbian oficial. Utilize sempre o script específico descrito abaixo.

O script acompanha a imagem, mas a localização varia conforme a versão. Procure nos dois lugares possíveis:

```bash
ls -l /boot/install-aml.sh
```
```bash
sudo ls -l /root/ | grep -iE 'aml|install'
```

Nas imagens EducaBox e Armbian 23.8.1 para Aml-s9xx-box, o script fica em **`/boot/install-aml.sh`**. Se ele não aparecer em nenhum dos dois lugares, provavelmente a imagem gravada não é uma build para Amlogic: confira o arquivo baixado na [etapa 3](03-midia-bootavel.md) antes de continuar. Mesmo que o comando `armbian-install` exista no sistema, não o use, pelo motivo explicado no aviso acima.

## 5.4. Executar a instalação

Abra o terminal **Terminator** e execute, gravando a saída num arquivo de log para consulta posterior:

```bash
sudo bash /boot/install-aml.sh 2>&1 | tee ~/instalacao.log
```

Se o script perguntar qual é a placa ou qual DTB usar, escolha a opção correspondente ao **S905X3**, ou seja, `meson-sm1-sei610.dtb`.

### ⚠ A etapa `Copy USR` parece travada, mas não está

Em determinado ponto o script imprime `Copy USR` e aparenta congelar. Essa linha corresponde à cópia da pasta `/usr`, que tem entre 3 e 4 GB distribuídos em milhares de arquivos pequenos. O script **não exibe barra de progresso**, e em eMMC de TV Box a operação leva de **10 a 40 minutos**.

**Não interrompa.** Interromper aqui é a causa mais comum de instalação pela metade.

<details>
<summary><strong>Como acompanhar o progresso da cópia</strong></summary>

Abra uma segunda aba do Terminator com `Ctrl+Shift+T` e execute periodicamente:

```bash
df -h | grep mmcblk2
```

O valor da coluna "Usado" precisa crescer entre uma execução e outra. Se ficar parado por mais de 45 minutos, aí sim considere travamento.

</details>

A instalação terminou quando aparecer:

```
********************************
Sistema Instalado na memoria eMMC
********************************
```

Avisos como `tar: var/lib/BrlAPI/0: soquete ignorado` e `rm: não foi possível remover '/ddbr/install/usr/bin/ddbr'` são normais e podem ser ignorados.

## 5.5. Checklist de verificação antes de desligar

**Execute todas as verificações abaixo antes do `poweroff`.** Descobrir um problema depois de desligar significa refazer todo o ciclo de boot pelo pendrive.

Monte as duas partições da eMMC:

```bash
sudo mkdir -p /mnt/bootemmc /mnt/rootemmc
```
```bash
sudo mount /dev/mmcblk2p1 /mnt/bootemmc
```
```bash
sudo mount /dev/mmcblk2p2 /mnt/rootemmc
```

### Verificação 1: o u-boot foi gravado na eMMC

```bash
sudo dd if=/dev/mmcblk2 bs=1 count=444 2>/dev/null | md5sum
```
```bash
sudo dd if=/boot/u-boot-s905x2-s922 bs=1 count=444 2>/dev/null | md5sum
```

**Esperado:** os dois códigos idênticos. Se forem diferentes, veja [7. Solução de Problemas](07-troubleshooting.md).

### Verificação 2: arquivos de boot presentes na eMMC

```bash
ls /mnt/bootemmc/
```

**Esperado:** `Image`, `uInitrd`, `initrd.img-*`, `dtb`, `extlinux`, `armbianEnv.txt` e `emmc_autoscript`.

### ⚠ Verificação 3: o `rootdev` aponta para a eMMC

```bash
grep -E 'rootdev|fdtfile' /mnt/bootemmc/armbianEnv.txt
```

**Esperado:**

```
fdtfile=amlogic/meson-sm1-sei610.dtb
rootdev=/dev/mmcblk2p2
```

É comum o script deixar aqui o UUID da partição do **pendrive**. Nesse caso a caixa carrega o kernel da eMMC e depois fica esperando indefinidamente por um disco que não existe, resultando em tela travada sem mensagem de erro (o parâmetro `rootwait` do kernel não tem timeout).

<details>
<summary><strong>O <code>rootdev</code> mostra um UUID? Veja como corrigir</strong></summary>

```bash
sudo sed -i 's|^rootdev=.*|rootdev=/dev/mmcblk2p2|' /mnt/bootemmc/armbianEnv.txt
```
```bash
grep rootdev /mnt/bootemmc/armbianEnv.txt
```

Usar o caminho do dispositivo em vez do UUID é mais robusto neste contexto e elimina o risco de erro ao transcrever 36 caracteres. Confirme também que existe **apenas uma** linha `rootdev=` ativa, sem `#` na frente.

</details>

### Verificação 4: o DTB configurado existe no disco

```bash
ls /mnt/bootemmc/dtb/amlogic/ | grep sm1
```

O arquivo indicado na linha `fdtfile=` precisa constar nessa lista. Algumas versões do script selecionam a variante `meson-sm1-sei610-ethfix.dtb`, que é válida para o S905X3.

<details>
<summary><strong>O arquivo apontado não existe? Troque para o padrão</strong></summary>

```bash
sudo sed -i 's|^fdtfile=.*|fdtfile=amlogic/meson-sm1-sei610.dtb|' /mnt/bootemmc/armbianEnv.txt
```

</details>

### Verificação 5: o sistema está completo na eMMC

```bash
sudo du -sh /mnt/rootemmc
```
```bash
ls /mnt/rootemmc
```

**Esperado:** aproximadamente 5 GB e as pastas `bin`, `etc`, `home`, `lib`, `usr`, `var`.

### Verificação 6: o `fstab` da eMMC

```bash
cat /mnt/rootemmc/etc/fstab
```

**Esperado:** uma linha `/dev/root  /  ext4` e outra `LABEL=BOOT_EMMC  /boot  vfat`.

## 5.6. Desligar e testar

Somente após as seis verificações:

```bash
sudo sync
```
```bash
sudo umount /mnt/bootemmc
```
```bash
sudo umount /mnt/rootemmc
```
```bash
sudo poweroff
```

Aguarde o desligamento completo. Remova o pendrive, desconecte o cabo de energia, aguarde alguns segundos e religue. **Não** pressione o botão de reset desta vez.

## 5.7. Como interpretar o resultado

| O que aparece na tela | Diagnóstico |
|---|---|
| Logotipo e o sistema carrega | Instalação concluída. Confirme com `df -h /`, deve mostrar `/dev/mmcblk2p2`. |
| Logotipo aparece e a tela congela | O u-boot funciona, mas o kernel não encontrou a raiz. Revise a Verificação 3. |
| Tela totalmente preta, sem logotipo | O bootloader não foi carregado. Veja [7. Solução de Problemas](07-troubleshooting.md). |

Se a caixa não iniciar, ela **não está perdida**. O boot por pendrive com o botão de reset continua funcionando independentemente do estado da eMMC, porque os SoCs Amlogic priorizam a mídia USB nesse modo. Basta repetir o procedimento da [etapa 4](04-procedimento-boot.md) para voltar a ter acesso ao sistema.

## Próximo passo

Com o sistema instalado e funcionando, siga para: [6. Acesso Remoto e Pacotes →](06-acesso-remoto.md)

Se encontrou problemas nesta etapa, consulte [7. Solução de Problemas](07-troubleshooting.md).
