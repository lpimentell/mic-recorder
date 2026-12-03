# Mic Recorder

**Gravador de áudio e vídeo para Android feito para microfones USB** (lapela USB‑C, microfones de mesa e
receptores sem fio que aparecem no celular como "microfone USB").

O app grava **só pelo microfone USB**, nunca pelo microfone do celular, e já entrega o som tratado:
limpeza de ruído, equalização e compressão na hora, sem precisar editar depois.

**[⬇ Baixar a versão mais recente (APK)](https://github.com/lpimentell/mic-recorder/releases/latest)**

<p>
  <img src="imagens/tela-inicial.png" width="24%" alt="Tela inicial">
  <img src="imagens/novo-audio.png" width="24%" alt="Gravador de áudio">
  <img src="imagens/painel-som.png" width="24%" alt="Painel Som">
  <img src="imagens/ajustes-de-som.png" width="24%" alt="Ajustes de som">
</p>

## Para que serve

Muita gente compra um microfone de lapela USB‑C e descobre que o app de câmera do celular trata o som
de qualquer jeito: ganho automático subindo e descendo, ruído de fundo, voz abafada. O Mic Recorder
foi feito para quem grava **voz** com esse tipo de microfone:

- **Vídeos para redes sociais e aulas**: fala para a câmera com o som limpo, direto no MP4.
- **Entrevistas na rua**: redução de ruído para vento, trânsito e ventilador.
- **Reuniões com clientes**: grava a conversa para anotar depois, com as vozes niveladas.
- **Voz e violão**: perfil próprio, sem filtros que estragam o instrumento.

## O que ele faz

- **Medidor sempre visível** no topo e **retorno no fone** (você ouve o que está sendo gravado).
- **Gravador de áudio** com a forma de onda ao vivo: verde normal, amarelo perto do limite, vermelho
  quando o som estoura. Continua gravando com a **tela desligada**.
- **Gravador de vídeo** com câmera em tela cheia, painel discreto (REC, resolução, tempo que ainda cabe,
  bateria) e medidor fino na borda. Usa a melhor resolução que a câmera e o celular aguentam
  (por exemplo 1440p a 30 qps ou 1080p a 60 qps). O áudio do vídeo é o do microfone USB, já tratado.
- **Perfis prontos**: Lapela, Música, Entrevista externa e Reunião. Ajustou? Salve como um perfil seu.
- **Painel "Som"** com quatro controles simples: timbre (encorpado ↔ brilhante), nivelar volume
  (natural, médio, forte), limpeza (desligada, leve, forte) e volume final.
- **Avançado** para quem quer: corte de graves, equalizador, compressor, expansor e limitador.
- Arquivos **WAV** ou **M4A (AAC)** em `Música/MicRecorder`; vídeos **MP4** em `Filmes/MicRecorder`.
  Ouvir, compartilhar e apagar direto pelo app.

## Microfones compatíveis

Qualquer microfone USB que funcione no Android **sem driver** (padrão "USB Audio Class"), ligado no
USB‑C do celular ou por um adaptador OTG. Testado com o **Zcco** (lapela USB‑C, 48 kHz).
Receptores de microfone sem fio com conector USB‑C costumam funcionar do mesmo jeito.

Se a faixa do topo mostrar o nome do seu microfone e o nível mexer quando você fala, ele é compatível.

## Requisitos

- Android 8.0 ou mais novo.
- Um microfone USB (o app não grava sem ele, de propósito).
- Câmera, só para o gravador de vídeo.

## Como instalar

1. Baixe o arquivo `.apk` na [página de versões](https://github.com/lpimentell/mic-recorder/releases/latest),
   direto no celular.
2. Toque no arquivo. Se o Android pedir, permita **"Instalar apps desconhecidos"** para o navegador ou
   para o app de arquivos.
3. Se aparecer **"App não verificado"** (Play Protect), toque em **Mais detalhes → Instalar assim mesmo**.
   O aviso aparece porque o app não está na Play Store; alguns antivírus avisam pelo mesmo motivo.
4. Abra o Mic Recorder, permita **microfone**, **notificações** e, para vídeo, **câmera**.
5. Ligue o microfone USB e fale: a forma de onda deve mexer.

**Para atualizar**, instale a versão nova por cima, sem desinstalar. Seus perfis e ajustes ficam.

## Dicas rápidas

- Teste o nível antes de gravar: os picos devem ficar **abaixo da linha tracejada** (−12 dB).
  Se a barra ficar vermelha, afaste o microfone ou fale mais baixo.
- Lapela: prenda a um palmo da boca, longe da gola que roça.
- Lugar barulhento? Perfil **Entrevista externa** ou Limpeza **Forte**.
- Gravando música, use o perfil **Música**: a redução de ruído confunde o som do violão com ruído.
- Retorno por fone **Bluetooth** atrasa uns 0,2 s (é do próprio fone); com fio não atrasa.

## Privacidade

O Mic Recorder **não tem acesso à internet** (não pede essa permissão). Nada do que você grava sai do
celular, a menos que você mesmo compartilhe. Não há anúncios, contas nem rastreamento.

## Perguntas frequentes

**Grava com o microfone do celular?** Não. É de propósito: o app existe para o microfone USB.

**Funciona com a tela desligada?** O áudio sim. O vídeo só grava com o app aberto.

**Posso gravar vídeo deitado?** Sim: gire o celular antes de começar. A tela fica em pé, o arquivo sai deitado.

**Por que não está na Play Store?** Por enquanto é distribuído só por aqui.

## Problemas e sugestões

Abra uma [issue](https://github.com/lpimentell/mic-recorder/issues) contando o modelo do celular, o
microfone e o que aconteceu.

## Licença

O Mic Recorder é **gratuito para uso pessoal e profissional**, mas o código‑fonte não é aberto. Veja
[LICENCA.md](LICENCA.md). O app usa componentes de terceiros, listados em [TERCEIROS.md](TERCEIROS.md).

Feito por LP Design.
