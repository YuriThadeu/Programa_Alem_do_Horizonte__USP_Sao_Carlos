← [Voltar ao índice](../README.md) | [← Etapa anterior](00-descaracterizacao.md)

# 1. Apresentação do projeto

![Foto da TV Box BTV11](../images/01-tvbox-btv11.jpg)

## O Programa Além do Horizonte

TV Boxes piratas são frequentemente apreendidas por órgãos de fiscalização por violarem direitos autorais (streaming ilegal de conteúdo). Em geral, esses aparelhos são simplesmente descartados. O **Programa Além do Horizonte**, da Receita Federal, executado na USP São Carlos pela EESC-USP, propõe uma alternativa sustentável: **descaracterizar** esses dispositivos — removendo firmware, marcas e qualquer vínculo com o uso ilegal original — e devolvê-los à sociedade como **minicomputadores educacionais** de baixo custo.

## O hardware: TV Box BTV11

O modelo utilizado neste tutorial é a **BTV11**, equipada com o processador:

- **SoC:** Amlogic S905X3 (família SM1)
- **Arquitetura:** ARM Cortex-A55, quad-core
- **GPU:** Mali-G31
- **Memória:** geralmente 2 GB ou 4 GB de RAM
- **Armazenamento:** eMMC interna (8 GB, 16 GB ou 32 GB, variando por unidade)

Antes de reaproveitar cada aparelho, é importante confirmar essas especificações — o passo a passo para isso está na próxima etapa: [Verificação de Hardware](02-verificacao-hardware.md).

## Três destinos possíveis

Depois de descaracterizada, cada TV Box recebe um novo sistema operacional Linux, de acordo com o uso pretendido:

### Armbian
Distribuição Linux (baseada em Debian) otimizada para placas com processadores ARM embarcados, como as TV Boxes Amlogic. Ideal para quem quer:
- Aprender Linux e linha de comando
- Programar (Python, C, Node.js, etc.)
- Montar pequenos servidores (web, DNS, arquivos)
- Projetos de eletrônica embarcada (GPIO, automação)

### EducaBox
Um projeto derivado do Armbian, mantido pela comunidade [educabox](https://github.com/educabox/educabox), já configurado com ambiente gráfico e aplicativos voltados para uso em sala de aula (navegador, suíte de escritório, ferramentas educacionais). Ideal para:
- Escolas públicas que precisam de computadores funcionais de baixo custo
- Laboratórios de informática com poucos recursos
- Projetos de inclusão digital

### Batocera
Distribuição Linux dedicada à emulação de consoles e computadores antigos, que inicia direto em uma interface de jogos operada por controle. No projeto, é usada em atividades de divulgação científica e extensão, como as do Engenharia nas Escolas (EnE). Usa o mesmo procedimento de gravação e boot dos outros dois sistemas e tem página própria: [8. Batocera](08-batocera.md).

## O que você vai encontrar neste tutorial

As próximas etapas cobrem, em ordem, todo o processo prático:

- **Etapa 2:** conferir se o hardware está íntegro, pelo terminal do Linux iniciado a partir do pendrive
- **Etapa 3:** baixar a imagem escolhida e gravá-la em um pendrive ou cartão microSD
- **Etapa 4:** fazer a TV Box iniciar a partir dessa mídia
- **Etapa 5:** migrar o sistema para a memória interna (eMMC) e configurar o usuário
- **Etapa 6:** habilitar o acesso remoto (SSH) e instalar pacotes básicos

E, fora da sequência principal:

- **[7. Solução de problemas](07-troubleshooting.md):** o que fazer quando algo dá errado, em especial no boot pela eMMC
- **[8. Batocera](08-batocera.md):** a TV Box como console de jogos retrô
- **[9. Projetos e aplicações](09-projetos-e-aplicacoes.md):** o que já foi feito com as TV Boxes e ideias de uso em escolas

Siga para a próxima etapa: [2. Verificação de Hardware →](02-verificacao-hardware.md)
