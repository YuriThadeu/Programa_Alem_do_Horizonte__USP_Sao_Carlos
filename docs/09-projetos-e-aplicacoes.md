← [Voltar ao índice](../README.md)

# 9. Projetos e aplicações

As etapas anteriores transformam a TV Box em um minicomputador Linux. Esta página reúne o que o projeto já fez com esses aparelhos, os grupos que vão usá-los (Egrégora e AMA), os programas que valem a pena instalar e ideias de uso em escolas e em outros projetos de extensão.

## 9.1. O que já foi feito no projeto

| Aplicação | Sistema | Como foi feita | Onde está documentado |
|---|---|---|---|
| Servidor de arquivos na rede local | Armbian / EducaBox | Acesso por SSH com o PuTTY e transferência de arquivos por FTP com o FileZilla, com ajustes de firewall. A rede cabeada foi preferida porque o Wi-Fi se mostrou lento. | [6. Acesso remoto](06-acesso-remoto.md) |
| Acesso remoto gráfico | Armbian | Controle da área de trabalho pelo AnyDesk a partir de outro computador. | — |
| Uso escolar básico | EducaBox | Navegação com o Firefox, planilhas e textos no LibreOffice e primeiros programas em Python pelo terminal. | Esta página |
| Console de jogos retrô | Batocera | Instalação e teste com jogos de consoles da Nintendo. O carregamento dos jogos demorou muito, e a compatibilidade com a BTV11 ficou baixa. | [8. Batocera](08-batocera.md#86-resultado-do-teste-na-btv11) |
| Continuidade no Egrégora | Armbian | O projeto foi transferido ao grupo Egrégora, do ramo estudantil IEEE USP São Carlos, que usa a documentação deste repositório como base. Em 2026, o grupo configurou o acesso remoto em rede via Tailscale e estudou Assembly ARM. | [Seção 9.2](#92-o-projeto-egrégora-em-2026) |

![LibreOffice Calc aberto no EducaBox em uma BTV11 do projeto](../images/09-educabox-libreoffice.jpg)

## 9.2. O projeto Egrégora em 2026

O Egrégora, do ramo estudantil IEEE USP São Carlos, recebeu o acervo deste projeto com o objetivo de montar um *cluster* de computadores com TV Boxes, aplicando conceitos de sistemas embarcados e redes. O resumo do ano, enviado pela equipe do grupo em dezembro de 2026, diz:

> Conduzido por uma equipe de aproximadamente 15 membros, o projeto explorou conceitos de sistemas embarcados, redes e computação paralela a partir do reaproveitamento de unidades de TV Box. Embora apenas uma das duas unidades obtidas estivesse funcional, a equipe configurou com sucesso o acesso remoto em rede via Tailscale. No primeiro semestre, os estudos dividiram-se entre Assembly, Redes Neurais e Programação de Alto Desempenho (HPC); no segundo semestre, os esforços concentraram-se na frente de Assembly, mantendo a continuidade assegurada para 2027.
>
> — Grupo Egrégora, IEEE USP São Carlos (resumo das atividades de 2026)

Na frente de Assembly, a equipe passou a estudar a arquitetura ARM pelo livro *Digital Design and Computer Architecture: ARM Edition*, de Sarah e David Harris, testando o código no simulador [CPUlator](https://cpulator.01xz.net/). Segundo o grupo, a escolha destravou o trabalho: como cada arquitetura tem o seu próprio Assembly, entender a ARM a fundo foi o que permitiu escrever e testar código sabendo o que ele faz.

Para 2027, o plano é transformar esse estudo em uma apostila, apresentá-la em um *trainee* de uma semana para os novos integrantes e retomar o projeto de um jogo escrito em Assembly. O grupo tem hoje uma TV Box em funcionamento (a outra está danificada), então a montagem do *cluster* depende de novas unidades. A documentação deste repositório continua sendo a base para preparar cada uma delas.

## 9.3. O grupo AMA

As TV Boxes descaracterizadas por este projeto têm como destino o uso em dois grupos do IEEE USP São Carlos: o Egrégora, descrito na seção anterior, e o AMA.

O AMA desenvolve conhecimento e tecnologia para ajudar grupos de animais. O projeto atual é uma **gatoeira inteligente**: um comedouro que identifica cada gato por visão computacional, coleta dados de saúde da população no uso diário e funciona como gatoeira nos períodos de resgate para vacinação ou cuidados especiais. O trabalho é feito em parceria com o grupo extracurricular Gatos do C2, que cuida dos gatos que vivem na universidade.

Segundo o relatório do grupo de 2026, o primeiro semestre foi dedicado a idealizar o projeto, revisar o código de identificação dos gatos e modelar a gatoeira em 3D. No segundo semestre, em 7 reuniões, o grupo definiu a mecânica da parte central do comedouro, que será impressa em 3D com filamento PLA, e a posição das câmeras, o que levou a uma estrutura mais robusta para resistir aos ataques dos gatos. Para 2027, estão previstos a compra do hardware de processamento, das câmeras e do circuito que aciona a gatoeira e libera a comida, o primeiro protótipo e os testes em campo.

**Uso sem interface gráfica nos dois grupos.** O Egrégora e o AMA vão instalar nas TV Boxes uma versão do sistema sem interface gráfica, para deixar o aparelho mais otimizado para as aplicações deles. A escolha combina com o que o projeto observou: com interface gráfica, mesmo o EducaBox, o sistema de maior compatibilidade, pede uso conservador, e o Armbian fica bem lento ([comparação](01-apresentacao.md#compatibilidade-com-a-btv11)). Para esse tipo de uso, a TV Box também se mostra promissora. Este tutorial usa as imagens com interface gráfica e não cobre a versão sem ela.

## 9.4. O que já vem no EducaBox

A imagem do EducaBox chega pronta para uso em sala de aula, sem instalar nada. Segundo o [repositório oficial](https://github.com/educabox/educabox), ela traz:

- **LibreOffice** (editor de texto, planilha e apresentações)
- **Firefox** (navegador)
- **VLC** (reprodutor de vídeo e áudio)
- Explorador de arquivos, bloco de notas, visualizador de imagens e visualizador de PDF
- Terminal (Terminator)

Para uso escolar comum, isso basta. Dos três sistemas testados, o EducaBox foi o de maior compatibilidade com a BTV11: abre os aplicativos com velocidade um pouco melhor e permite acessar a internet de forma conservadora, sem muitas abas abertas ao mesmo tempo. Antes de instalar outros programas, confira se eles cabem na memória da BTV11 (2 GB de RAM na maioria das unidades): abrir muitos programas ao mesmo tempo deixa o sistema lento.

## 9.5. Software educacional para instalar

Os programas abaixo estão nos repositórios oficiais do Debian Bookworm, a mesma base do Armbian 23.8.1 e do EducaBox, e têm versão para processadores ARM de 64 bits (`arm64`). Eles se instalam com `apt`, como qualquer pacote.

> **Ainda não testados na BTV11.** A disponibilidade foi conferida nos repositórios do Debian, mas o desempenho na TV Box não foi medido. Ao testar um deles, registre o resultado nesta tabela.

| Programa | Pacote | Para que serve | Faixa sugerida |
|---|---|---|---|
| GCompris | `gcompris-qt` | Coleção de atividades: alfabetização, matemática, ciências, lógica | Ensino fundamental I |
| Tux Paint | `tuxpaint` | Desenho para crianças | Educação infantil e fundamental I |
| TuxMath | `tuxmath` | Jogo de operações matemáticas | Ensino fundamental I |
| KTurtle | `kturtle` | Introdução à programação com a "tartaruga" (estilo Logo) | Ensino fundamental II |
| Kalzium | `kalzium` | Tabela periódica interativa | Ensino médio |
| Stellarium | `stellarium` | Planetário: céu em tempo real | Todas |
| Thonny | `thonny` | Editor de Python simples, pensado para iniciantes | Ensino médio e técnico |

Para instalar, por exemplo, o GCompris e o Thonny:

```bash
sudo apt update
sudo apt install -y gcompris-qt thonny
```

Programas que dependem de aceleração gráfica, como o Stellarium, podem ficar lentos na GPU Mali-G31. Scratch e GeoGebra não têm versão adequada para `arm64` nos repositórios do Debian; a alternativa é usar a versão de cada um no navegador, que depende de conexão com a internet e também não foi testada na BTV11.

## 9.6. Ideias de projetos

Ideias de uso para as TV Boxes. Nenhuma delas foi implementada pelo projeto até agora.

- **Servidor de arquivos da escola.** Uma TV Box ligada ao roteador por cabo, com acesso por SSH ([etapa 6](06-acesso-remoto.md)), guarda materiais de aula acessíveis por toda a rede local.
- **Laboratório de programação de baixo custo.** Várias TV Boxes com Thonny e o terminal, para aulas de Python e de Linux.
- **Ponto de leitura de sensores (IoT).** A TV Box como central que recebe dados de sensores pela rede. Existe a pretensão de aplicar a ideia, no futuro, ao monitoramento em instituições de longa permanência para idosos (quedas, vazamento de gás, fumaça e horários de medicação), mas não há trabalho em andamento nessa frente.
- **Console retrô em feiras e mostras.** O [Batocera](08-batocera.md) como porta de entrada para conversar sobre sistemas embarcados e reaproveitamento de hardware. Na BTV11 o carregamento dos jogos foi muito lento, então a ideia depende de testar outros modelos de TV Box.
- **Cluster didático.** Seguindo o exemplo do Egrégora, poucas TV Boxes em rede já bastam para demonstrar processamento distribuído.

## 9.7. Outras instituições e comunidade

Outras instituições também trabalham com TV Boxes apreendidas. O IFMS (responsável pelo EducaBox), o IFCE e a UEMG publicam tutoriais e imagens, e foi pelo CEFET Varginha que chegou ao projeto o contato com o programa. Os links para os tutoriais, imagens e notícias sobre o programa estão em [Referências: outras instituições e comunidade](referencias.md#outras-instituições-e-comunidade).

Se você reproduziu este tutorial em outra instituição ou fez um projeto com as TV Boxes, abra uma *issue* no repositório contando o que fez, para que o projeto seja incluído nesta página.

Voltar ao [índice do tutorial](../README.md).
