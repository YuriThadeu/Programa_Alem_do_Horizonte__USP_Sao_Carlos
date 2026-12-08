← [Voltar ao índice](../README.md)

# 0. A Descaracterização: o que é e o que precisa ser feito

Esta página descreve o processo de descaracterização propriamente dito, que dá nome ao projeto. As demais páginas deste repositório detalham a parte técnica de instalação do sistema operacional, que é apenas uma das etapas.

> **Nota:** os itens marcados com **(confirmar)** dependem de validação junto à coordenação do projeto e ao orientador, e podem variar conforme o convênio firmado entre a instituição e a Receita Federal.

## 0.1. O que significa descaracterizar

Descaracterizar um aparelho apreendido significa remover dele tudo o que o vinculava ao uso ilegal, de modo que possa ser legitimamente reaproveitado. Na prática, isso envolve três dimensões:

| Dimensão | O que é removido | Como |
|---|---|---|
| **Lógica** | Firmware Android original, aplicativos de recepção ilegal de sinal, chaves e credenciais de acesso a serviços de streaming pirata | Sobrescrita completa do armazenamento interno pela imagem Linux (etapas 3 a 5 deste tutorial) |
| **Funcional** | Capacidade de captura e decodificação do sinal irregular | Consequência da remoção do firmware: o sistema Linux instalado não possui os componentes de recepção |
| **Física** | Marcas, logotipos e etiquetas do fabricante irregular na carcaça | Remoção ou cobertura das identificações, e identificação da unidade com etiqueta do projeto |

## 0.2. Contexto institucional

O **Programa Além do Horizonte** é uma iniciativa da Receita Federal do Brasil para dar destinação sustentável a mercadorias apreendidas. Antes do programa, os aparelhos eram destruídos, o que gerava custo para a administração pública e impacto ambiental.

Estima-se que aproximadamente um milhão de aparelhos estejam disponíveis nos depósitos da Receita Federal, o que dá a dimensão do potencial de reaproveitamento.

O fluxo institucional envolve:

1. Apreensão dos aparelhos pela Receita Federal.
2. Destinação a instituição de ensino conveniada, no caso deste repositório a EESC-USP.
3. Descaracterização e instalação de sistema operacional livre pela equipe do projeto.
4. Homologação dos equipamentos doados pela Anatel. **(confirmar o procedimento e quem o executa)**
5. Doação ou uso em atividades de extensão, ensino e inclusão digital.

## 0.3. Etapas práticas por aparelho

### Etapa A: recebimento e registro

Antes de qualquer intervenção técnica, registre a unidade. Sem inventário não há como comprovar a destinação de cada aparelho nem rastrear problemas depois.

Sugestão de campos de registro:

| Campo | Exemplo |
|---|---|
| Identificador interno do projeto | `AH-2026-014` |
| Modelo | BTV11 |
| Número de série ou identificação de fábrica | *(anotar o que estiver na etiqueta)* |
| Lote ou remessa de origem | *(confirmar como o projeto identifica as remessas)* |
| Data de recebimento | |
| SoC identificado | Amlogic S905X3 |
| RAM / eMMC | 2 GB / 16 GB |
| Estado físico | íntegro / carcaça danificada / sem fonte |
| Inicializa pela eMMC? | sim / não *(ver [7. Solução de Problemas](07-troubleshooting.md))* |
| Sistema instalado | Armbian / EducaBox / Batocera |
| Destinação | grupo Egrégora / grupo AMA |

> Recomenda-se manter esse registro em planilha compartilhada da equipe, com uma linha por aparelho.

### Etapa B: verificação de hardware

Confirme o processador, a memória e o estado do aparelho **antes** de instalar o sistema na memória interna, pelo Linux iniciado a partir do pendrive, que não altera a eMMC. O procedimento está em [2. Verificação de Hardware](02-verificacao-hardware.md).

Aparelhos com defeito devem ser separados nesta etapa, antes de consumir tempo de instalação. Registre no inventário o motivo do descarte.

### Etapa C: descaracterização lógica

Esta é a etapa central e corresponde às páginas [3](03-midia-bootavel.md), [4](04-procedimento-boot.md) e [5](05-configuracoes-basicas.md) deste tutorial.

A instalação do sistema Linux **reparticiona e reformata integralmente a memória interna**, o que elimina o firmware Android original e, com ele, todos os aplicativos de recepção ilegal. Não é necessário apagar aplicativos individualmente: a sobrescrita do armazenamento é o que caracteriza a descaracterização lógica.

> **Importante:** nas unidades em que a instalação na memória interna não é possível (ver [7. Solução de Problemas](07-troubleshooting.md)), a descaracterização lógica **não se completa** pela via da eMMC, já que o firmware original permanece parcialmente presente. Nesses casos, é necessário definir com a coordenação qual o procedimento aceito. **(confirmar)**

### Etapa D: descaracterização física

- Remover ou cobrir etiquetas, logotipos e marcas do fabricante irregular na carcaça.
- Aplicar identificação do projeto, com o identificador interno definido na Etapa A.
- Nas unidades que dependem de cartão microSD permanente, aplicar etiqueta indicando que o cartão não deve ser removido.

**(confirmar)** se o convênio exige alguma marcação específica, laudo ou termo assinado.

### Etapa E: preparação para destinação

Neste projeto, as unidades descaracterizadas são destinadas ao uso em dois grupos do IEEE USP São Carlos: o **Egrégora**, que monta um *cluster* de TV Boxes, e o **AMA**, que desenvolve uma gatoeira inteligente com visão computacional. Os dois estão descritos em [9. Projetos e aplicações](09-projetos-e-aplicacoes.md#92-o-projeto-egrégora-em-2026). Os dois grupos vão instalar uma versão do sistema sem interface gráfica, para deixar o aparelho mais otimizado para as aplicações deles ([seção 9.3](09-projetos-e-aplicacoes.md#93-o-grupo-ama)).

- Instalar o sistema adequado ao uso pretendido ([1. Apresentação](01-apresentacao.md) compara as opções).
- Executar o checklist de verificação de [5. Configurações Básicas](05-configuracoes-basicas.md).
- Configurar acesso remoto quando o aparelho for operar como servidor ou nó de rede ([6. Acesso Remoto](06-acesso-remoto.md)).
- Atualizar o inventário com o sistema instalado e a destinação.

## 0.4. Checklist resumido por aparelho

- [ ] Aparelho registrado no inventário com identificador interno
- [ ] Hardware verificado e confirmado como Amlogic S905X3
- [ ] Estado físico avaliado e registrado
- [ ] Memória interna reformatada com imagem Linux
- [ ] Comportamento de inicialização testado e registrado
- [ ] Marcas do fabricante irregular removidas ou cobertas
- [ ] Etiqueta de identificação do projeto aplicada
- [ ] Sistema final instalado conforme a destinação
- [ ] Checklist de verificação da etapa 5 executado
- [ ] Inventário atualizado com sistema e destinação

## 0.5. O que ainda precisa ser definido

Os pontos abaixo não estão documentados neste repositório e dependem de definição institucional:

- Procedimento formal de homologação junto à Anatel e responsável por executá-lo.
- Existência de termo de doação ou laudo de descaracterização a ser assinado por aparelho ou por lote.
- Tratamento das unidades que não completam a descaracterização lógica por limitação de hardware.
- Destino dos aparelhos descartados por defeito, que continuam sendo resíduo eletrônico.

Enquanto esses pontos não forem definidos, recomenda-se manter o inventário completo, que é o que permite reconstruir o histórico de qualquer unidade posteriormente.

---

Próxima etapa: [1. Apresentação do projeto →](01-apresentacao.md)
