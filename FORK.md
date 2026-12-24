# Fork pauloswear/zapfast

Fork pessoal do [crmne/zapfast](https://github.com/crmne/zapfast). Cada
correção é enviada como PR isolado ao upstream; o branch `test-0.22.2-fixes`
junta todas elas sobre o ZapFast 0.22.2 para o build que eu uso no dia a dia
(RPM local no Fedora).

## Branches

| Branch | Conteúdo |
|---|---|
| `main` | Espelho do `crmne/zapfast` `main`, sem commits próprios |
| `test-0.22.2-fixes` | 0.22.2 + todas as correções abaixo (build local) |
| `group-admin-revoke` | PR #995 |
| `fix/audio-sticker-recent-duplicates` | PR #1545 |
| `fix/audio-sticker-keeps-sound` | PR #1546 |
| `fix/audio-sticker-favorite-sound` | PR #1556 (sobre o #1546) |
| `fix/sticker-send-reuses-upload` | PR #1548 |
| `feat/autoplay-animations` | PR #1550 |
| `feat/sticker-send-pop` | PR #1552 |
| `pr-*-screenshots` | Só imagens para descrições de PR (não é para merge) |

Os branches de PR saem do `main` do upstream e não dependem uns dos outros.

## Correções

### Admin apagar mensagem de membro para todos — [#995](https://github.com/crmne/zapfast/pull/995)

**Problema:** num grupo onde sou admin, o menu de mensagens de outros membros
não tinha "Apagar para todos"; era preciso usar o celular.

**Correção:** a mensagem de outro membro sai como revoke de admin
(`RevokeType::Admin`) com o autor identificado pelo LID em grupos endereçados
por LID — com o número de telefone o WhatsApp aceitava, mas não apagava em
lugar nenhum. Usa o fluxo de revoke do upstream, que mostra a mensagem como
apagada na hora e a devolve se o WhatsApp recusar.

**Status:** aceito no `main` do upstream em 24/12/2026, depois da 0.22.2; sai desta
lista na próxima versão. Este build já traz também o ajuste do mantenedor
(8f27230): recusa a exclusão quando o LID do membro é desconhecido.

### Figurinha com som repetida nas Recentes — [#1545](https://github.com/crmne/zapfast/pull/1545)

**Problema:** cada envio de uma figurinha com som adicionava outra cópia dela
às Recentes.

**Causa:** as Recentes diferenciam figurinhas pelo hash da imagem, lido de
`sticker_message`. Figurinha com som guarda a imagem dentro de
`audio_sticker_message`, então o hash não era achado e cada cópia era
identificada pelo próprio caminho de arquivo.

**Correção:** o hash vem de `sticker_of`, que olha dentro desse envelope.

**Status:** incluído na 0.22.2.

### Figurinha enviada sem som — [#1546](https://github.com/crmne/zapfast/pull/1546)

**Problema:** figurinha com som escolhida nas Recentes ou Recebidas chegava
muda para os outros.

**Causa:** o seletor envia só o arquivo `.webp` da imagem.

**Correção:** ao enviar, procura no arquivo de mensagens uma figurinha com a
mesma imagem que tinha som e envia a nova dentro de `audio_sticker_message`
com o mesmo `AudioMessage`, como o WhatsApp faz.

**Status:** fechado; o mantenedor escolheu o #1429. Mantido só neste build.

### Figurinha favorita enviada sem som — [#1556](https://github.com/crmne/zapfast/pull/1556)

**Problema:** figurinha com som adicionada às Favoritas saía muda ao ser
enviada dali.

**Causa:** favoritar copia a imagem para a pasta de favoritas como
`<sha256>.webp`; o #1546 achava o som pelo caminho do arquivo listado em
Recentes/Recebidas, que não é o da cópia.

**Correção:** cada favorita é ligada por hash a uma mensagem com a mesma
imagem (primeiro nas Recentes/Recebidas, depois uma única busca no arquivo,
guardada em memória), preferindo a que tem som.

**Status:** fechado; o mantenedor escolheu o #1429. Mantido só neste build.

### Atraso ao enviar figurinha — [#1548](https://github.com/crmne/zapfast/pull/1548)

**Problema:** depois do clique, a figurinha demorava para aparecer no chat.

**Causa:** cada envio fazia upload da imagem de novo antes de mandar a
mensagem.

**Correção:** se a mesma figurinha foi enviada ou recebida nos últimos 7 dias,
a mensagem reaproveita as referências do arquivo que já está no servidor
(`direct_path`, `media_key` etc.), como o celular faz, e não há upload. Uploads
mais antigos são refeitos, pois o servidor pode já ter apagado o arquivo.

A primeira versão procurava esse upload (e o som, do #1546) varrendo até 2.000
mensagens do arquivo a cada clique, o que custava uns 0,35 s por busca. Agora
a busca lê a mensagem que o seletor já carregou para cada figurinha das
Recentes e Recebidas (mapa `sticker_raws`, preenchido em `emit_stickers`).
Medido com logs: do clique à figurinha no chat caiu de 0,4–1 s para ~6 ms.

**Status:** aberto, em conflito com o `main` por causa do #1427. Neste build vale
também para as Favoritas.

### Animar figurinhas e GIFs sem passar o mouse — [#1550](https://github.com/crmne/zapfast/pull/1550)

**Problema:** figurinhas e GIFs do chat ficavam parados e só animavam com o
mouse em cima.

**Causa:** é proposital no upstream (#29): uma conversa parada não redesenha a
tela, para economizar CPU.

**Correção:** opção **Configurações › Conversas › Reproduzir figurinhas e GIFs
automaticamente**. No PR ela vem desligada (o comportamento do upstream não
muda). Com ela ligada, animam sozinhos enquanto a janela está em foco. O
seletor de figurinhas não muda.

**Diferença no build local:** a opção vem **ligada** por padrão e tem
tradução pt-BR (PRs ao upstream não podem mexer nos arquivos `.po`).

**Status:** recusado (o mantenedor não quer mais opções). Mantido só neste build.

### Animação ao enviar figurinha — [#1552](https://github.com/crmne/zapfast/pull/1552)

**Problema:** o clique numa figurinha não tinha nenhum retorno visual próprio.

**Correção:** a figurinha recém-enviada (ainda pendente, com menos de 10 s)
aparece com 80% do tamanho e cresce até o tamanho normal em 0,18 s. Só o
desenho cresce; o espaço dela no chat não muda, então nada em volta se mexe.

**Status:** recusado (sem animação no upstream). Mantido só neste build.

## PRs anteriores

| PR | Resultado |
|---|---|
| [oxidezap/whatsapp-rust#1871](https://github.com/oxidezap/whatsapp-rust/pull/1871) | Mergeado: chats processados em paralelo na sincronização offline |
| [crmne/fastframe#76](https://github.com/crmne/fastframe/pull/76) | Mergeado: escala do scroll do touchpad no Linux |
| [crmne/zapfast#993](https://github.com/crmne/zapfast/pull/993) | Fechado: o mantenedor corrigiu a velocidade do touchpad no egui (0.22.0) |
| [crmne/zapfast#994](https://github.com/crmne/zapfast/pull/994) | Fechado: o ZapFast passou a usar o whatsapp-rust do upstream, que já tem o #1871 |

O build local também mantém `Scrolling::set_touchpad_scale(2.0)`, porque
mesmo depois do 0.22.0 o touchpad rolava metade do que o Chrome rola nesta
máquina ([#991](https://github.com/crmne/zapfast/issues/991)).

## Build local (RPM no Fedora)

```sh
cd ~/zapfast-local/zapfast
git checkout test-0.22.2-fixes
H=$(git rev-parse --short HEAD)
git archive --prefix=zapfast-fixes/ \
  -o ~/rpmbuild/SOURCES/zapfast-fixes-0.22.2-$H.tar.gz HEAD
# Copiar o último spec, subir o Release e apontar o Source0 para o tarball:
#   ~/rpmbuild/SPECS/zapfast-0.22.2-N-fixes.spec
rpmbuild -bb ~/rpmbuild/SPECS/zapfast-0.22.2-N-fixes.spec
sudo dnf install ~/rpmbuild/RPMS/x86_64/zapfast-0.22.2-N.fixes.fc45.x86_64.rpm
```

Um release novo do ZapFast pelo repositório oficial substitui este pacote e
as correções somem. Nesse caso, rebasear o branch sobre o release novo, tirar
o que já foi mergeado e gerar o RPM de novo. Conferir que o "Apagar para
todos" de admin (#995) continua no menu, porque ele já se perdeu uma vez numa
atualização.

## Screenshots para PRs

O CONTRIBUTING do upstream exige capturas de antes e depois em modo demo para
mudanças visuais, sem commitar mídia no repositório:

```sh
cargo build --features demo
LANG=en_US.UTF-8 ./target/debug/zapfast --demo-shot after-dark.png \
  --demo-page settings --demo-size 1180x1200
```

As imagens vão para um branch órfão `pr-<nome>-screenshots` deste fork e
entram na descrição do PR via `raw.githubusercontent.com`.
