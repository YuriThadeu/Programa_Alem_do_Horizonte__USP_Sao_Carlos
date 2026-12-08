← [Voltar ao índice](../README.md)

# 8. Batocera: console de jogos retrô

O **Batocera Linux** é uma distribuição especializada em emulação de jogos clássicos, com interface própria pensada para navegação por controle. No projeto, a ideia era usá-lo para dar **atratividade às atividades de divulgação científica**. Na BTV11, porém, a compatibilidade foi **baixa**: o carregamento dos jogos demora muito, e o uso se mostrou pouco viável ([seção 8.6](#86-resultado-do-teste-na-btv11)).

A motivação é que, em visitas como as do projeto Engenharia nas Escolas, um aparelho rodando jogos clássicos atrai a atenção dos estudantes de forma que uma área de trabalho com editor de textos não atrai. A partir daí seria possível conduzir a conversa para os temas que interessam: o que é um sistema embarcado, o que aconteceu com aquele aparelho antes de chegar ali, e por que faz diferença reaproveitá-lo em vez de destruí-lo.

## 8.1. Quando usar o Batocera

| Situação | Sistema recomendado |
|---|---|
| Sala de aula, produção de trabalhos escolares | EducaBox |
| Ensino de Linux, programação, servidores, nós de rede | Armbian |
| Feiras, visitas, atividades de divulgação | **Batocera**, depois de testar o desempenho no aparelho (na BTV11 a compatibilidade foi baixa) |

O Batocera não é voltado a tarefas de produtividade. Não faz sentido instalá-lo em aparelhos destinados a laboratório de informática escolar.

## 8.2. Obtendo a imagem

As imagens oficiais estão em [batocera.org/download](https://batocera.org/download).

A versão usada nos testes do projeto é a 35, para a família de TV Boxes com S905X3 (`tvbox-gen3`), disponível por [download direto](https://updates.batocera.org/tvbox-gen3/stable/last/batocera-s905gen3-tvbox-gen3-35-20220910.img.gz) (`batocera-s905gen3-tvbox-gen3-35-20220910.img.gz`). O mesmo arquivo também está na [Release `imagens-v1`](https://github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos/releases/tag/imagens-v1) deste repositório, com o código SHA-256 para conferência na [etapa 3](03-midia-bootavel.md). Versões mais novas existem, mas ainda não foram testadas na BTV11.

Selecione a build correspondente ao **SoC Amlogic** do aparelho. O BTV11 usa o Amlogic S905X3, da família SM1. A [wiki oficial](https://wiki.batocera.org) mantém a lista atualizada de plataformas suportadas, e vale conferi-la a cada nova versão, já que o suporte a SoCs específicos muda entre releases.

> Assim como nas demais imagens, **não extraia** o arquivo compactado. O BalenaEtcher lê o arquivo diretamente.

## 8.3. Gravação e inicialização

O procedimento é **o mesmo** usado para Armbian e EducaBox, sem diferenças:

1. Gravação da imagem no pendrive ou cartão microSD com o BalenaEtcher, conforme [3. Preparação da Mídia Bootável](03-midia-bootavel.md).
2. Cópia dos arquivos de inicialização e ajuste do `armbianEnv.txt`, conforme [4. Procedimento de Boot](04-procedimento-boot.md).
3. Inicialização pelo botão de reset, conforme a mesma etapa 4.

A observação sobre o DTB continua valendo: o S905X3 pertence à família SM1 e exige `meson-sm1-sei610.dtb`.

## 8.4. Configuração de controles

O Batocera reconhece controles USB e Bluetooth. Na primeira inicialização, a própria interface conduz o mapeamento:

1. Conecte o controle antes de ligar o aparelho, ou durante a tela inicial.
2. Mantenha pressionado qualquer botão até que o sistema detecte o dispositivo.
3. Siga o assistente, pressionando o botão solicitado a cada passo.
4. Botões não utilizados pelo controle podem ser pulados mantendo qualquer botão pressionado.

Recomenda-se, para uso em atividades de campo, levar controles com fio. Controles Bluetooth exigem pareamento e são um ponto adicional de falha em ambiente com pouco tempo de montagem.

## 8.5. Organização das ROMs

Para que os jogos sejam reconhecidos, os arquivos precisam estar nas pastas corretas, uma por plataforma:

```
/roms/nes/
/roms/snes/
/roms/megadrive/
/roms/psx/
/roms/gba/
```

O nome da pasta identifica o emulador que será usado. A lista completa de plataformas suportadas e os nomes de pasta correspondentes estão na [wiki do Batocera](https://wiki.batocera.org).

Depois de copiar as ROMs, atualize a lista de jogos pela própria interface, no menu de opções do sistema, ou reinicie o aparelho.

> **Uso legal do conteúdo.** Distribuir ROMs de jogos comerciais é ilegal, e este repositório não fornece nem indica onde obtê-las. Em atividades institucionais, utilize apenas jogos *homebrew*, títulos de domínio público, ou cópias de mídias das quais a instituição detenha os originais. Existem coletâneas de jogos livres publicadas pela própria comunidade do Batocera, adequadas a uso educacional. Este cuidado é especialmente relevante em um projeto que existe justamente para dar destinação legal a equipamentos apreendidos por violação de direitos autorais.

## 8.6. Resultado do teste na BTV11

O teste no projeto se limitou a instalar o Batocera e carregar jogos de consoles da Nintendo. O sistema instala e inicia, mas **o carregamento dos jogos demora muito**, e o tempo de espera torna o uso pouco viável. Por isso, a compatibilidade do Batocera com a BTV11 foi considerada **baixa**, a menor entre os três sistemas do projeto (a comparação está em [1. Apresentação do projeto](01-apresentacao.md#compatibilidade-com-a-btv11)).

Jogos de outros consoles não foram testados. Antes de levar o Batocera para uma atividade, teste o carregamento dos jogos no próprio aparelho, com antecedência. Testar outros modelos de TV Box é uma das propostas futuras do projeto.

## 8.7. Instalação na memória interna

O procedimento de migração para a eMMC é o mesmo descrito em [5. Configurações Básicas](05-configuracoes-basicas.md), incluindo as mesmas armadilhas.

Vale a mesma ressalva: na BTV11 do projeto a inicialização pela memória interna não funcionou, e o aparelho sempre precisou do cartão microSD para dar o boot. A solução adotada pelo projeto é o cartão microSD permanente. Para o Batocera essa solução é ainda mais conveniente, já que permite manter cartões distintos e converter o mesmo aparelho de estação de trabalho em console de jogos apenas trocando o cartão, conforme a atividade prevista.

---

Voltar ao [índice do tutorial](../README.md).
