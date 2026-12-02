# ZeroSquad

**Tela, arquivos, chat de texto e voz indo direto de um PC para o outro.**
Sem servidor, sem abrir portas no roteador, sem conta.

[**Baixar para Windows**](https://github.com/carlossaldanha/zerosquad/releases/latest/download/ZeroSquad-windows-x64.zip) · [Página do projeto](https://carlossaldanha.github.io/zerosquad/)

---

## O que é

Um aplicativo para Windows 10/11 (64 bits) que roda sem instalador: extrai, abre, e
dois computadores com o mesmo código de sala passam a compartilhar:

| Recurso | Como funciona |
|---|---|
| **Tela** | Transmite o monitor inteiro ou uma janela específica, codificado em H.264 no encoder de hardware (GPU). |
| **Arquivos** | Arrastar e soltar (ou escolher) envia pelo mesmo canal P2P, com destino escolhido. |
| **Chat de texto** | Painel fixo na lateral direita da janela, com autor, hora, não lidas e Enter para enviar. |
| **Chat de voz** | Áudio em um stream P2P separado da tela, com cancelamento de eco/ruído do próprio WebRTC **mais** um filtro de graves e uma porta de ruído em quatro níveis, ajustáveis ao vivo. Volume individual por participante. |
| **Gravação** | Grava a transmissão, uma janela, uma área marcada com o mouse ou o quadro de alguém. |
| **Atualização** | O próprio app baixa a versão nova, substitui a pasta atual e reabre. |

## Como funciona

1. Baixe o ZIP e extraia nos dois PCs.
2. Abra o `ZeroSquad.exe` nos dois.
3. Em **Ajustes**, digite o mesmo código de sala uma vez — ele fica salvo.
4. Compartilhe a tela, arraste arquivos, escreva no chat da direita e clique em **Entrar na voz**.

A mídia vai direto entre os computadores (WebRTC/DTLS). Só o "aperto de mão" inicial
passa por um relay público de sinalização — o conteúdo não.

## O que tem neste repositório

```
index.html   → a página do projeto (GitHub Pages)
README.md    → este arquivo
releases     → o aplicativo empacotado (ZeroSquad-windows-x64.zip)
```

O código do aplicativo é distribuído pelos *releases*; este repositório hospeda a
página de download.

## Limites conhecidos

- Windows 10/11 64 bits. Não há versão para macOS/Linux.
- O chat de texto não tem histórico: as mensagens vivem na sessão. Quem entra depois
  não recebe o que já passou (a malha P2P é viva, não é um mural).
- A voz usa WebRTC sem servidor TURN. Em rede muito restritiva (NAT simétrico sem
  UPnP) o P2P pode não conectar — e aí a tela também não passa.
- Compartilhar a tela **com áudio do sistema** enquanto se fala na voz pode gerar eco
  (o próprio loopback captura a voz que sai da caixa). Use fone.

## Versão

**0.2.0** — primeira versão com chat de texto e chat de voz.
A [0.1.0](https://github.com/carlossaldanha/zerosquad/releases) era só a base P2P
(tela, arquivos, gravação).