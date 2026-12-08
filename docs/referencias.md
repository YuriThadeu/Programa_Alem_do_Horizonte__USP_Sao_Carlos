← [Voltar ao índice](../README.md)

# Referências e Fontes Oficiais

Este tutorial foi construído com base nas fontes oficiais e materiais de apoio listados abaixo.

## Repositório deste projeto

- **Programa Além do Horizonte — USP São Carlos:**
  [github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos](https://github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos)
- **Imagens de sistema testadas na BTV11** (Armbian 23.8.1, EducaBox 23.8.1 e Batocera 35), sem modificações:
  [Release `imagens-v1`](https://github.com/YuriThadeu/Programa_Alem_do_Horizonte__USP_Sao_Carlos/releases/tag/imagens-v1)

## EducaBox

- **Tutorial oficial de instalação (live, pendrive e cartão SD):**
  [github.com/educabox/educabox — instalacao-educabox-live.md](https://github.com/educabox/educabox/blob/main/instalacao/instalacao-educabox-live.md#init-pendrive-sdcard)
- **Download das imagens:** tabela "Download Educabox [Armbian]" no mesmo [tutorial oficial](https://github.com/educabox/educabox/blob/main/instalacao/instalacao-educabox-live.md). A BTV11 usa a imagem da linha BTV11/HTV7/PLAY TV (S905X3).
- **Repositório principal:**
  [github.com/educabox/educabox](https://github.com/educabox/educabox)
- **Responsáveis:** Instituto Federal de Mato Grosso do Sul (IFMS), com o CRC Dourados e o IFMaker do Campus Ponta Porã. Contato pelo site do [IFMS](https://www.ifms.edu.br).

## Armbian

- **Organização Armbian no GitHub:**
  [github.com/armbian](https://github.com/armbian)
- **Repositório de build (imagens e scripts de compilação):**
  [github.com/armbian/build](https://github.com/armbian/build)
- **Arquivo de imagens para TV Boxes Amlogic (Aml-s9xx-box):**
  [armbian.lv.auroradev.org/archive/aml-s9xx-box/archive](https://armbian.lv.auroradev.org/archive/aml-s9xx-box/archive/). A versão 23.8.1 usada nos testes não está mais nesse arquivo; veja a observação na [etapa 3](03-midia-bootavel.md).
- **Site oficial:** [armbian.com](https://www.armbian.com/)

## Batocera

- **Download das imagens oficiais:**
  [batocera.org/download](https://batocera.org/download)
- **Imagem testada na BTV11 (versão 35, família `tvbox-gen3`):**
  [download direto](https://updates.batocera.org/tvbox-gen3/stable/last/batocera-s905gen3-tvbox-gen3-35-20220910.img.gz)
- **Wiki oficial:** [wiki.batocera.org](https://wiki.batocera.org)

## Materiais técnicos de apoio

- **Caderno Google Colab com procedimentos de descaracterização e instalação em TV Box:**
  [colab.research.google.com — caderno do projeto](https://colab.research.google.com/drive/12H454cBhw3xDux9VxbK3AEj3Q7kZd-gj?usp=sharing#scrollTo=rv1p0uRff4W9)
- **WikiCheetah — referência técnica de TV Box:**
  [wikicheetah.readthedocs.io — API TV Box](https://wikicheetah.readthedocs.io/en/latest/api.html#tvbox)
- **Como criar uma cópia completa de um sistema Linux (Diolinux):** útil para replicar uma TV Box já configurada.
  [diolinux.com.br — cópia completa do Linux](https://diolinux.com.br/sistemas-operacionais/como-criar-uma-copia-completa-do-linux.html)
- Manual técnico interno de instalação para processadores S905X2 e S905X3 (equipe EducaBox, compilação 06/2024), usado como base para os comandos e nomes de arquivo descritos neste tutorial.

## Vídeos de apoio

Do Canal TI Bizurado ([youtube.com/canaltibizurado](https://www.youtube.com/canaltibizurado)):

- **Crie seu próprio Linux — TV Box:**
  [youtube.com/watch?v=8Ch7nUBiQa0](https://www.youtube.com/watch?v=8Ch7nUBiQa0)
- **Instalando Linux na TV Box:**
  [youtube.com/watch?v=-jCgbhX5NNU](https://www.youtube.com/watch?v=-jCgbhX5NNU&t=13s)
- **Como identificar o modelo da sua TV Box para instalar Linux:**
  [youtube.com/watch?v=Cj0RDDGlK8Q](https://www.youtube.com/watch?v=Cj0RDDGlK8Q)
- **Ativando o Wi-Fi na TV Box:**
  [youtube.com/watch?v=HeAM9UGqIRs](https://www.youtube.com/watch?v=HeAM9UGqIRs)

De outros canais:

- **Instalação do Armbian em TV Boxes S905X3 (em inglês, canal Yi2018):**
  [youtube.com/watch?v=nETXagKHYGI](https://www.youtube.com/watch?v=nETXagKHYGI)

## Outras instituições e comunidade

Grupos que também trabalham com TV Boxes apreendidas ou com Linux em TV Box. O material é de terceiros: confira o modelo e o processador antes de seguir qualquer um deles.

- **IFMS — EducaBox:** veja a seção [EducaBox](#educabox) acima.
- **IFCE — tutorial de instalação em TV Box:**
  [documento no Google Docs](https://docs.google.com/document/d/1wpf9S-ugOTH1QaCAkxDHtoXg76YUsnlfELArQFwIKoo/edit)
- **UEMG — arquivos para a TV Box TX-6:**
  [pasta no OneDrive da UEMG](https://uemgedu-my.sharepoint.com/:f:/g/personal/sergio_junior_uemg_br/Eir86jZoWgFLkQuoaEeXpB8Bdt2RVckZNJ-fAyiIDvg5hA?e=Vvlife)
- **Imagem Armbian preparada pelo Prof. Elder** (autor do caderno Colab citado acima):
  [arquivo no Google Drive](https://drive.google.com/file/d/1t94qk6aXMK88nJIjy2SslVlKb2jPGHF3/view?usp=sharing)
- **CEFET Varginha:** instituição por meio da qual chegou ao projeto o contato com o Programa Além do Horizonte.

## Outros modelos de TV Box (não testados neste projeto)

> **Atenção:** os materiais abaixo são para **outros processadores** (Allwinner e Rockchip, principalmente). **Não use** essas imagens ou ferramentas na BTV11. Estão aqui para quem recebeu aparelhos de outros modelos.

- **Armbian na H6+ (S905X):**
  [lnrd.dev — instalação do Armbian na H6](https://www.lnrd.dev/extensao/tv-box/instalacao-do-armbian-na-h6/)
- **Linux em TV Box com RK322X (MXQ e similares), canal VegaData:**
  [youtube.com/watch?v=R0zjwQG2iE4](https://www.youtube.com/watch?v=R0zjwQG2iE4&t=20s)
- **Multitool para RK3228:**
  [arquivo no Google Drive](https://drive.google.com/file/d/16yNsujDBgWsPuNQEeaV4qOnVNQ7y67Fk/view?usp=drivesdk)
- **Armbian mínimo para RK3318:**
  [arquivo no Google Drive](https://drive.google.com/file/d/118O-ZZJwy6FUPWjAU5ykGYFtGHv0ctpt/view?usp=drivesdk)
- **Arquivos para a TV Box TX-9:**
  [pasta no Google Drive](https://drive.google.com/drive/folders/1-9vITyW6YR108NPtJNEoBxQ7q0mCHidw)
- **O que saber antes de instalar uma ROM em MXQ, MX9 e MXQ-PRO 4K, canal foco tecnologia:**
  [youtube.com/watch?v=lopTfjl4qp4](https://www.youtube.com/watch?v=lopTfjl4qp4)
- **imgRePackerRK, para desmontar e remontar firmwares Rockchip (fórum XDA):**
  [forum.xda-developers.com — imgRePackerRK](https://forum.xda-developers.com/t/tool-imgrepackerrk-rockchips-firmware-images-unpacker-packer.2257331/page-17)
- **Armbian para TV Boxes com RK322x (fórum do Armbian):**
  [forum.armbian.com — tópico 12656](https://forum.armbian.com/topic/12656-csc-armbian-for-rk322x-tv-boxes/)

## Notícias sobre o programa

- **Anatel e Além do Horizonte transformam receptores de TV piratas em minicomputadores para escolas** (Anatel):
  [gov.br/anatel](https://www.gov.br/anatel/pt-br/assuntos/noticias/anatel-e-alem-do-horizonte-transformam-receptores-de-tv-piratas-em-minicomputadores-para-escolas)
- **Projeto Além do Horizonte, da Receita Federal, destina minicomputadores originados de TV Box piratas a instituições de ensino de todo o país** (Sindireceita):
  [sindireceita.org.br](https://sindireceita.org.br/noticias/sindicato/151477-projeto-alem-do-horizonte-da-receita-federal-destina-minicomputadores-originados-de-tv-box-piratas-a-instituicoes-de-ensino-de-todo-pais)
- **21º Prêmio de Criatividade e Inovação da Receita Federal** (e-book da Receita Federal, 2022), citado na proposta do projeto ao edital PUB:
  [ea.ufba.br](https://ea.ufba.br/wp-content/uploads/2023/08/E-book-B_21-premio_ret.pdf)
- **Divulgação na mídia:** reportagens e vídeos sobre a descaracterização de TV Boxes em outras instituições do programa, em especial no IFSP, campus Salto, reunidos em [divulgacao-na-midia.md](divulgacao-na-midia.md).

## Escrita científica e documentação

Materiais utilizados na produção da documentação e dos relatórios do projeto.

- **Programa de Escrita Científica da USP São Carlos:**
  [escritacientifica.sc.usp.br](https://escritacientifica.sc.usp.br)
- **Escola de Pesquisadores:**
  [youtube.com/@escoladepesquisadores](https://www.youtube.com/@escoladepesquisadores)

## Materiais internos do projeto

- **Pasta do Google Drive** com imagens, scripts e arquivos de apoio:
  [Drive do projeto](https://drive.google.com/drive/folders/1I87ltaU_g0cA1aZQSU-Xps61Qm0HB6x6)

## Ferramentas utilizadas

- [BalenaEtcher](https://etcher.balena.io/) — gravação da imagem no pendrive ou cartão SD
- [PuTTY](https://www.putty.org/) — cliente SSH para Windows
- [FileZilla](https://filezilla-project.org/) — transferência de arquivos por FTP/SFTP

## Projetos relacionados

- **Engenharia nas Escolas (EnE)** — projeto de extensão do ramo estudantil IEEE USP São Carlos, que leva demonstrações científicas e orientação acadêmica a escolas públicas.
- **Egrégora** — projeto do IEEE USP São Carlos que utiliza TV Boxes para construir um *cluster* de computadores, aplicando conceitos de sistemas embarcados e redes, com meta de expansão para Computação de Alto Desempenho (HPC) e treinamento distribuído de IA. A documentação deste repositório serve como base de replicação para os nós do *cluster*. O resumo das atividades de 2026, enviado pela equipe do grupo, está em [9. Projetos e aplicações](09-projetos-e-aplicacoes.md#92-o-projeto-egrégora-em-2026). Materiais citados pelo grupo:
  - Harris, S. L.; Harris, D. M. *Digital Design and Computer Architecture: ARM Edition*. Morgan Kaufmann, 2016 — base do estudo de Assembly ARM.
  - [CPUlator](https://cpulator.01xz.net/) — simulador online de processadores, usado para testar o código Assembly.
  - [Tailscale](https://tailscale.com/) — rede privada usada para o acesso remoto às TV Boxes.
- **AMA** — grupo do IEEE USP São Carlos que desenvolve uma gatoeira inteligente com visão computacional, em parceria com o grupo Gatos do C2. Junto com o Egrégora, é um dos destinos das TV Boxes descaracterizadas por este projeto ([9. Projetos e aplicações](09-projetos-e-aplicacoes.md#93-o-grupo-ama)).

## Imagens de terceiros usadas no README

- **Área de trabalho do Armbian:** imagem de divulgação do projeto [Armbian](https://www.armbian.com/).
- **Área de trabalho do EducaBox:** repositório do [EducaBox](https://github.com/educabox/educabox), arquivo [`imagens/EDUCABOX/1.png`](https://github.com/educabox/educabox/blob/main/imagens/EDUCABOX/1.png).
