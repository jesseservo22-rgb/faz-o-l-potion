# FAZ O L POTION

<p align="center">
  <strong>RagnaFuture | AutoPot</strong><br>
  Aplicativo de apoio para acionamento automático de poção com base na leitura de HP.
</p>

---

## Sobre o projeto

O **FAZ O L POTION** é um aplicativo para Windows desenvolvido em C# e Windows Forms. Ele acompanha o HP do personagem no cliente do jogo e aciona a tecla de poção configurada quando o limite definido é atingido.

## Recursos

- Monitoramento de HP por leitura de memória usando ponteiros configuráveis.
- Configuração do limite mínimo de HP e da tecla de poção.
- Atalho global para iniciar e pausar o AutoPot.
- Sons de ativação e desativação.
- Atualização dos ponteiros a partir deste repositório, com confirmação antes de substituir a configuração local.
- Interface própria com identidade visual FAZ O L POTION.

## Download

As versões distribuídas serão publicadas na página **[Releases](https://github.com/jesseservo22-rgb/faz-o-l-potion/releases)**.

Baixe o pacote ZIP da versão desejada e extraia **todo o conteúdo** para uma pasta no computador. Não execute o programa de dentro do ZIP.

> O pacote deve manter a estrutura de pastas e arquivos, especialmente `Assets`, `Config` e `Sounds`, junto do executável.

## Instalação e uso

1. Baixe o ZIP na página de Releases, quando houver uma versão publicada.
2. Extraia o ZIP para uma pasta de sua preferência.
3. Abra o RagnaFuture.
4. Execute `FazOLPotion.exe`.
5. Configure o limite de HP, a tecla de poção e o atalho de ativação conforme as opções disponíveis no aplicativo.

## Requisitos

- Windows compatível com aplicativos x86.
- Cliente do RagnaFuture em execução para que o monitoramento possa funcionar.
- Manter os arquivos e pastas distribuídos junto do executável.

O aplicativo é publicado como executável autocontido; não é necessário instalar o runtime do .NET separadamente.

## Atualizações dos ponteiros

O arquivo de configuração remoto fica em:

[`Config/Ponteiros.json`](https://github.com/jesseservo22-rgb/faz-o-l-potion/blob/main/Config/Ponteiros.json)

Ao iniciar, o aplicativo pode verificar se há uma versão mais recente da configuração e solicitar confirmação antes de atualizá-la. A configuração local é utilizada quando não há conexão disponível.

## Aviso

Este projeto é fornecido como está, sem garantia de funcionamento em versões futuras do cliente ou do servidor. O usuário é responsável por verificar e respeitar as regras do servidor em que utiliza o aplicativo.

---

**Repositório oficial:** https://github.com/jesseservo22-rgb/faz-o-l-potion
