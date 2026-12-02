# ZeroSquad

**Tela, arquivos, chat com imagens e voz indo direto de um PC para o outro.**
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
| **Chat de texto** | Painel fixo na lateral direita, com autor, hora, contador de não lidas e Enter para enviar. |
| **Imagens e anexos no chat** | Cole ou arraste uma imagem e ela aparece na conversa. Arquivo vira cartão com nome, tamanho e botão **Baixar** — nada cai no disco de ninguém sem clique. |
| **Histórico compartilhado** | A conversa fica salva no app e converge entre os participantes: quem entra depois recebe o que perdeu, e quem já estava recebe o que o novato tinha de mais antigo, tudo reordenado pela hora. |
| **Editar e apagar** | O autor corrige o texto depois de enviado e apaga a mensagem para toda a sala. A exclusão vira marca d'água e não volta no próximo sync. |
| **Links** | URL no texto vira link clicável e abre no navegador do sistema, não dentro do app. |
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
- O histórico guarda as últimas 800 mensagens em cada participante; anexos não
  entram no histórico (só o descritor), ficam em `%APPDATA%\ZeroSquad\anexos\`.
- Não há limite de tamanho para enviar ou baixar anexo. Imagem acima de 128 MB não
  abre na tela (memória do renderer): o app oferece baixar o arquivo.
- Um anexo só pode ser baixado se **alguém na sala** ainda tiver os bytes (quem
  enviou, ou quem já baixou). Se todos que tinham saírem, o cartão avisa que está
  indisponível.
- Editar e apagar é autorizado pelo identificador do autor, mas não há
  autenticação de autoria: a confiança é a sala.
- A voz usa WebRTC sem servidor TURN. Em rede muito restritiva (NAT simétrico sem
  UPnP) o P2P pode não conectar — e aí a tela também não passa.
- Compartilhar a tela **com áudio do sistema** enquanto se fala na voz pode gerar eco
  (o próprio loopback captura a voz que sai da caixa). Use fone.

## Versão

**0.3.1** — anexo do chat sem limite de tamanho (o envio vai em blocos lidos do
disco) e transferência interrompida não vira arquivo truncado.
A [0.3.0](https://github.com/carlossaldanha/zerosquad/releases/tag/v0.3.0) trouxe
imagens, anexos sob demanda, histórico sincronizado, edição e exclusão; a
[0.2.0](https://github.com/carlossaldanha/zerosquad/releases/tag/v0.2.0) o chat de
texto e a voz; a [0.1.0](https://github.com/carlossaldanha/zerosquad/releases/tag/v0.1.0)
era só a base P2P (tela, arquivos, gravação).