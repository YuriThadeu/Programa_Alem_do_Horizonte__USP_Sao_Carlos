# Programa Além do Horizonte — USP São Carlos

<p align="center">
  <a href="https://www.usp.br/"><img src="images/logo-usp.png" alt="Universidade de São Paulo (USP)" height="60"></a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://eesc.usp.br/"><img src="images/logo-eesc.png" alt="Escola de Engenharia de São Carlos (EESC-USP)" height="60"></a>
</p>

[![Licença: GPLv3](https://img.shields.io/badge/licen%C3%A7a-GPLv3-blue.svg)](LICENSE)
[![SoC: Amlogic S905X3](https://img.shields.io/badge/SoC-Amlogic%20S905X3-orange.svg)](docs/02-verificacao-hardware.md)
[![Sistemas: Armbian, EducaBox e Batocera](https://img.shields.io/badge/sistemas-Armbian%20%7C%20EducaBox%20%7C%20Batocera-green.svg)](docs/03-midia-bootavel.md)
[![Idioma: português](https://img.shields.io/badge/idioma-portugu%C3%AAs-lightgrey.svg)](#sumário-do-tutorial)

![Foto da TV Box BTV11](images/01-tvbox-btv11.jpg)

## Sobre o projeto

O **Programa Além do Horizonte** é uma iniciativa da Receita Federal, em parceria com a Anatel, que destina TV Boxes piratas apreendidas a instituições de ensino. Em vez de descartar esses equipamentos, o programa os **descaracteriza** e os transforma em **minicomputadores educacionais**, reaproveitando o hardware para fins didáticos e de inclusão digital.

Na USP São Carlos, o programa é executado como projeto de extensão na Escola de Engenharia de São Carlos (EESC-USP). Este repositório documenta, em formato de tutorial, o processo de descaracterização e de instalação de sistemas operacionais Linux nesses dispositivos:

| Sistema | Objetivo | Público-alvo | Compatibilidade na BTV11 |
|---|---|---|---|
| **[Armbian](https://www.armbian.com/)** | Uso geral, servidores e programação | Estudantes e entusiastas de eletrônica/computação | Média |
| **[EducaBox](https://github.com/educabox/educabox)** | Ambiente escolar pronto para uso | Escolas públicas e projetos de inclusão digital | Alta |
| **[Batocera](https://batocera.org/download)** | Emulação de jogos clássicos | Atividades de divulgação científica e extensão | Baixa |

**Compatibilidade com a BTV11.** O EducaBox foi o sistema que melhor funcionou no aparelho: abre os aplicativos com velocidade um pouco melhor e permite acessar a internet de forma conservadora, sem muitas abas abertas ao mesmo tempo. O Armbian instala e roda, mas fica bem lento. O Batocera foi testado só na instalação e com jogos de consoles da Nintendo, e o carregamento dos jogos demora tanto que o uso se mostrou pouco viável. Detalhes em [1. Apresentação do projeto](docs/01-apresentacao.md#compatibilidade-com-a-btv11).

<details>
<summary><strong>Como são as áreas de trabalho do Armbian e do EducaBox (imagens de terceiros)</strong></summary>

![Área de trabalho XFCE do Armbian, com o menu de aplicativos aberto](images/terceiros-armbian-desktop.jpg)

*Armbian com a interface XFCE, a mesma das imagens testadas. Fonte: imagem de divulgação do projeto [Armbian](https://www.armbian.com/), com o sistema em esloveno.*

![Área de trabalho do EducaBox, com os atalhos dos aplicativos e os logotipos das instituições parceiras](images/terceiros-educabox-desktop.jpg)

*EducaBox. Fonte: repositório do [EducaBox](https://github.com/educabox/educabox), arquivo [`imagens/EDUCABOX/1.png`](https://github.com/educabox/educabox/blob/main/imagens/EDUCABOX/1.png), em tamanho reduzido.*

Estas duas imagens não foram feitas na BTV11. As demais fotos e prints do tutorial são do próprio projeto.

</details>

### Hardware utilizado

- **Modelo:** BTV11 (TV Box apreendida, descaracterizada)
- **Processador:** Amlogic S905X3 (SoC SM1)
- **DTB correto:** `meson-sm1-sei610.dtb`

> Armbian e EducaBox usam a mesma base (Armbian, kernel 6.1.50, Debian Bookworm) e o mesmo processo de instalação — o EducaBox é, essencialmente, uma imagem Armbian pré-configurada para uso escolar. Por isso, o passo a passo abaixo serve para ambos, com observações pontuais onde o processo diverge. O Batocera segue o mesmo procedimento de gravação e boot, e tem página própria por ter finalidade distinta.

## Visão geral do processo

```mermaid
flowchart LR
    A[TV Box apreendida] --> B[0. Descaracterização]
    B --> D[3. Gravação da mídia]
    D --> E[4. Boot pela mídia externa]
    E --> C[2. Verificação de hardware no Linux]
    C --> F{Qual sistema?}
    F -->|Armbian ou EducaBox| G[5. Instalação na eMMC]
    F -->|Batocera| J[8. Batocera]
    G --> H{Iniciou sem a mídia?}
    H -->|Sim| I[6. Acesso remoto e pacotes]
    H -->|Não| K[microSD permanente]
    K --> I
    I --> L[9. Projetos e aplicações]
```

## Pré-requisitos

- TV Box BTV11 (Amlogic S905X3) descaracterizada
- Computador com Windows, Linux ou macOS
- Pendrive ou cartão microSD (mínimo 8 GB, recomendado 16 GB)
- Cabo HDMI, teclado, mouse e acesso à rede (Ethernet ou Wi-Fi)
- [BalenaEtcher](https://etcher.balena.io/) instalado
- Imagem do sistema desejado (Armbian, EducaBox ou Batocera): as versões testadas na BTV11 estão na [Release `imagens-v1`](https://github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos/releases/tag/imagens-v1) deste repositório, e a [etapa 3](docs/03-midia-bootavel.md) traz os links diretos, as fontes originais e os códigos para conferir o download

## Sumário do tutorial

0. [A descaracterização: o que é e o que precisa ser feito](docs/00-descaracterizacao.md)
1. [Apresentação do projeto](docs/01-apresentacao.md)
2. [Verificação de hardware](docs/02-verificacao-hardware.md)
3. [Preparação da mídia bootável](docs/03-midia-bootavel.md)
4. [Procedimento de boot](docs/04-procedimento-boot.md)
5. [Configurações básicas e instalação na eMMC](docs/05-configuracoes-basicas.md)
6. [Acesso remoto e pacotes básicos](docs/06-acesso-remoto.md)
7. [Solução de problemas](docs/07-troubleshooting.md)
8. [Batocera: console de jogos retrô](docs/08-batocera.md)
9. [Projetos e aplicações](docs/09-projetos-e-aplicacoes.md)

Arquivos auxiliares:

- [docs/armbianEnv-exemplo.txt](docs/armbianEnv-exemplo.txt) — modelo do arquivo de configuração de boot
- [docs/referencias.md](docs/referencias.md) — fontes oficiais, outras instituições e materiais de apoio
- [docs/divulgacao-na-midia.md](docs/divulgacao-na-midia.md) — reportagens e vídeos sobre a descaracterização de TV Boxes em outras instituições do programa
- [images/README.md](images/README.md) — lista das fotos e prints do tutorial e créditos das imagens de terceiros

## Observação importante sobre a inicialização

Na BTV11 usada no projeto, **não foi possível instalar o sistema para iniciar direto da memória interna (eMMC)**: o aparelho sempre precisou de um cartão microSD para dar o boot e carregar o sistema. A unidade completou todo o procedimento de instalação com todas as verificações aprovadas, incluindo a gravação do u-boot confirmada por MD5, e ainda assim não iniciou sem a mídia externa. Em outros modelos de TV Box a instalação direta na memória interna é possível, mas o projeto só teve acesso ao modelo BTV11.

A causa provável é o bloqueio de escrita nas partições de hardware da eMMC (`mmcblk2boot0` e `mmcblk2boot1`), onde os SoCs Amlogic costumam ler o bootloader. Nesses casos, a recomendação do projeto é **manter um cartão microSD de 16 GB permanentemente instalado no aparelho** como mídia de inicialização. A solução é confiável, de baixo custo e simplifica a manutenção em ambiente escolar.

O procedimento completo de instalação na eMMC, o checklist de verificação e a configuração com cartão permanente estão descritos em [5. Configurações básicas e instalação na eMMC](docs/05-configuracoes-basicas.md) e [7. Solução de problemas](docs/07-troubleshooting.md).

## Situação atual

O que já foi feito:

- Procedimento completo de gravação, boot e instalação documentado e testado na BTV11 com Armbian e EducaBox.
- Armbian e EducaBox testados como servidor de arquivos na rede local (SSH com PuTTY e FTP com FileZilla) e com acesso remoto gráfico pelo AnyDesk.
- EducaBox testado em uso escolar básico: navegação na internet, LibreOffice e programação em Python pelo terminal.
- Compatibilidade dos sistemas avaliada na BTV11: alta no EducaBox, média no Armbian e baixa no Batocera.
- Batocera instalado e testado com jogos de consoles da Nintendo. O carregamento dos jogos é muito lento, e por isso o uso na BTV11 se mostrou pouco viável.
- Apresentação do projeto pelo EnE na Escola Estadual Fúlvio Morganti, em Ibaté-SP, em 18 de setembro de 2026, para cerca de 40 estudantes, com a TV Box rodando o EducaBox e o LibreOffice.
- Falha de boot pela eMMC investigada, documentada e contornada com o microSD permanente.
- Projeto transferido ao grupo Egrégora, do IEEE USP São Carlos, que usa esta documentação como base. Em 2026, o grupo configurou o acesso remoto em rede via Tailscale e estudou Assembly ARM, com continuidade prevista para 2027 ([resumo do Egrégora](docs/09-projetos-e-aplicacoes.md#92-o-projeto-egrégora-em-2026)).
- Destino definido para os aparelhos descaracterizados: uso nos grupos Egrégora e AMA, ambos do IEEE USP São Carlos ([sobre o AMA](docs/09-projetos-e-aplicacoes.md#93-o-grupo-ama)).

Próximos passos:

- Os grupos Egrégora e AMA vão instalar nas TV Boxes uma versão do sistema sem interface gráfica, para deixar o aparelho mais otimizado para as aplicações deles. Para esse tipo de uso, a TV Box também se mostra promissora ([seção 9.3](docs/09-projetos-e-aplicacoes.md#93-o-grupo-ama)).
- Testar outros modelos de TV Box. O projeto só teve acesso à BTV11, e em outros modelos a instalação direta na memória interna é possível.

## Conclusões do projeto

- **Computadores de placa única para projetos na universidade e na comunidade.** Depois de descaracterizada, a TV Box passa a funcionar como um computador de placa única (SBC, do inglês *single-board computer*), da mesma categoria da Raspberry Pi: um aparelho pequeno e barato que roda um Linux completo. No projeto, a mesma BTV11 serviu como estação de estudo, servidor de arquivos e base para um *cluster*. Por essa versatilidade, o projeto conclui que vale divulgar o uso de SBCs no desenvolvimento de projetos dentro da universidade, como já fazem os grupos Egrégora e AMA, e em ações com a comunidade.
- **Reaproveitamento de hardware para educação e extensão.** Equipamentos apreendidos, que antes seriam destruídos, e equipamentos em desuso podem virar ferramentas de ensino e de extensão à comunidade. O reaproveitamento reduz o descarte de lixo eletrônico e amplia, com custo baixo, o acesso a computadores em escolas e projetos sociais. Este repositório documenta o processo para que outras instituições possam repeti-lo.
- **O uso define o sistema.** Com interface gráfica, a BTV11 atende ao uso escolar básico com o EducaBox, o sistema de maior compatibilidade; o Armbian fica lento, e o Batocera não se mostrou viável para jogos. Sem interface gráfica, como os grupos Egrégora e AMA vão usá-la, a TV Box se mostra promissora para aplicações dedicadas.

## Relatórios do projeto

Relatórios entregues ao Programa Unificado de Bolsas (PUB-USP), um para cada etapa do projeto:

- [Relatório da 1ª etapa (agosto de 2025)](relatorios/relatorio-1-2025.pdf): instalação e avaliação do Armbian, do EducaBox e do Batocera na BTV11.
- [Relatório da 2ª etapa (dezembro de 2026)](relatorios/relatorio-2-2026.pdf): apresentação no Engenharia nas Escolas, documentação técnica deste repositório e transferência do projeto ao grupo Egrégora.

## Equipe e instituições

- **Execução:** Escola de Engenharia de São Carlos (EESC-USP), Departamento de Engenharia Elétrica e de Computação (SEL)
- **Orientação:** Prof Dr Pedro de Oliveira Conceição Junior, do Departamento de Engenharia Elétrica e de Computação (SEL) da Escola de Engenharia de São Carlos (EESC-USP)
- **Bolsista:** [@YuriThadeu](https://github.com/YuriThadeu), com bolsa do Programa Unificado de Bolsas (PUB-USP)
- **Programa:** Além do Horizonte, da Receita Federal, com participação da Anatel

Outras instituições que publicam material sobre o mesmo tema estão listadas em [Links úteis](#links-úteis).

## Links úteis

### Sistemas operacionais

- **Imagens testadas na BTV11:** [Release `imagens-v1`](https://github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos/releases/tag/imagens-v1) deste repositório (Armbian 23.8.1, EducaBox 23.8.1 e Batocera 35)
- **Armbian:** [site oficial](https://www.armbian.com/) · [GitHub](https://github.com/armbian) · [repositório de build](https://github.com/armbian/build)
- **EducaBox:** [repositório](https://github.com/educabox/educabox) · [tutorial oficial de instalação](https://github.com/educabox/educabox/blob/main/instalacao/instalacao-educabox-live.md)
- **Batocera:** [site oficial](https://batocera.org/) · [wiki](https://wiki.batocera.org)

### Ferramentas

- [BalenaEtcher](https://etcher.balena.io/): gravação da imagem no pendrive ou cartão SD
- [PuTTY](https://www.putty.org/): cliente SSH para Windows
- [FileZilla](https://filezilla-project.org/): transferência de arquivos por FTP/SFTP
- [Tailscale](https://tailscale.com/): rede privada para acesso remoto, usada pelo grupo Egrégora
- [CPUlator](https://cpulator.01xz.net/): simulador online de processadores, usado pelo Egrégora para testar Assembly ARM

### Tutoriais e materiais de apoio

- [Caderno Google Colab do Prof. Elder](https://colab.research.google.com/drive/12H454cBhw3xDux9VxbK3AEj3Q7kZd-gj?usp=sharing#scrollTo=rv1p0uRff4W9): procedimentos de descaracterização e instalação em TV Box
- [WikiCheetah](https://wikicheetah.readthedocs.io/en/latest/api.html#tvbox): referência técnica de TV Box
- [Tutorial do IFCE](https://docs.google.com/document/d/1wpf9S-ugOTH1QaCAkxDHtoXg76YUsnlfELArQFwIKoo/edit): instalação de Linux em TV Box
- [Diolinux](https://diolinux.com.br/sistemas-operacionais/como-criar-uma-copia-completa-do-linux.html): como criar uma cópia completa de um sistema Linux

### Vídeos

- [Canal TI Bizurado](https://www.youtube.com/canaltibizurado):
  [Crie seu próprio Linux — TV Box](https://www.youtube.com/watch?v=8Ch7nUBiQa0) ·
  [Instalando Linux na TV Box](https://www.youtube.com/watch?v=-jCgbhX5NNU) ·
  [Como identificar o modelo da sua TV Box](https://www.youtube.com/watch?v=Cj0RDDGlK8Q) ·
  [Ativando o Wi-Fi na TV Box](https://www.youtube.com/watch?v=HeAM9UGqIRs)
- [Instalação do Armbian em TV Boxes S905X3](https://www.youtube.com/watch?v=nETXagKHYGI) (em inglês, canal Yi2018)

### Outras instituições e comunidade

- **IFMS:** responsável pelo [EducaBox](https://github.com/educabox/educabox) · [site](https://www.ifms.edu.br)
- **IFCE:** [tutorial de instalação em TV Box](https://docs.google.com/document/d/1wpf9S-ugOTH1QaCAkxDHtoXg76YUsnlfELArQFwIKoo/edit)
- **UEMG:** [arquivos para a TV Box TX-6](https://uemgedu-my.sharepoint.com/:f:/g/personal/sergio_junior_uemg_br/Eir86jZoWgFLkQuoaEeXpB8Bdt2RVckZNJ-fAyiIDvg5hA?e=Vvlife)

<details>
<summary><strong>Outros modelos de TV Box (não testados neste projeto, não use na BTV11)</strong></summary>

- [Armbian na H6+ (S905X)](https://www.lnrd.dev/extensao/tv-box/instalacao-do-armbian-na-h6/)
- [Linux em TV Box com RK322X (MXQ e similares)](https://www.youtube.com/watch?v=R0zjwQG2iE4&t=20s), canal VegaData
- [O que saber antes de instalar uma ROM em MXQ, MX9 e MXQ-PRO 4K](https://www.youtube.com/watch?v=lopTfjl4qp4), canal foco tecnologia
- [Arquivos para a TV Box TX-9](https://drive.google.com/drive/folders/1-9vITyW6YR108NPtJNEoBxQ7q0mCHidw)
- [imgRePackerRK](https://forum.xda-developers.com/t/tool-imgrepackerrk-rockchips-firmware-images-unpacker-packer.2257331/page-17), para firmwares Rockchip (fórum XDA)
- [Armbian para TV Boxes com RK322x](https://forum.armbian.com/topic/12656-csc-armbian-for-rk322x-tv-boxes/) (fórum do Armbian)

</details>

### Notícias sobre o programa

- [Anatel e Além do Horizonte transformam receptores de TV piratas em minicomputadores para escolas](https://www.gov.br/anatel/pt-br/assuntos/noticias/anatel-e-alem-do-horizonte-transformam-receptores-de-tv-piratas-em-minicomputadores-para-escolas) (Anatel)
- [Projeto Além do Horizonte, da Receita Federal, destina minicomputadores originados de TV Box piratas a instituições de ensino](https://sindireceita.org.br/noticias/sindicato/151477-projeto-alem-do-horizonte-da-receita-federal-destina-minicomputadores-originados-de-tv-box-piratas-a-instituicoes-de-ensino-de-todo-pais) (Sindireceita)
- [21º Prêmio de Criatividade e Inovação da Receita Federal](https://ea.ufba.br/wp-content/uploads/2023/08/E-book-B_21-premio_ret.pdf) (e-book da Receita Federal, 2022)

### Divulgação na mídia

Reportagens e vídeos sobre a descaracterização de TV Boxes em outras instituições do programa, em especial no IFSP, campus Salto. Alguns destaques:

- [Projeto transforma equipamentos usados para piratear sinal de TV em minicomputadores](https://g1.globo.com/sp/sorocaba-jundiai/noticia/2022/05/22/projeto-transforma-equipamentos-usados-para-piratear-sinal-de-tv-em-minicomputadores.ghtml) (g1 Sorocaba e Jundiaí, 2022)
- [Aparelhos piratas de sinal de TV são transformados em minicomputadores](https://www.youtube.com/watch?v=p4zfDNugqHA) (vídeo da TV Sorocaba SBT)
- [Projeto Bem-te-vi: campus Salto participa da entrega de mais 1.500 aparelhos de TV Box descaracterizados](https://slt.ifsp.edu.br/index.php/component/content/article/58-destaques/1963-projeto-bem-te-vi-campus-salto-participa-da-entrega-de-mais-1-500-aparelhos-de-tv-box-descaracterizados) (IFSP Salto)

A lista completa, com 18 notícias e vídeos, está em [docs/divulgacao-na-midia.md](docs/divulgacao-na-midia.md).

A lista completa, com descrições e os materiais citados pelo grupo Egrégora, está em [docs/referencias.md](docs/referencias.md).

## Licença

Este projeto é distribuído sob a licença [GPLv3](LICENSE).

## Créditos

Conteúdo técnico baseado no manual de instalação da equipe [EducaBox](https://github.com/educabox/educabox) e nos repositórios oficiais do [Armbian](https://github.com/armbian). Veja todas as fontes em [docs/referencias.md](docs/referencias.md).

Os logotipos da USP e da EESC pertencem às respectivas instituições. As duas imagens de terceiros, na seção "Sobre o projeto", trazem a fonte na legenda.
