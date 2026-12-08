← [Voltar ao índice](../README.md) | [← Etapa anterior](05-configuracoes-basicas.md)

# 6. Acesso Remoto e Pacotes Básicos

Com o sistema já rodando a partir da eMMC, a última etapa é habilitar o acesso remoto via **SSH** e instalar pacotes essenciais, deixando a TV Box pronta para uso no dia a dia — seja como servidor (Armbian) ou como estação de trabalho escolar (EducaBox).

## 6.1. Habilitando o SSH

Na maioria das imagens Armbian/EducaBox, o serviço SSH já vem instalado, mas pode estar desabilitado. No terminal da própria TV Box, execute:

```bash
sudo systemctl enable --now ssh
```

Esse comando habilita o serviço SSH para iniciar automaticamente com o sistema e o ativa imediatamente.

## 6.2. Descobrindo o endereço IP

Para se conectar remotamente, você precisa saber o IP da TV Box na rede local:

```bash
hostname -I
```

ou, para mais detalhes:

```bash
ip a
```

Anote o endereço IPv4 exibido (algo como `192.168.0.XX`).

## 6.3. Instalando pacotes básicos

Ainda no terminal da TV Box, atualize a lista de pacotes e o sistema:

```bash
sudo apt update && sudo apt upgrade -y
```

Alguns pacotes úteis para deixar o ambiente pronto para uso geral:

```bash
sudo apt install -y htop nano git curl wget unzip
```

> No caso do EducaBox, verifique se os aplicativos educacionais (navegador, suíte de escritório) já estão presentes antes de instalar pacotes adicionais — a imagem já vem pré-configurada para uso escolar.

## 6.4. Conectando via SSH a partir de outro computador

A partir de outro computador na mesma rede, conecte-se usando o usuário criado na etapa 5 e o IP anotado no passo 6.2:

**Linux/macOS (terminal):**
```bash
ssh usuario@192.168.0.XX
```

**Windows (PuTTY):**
1. Abra o PuTTY.
2. Em **Host Name (or IP address)**, digite o IP da TV Box.
3. Mantenha a porta padrão **22** e o tipo de conexão **SSH**.
4. Clique em **Open** e, na janela de terminal, informe o usuário e a senha criados anteriormente.

## Conclusão

Com o SSH habilitado e os pacotes básicos instalados, a TV Box BTV11 está oficialmente transformada em um minicomputador funcional, pronto para uso educacional ou como pequeno servidor — completando o ciclo de descaracterização sustentável proposto pelo **Programa Além do Horizonte**.

Para ver o que já foi feito com as TV Boxes do projeto e ideias de uso em escolas, consulte [9. Projetos e aplicações](09-projetos-e-aplicacoes.md).

Voltar ao [índice do tutorial](../README.md).
