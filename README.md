# Pokémon Gym Master League

Jogo-manager de ginásio Pokémon: monte seu elenco, assine Vínculos, use o mercado e o caça-talentos, dispute as temporadas dos Juniores e jogue as partidas MD3 com combate automático. Funciona no celular e no computador.

## 🎮 Jogar

**https://jnzin.github.io/pokemongml/**

É só abrir o link. O progresso fica salvo no próprio navegador (até 5 saves).

> **Obs. sobre o save:** ele é **local** — cada aparelho/navegador tem o seu, e o save **não** passa de um pro outro. Seu progresso e o do seu amigo são separados.

## ✏️ Como editar o jogo (pro bunitolol)

O jogo inteiro é **um arquivo só**: o `index.html` (HTML + CSS + JavaScript juntos). Tem dois jeitos de mudar:

### Jeito 1 — Pelo Claude, direto no GitHub (recomendado)

O app do Claude já está **instalado neste repositório**, então o Claude consegue **ler, editar e publicar (commit)** sozinho — você não precisa copiar e colar arquivo nenhum. É só:

1. Abrir o **Claude** (conectado à sua conta do GitHub).
2. Pedir a mudança em português — ex.: *"no repositório pokemongml, deixa a vida inicial dos Pokémon em 120"*.
3. O Claude edita o `index.html` e publica no `main`. Espere ~1 minuto e recarregue o jogo pra ver.

Na primeira vez, cole o **"Prompt pronto pro Claude"** (mais abaixo) pra dar todo o contexto de uma vez.

> Se der erro de permissão, o Claude precisa **reconectar o GitHub**. É por aqui: https://claude.ai/customize/connectors?auth_start=github&auth_start_force=1

### Jeito 2 — Na mão, pelo site do GitHub (reserva)

Se preferir fazer você mesmo, ou se a conexão do Claude estiver fora:

1. Peça pro Claude o `index.html` **completo e atualizado** (do `<!DOCTYPE html>` até o `</html>`, sem cortar nem resumir nada).
2. Abra o editor: **https://github.com/jnzin/pokemongml/edit/main/index.html** → clique no texto → Ctrl+A, Delete → cole a versão nova.
3. Clique no botão verde **Commit changes** com uma mensagem curta do que mudou.
4. Espere ~1 minuto e recarregue o link do jogo.

> 💡 O arquivo é grande (~8.600 linhas), e às vezes a IA **corta** arquivo grande. Pra mudanças pequenas, é mais seguro pedir só o **trecho** que muda e trocar à mão. Se colar o arquivo inteiro, confira que ele começa em `<!DOCTYPE html>` **e termina em** `</html>`.

## 📏 Regras (valem sempre)

- **Pegue sempre a versão mais nova** antes de mexer — o Jonas também edita o `index.html`.
- **Avise o Jonas** antes de subir uma mudança, pra vocês dois não editarem o mesmo arquivo ao mesmo tempo (um acaba sobrescrevendo o outro).
- **Nunca** apague o trabalho do outro nem reescreva o histórico (nada de *force push*).
- Mantenha tudo **num arquivo só** (`index.html`) e os comentários **em português**.

## 🤖 Prompt pronto pro Claude (cole na primeira vez)

```text
Oi Claude! Você vai me ajudar a editar um joguinho de Pokémon que fica no GitHub. Me guie de forma simples — não manjo de git nem de programação.

CONTEXTO
- Minha conta no GitHub é "Bunitolol" (sou colaborador do repositório, com permissão de escrita).
- Repositório: https://github.com/jnzin/pokemongml
- O jogo é UM único arquivo "index.html" (HTML + CSS + JavaScript juntos), sem build e sem bibliotecas externas. As imagens ficam na pasta assets/ — não precisa mexer nelas.
- O jogo roda em: https://jnzin.github.io/pokemongml/
- O app do Claude já está instalado neste repositório, então você consegue ler, editar e publicar (commit) direto.
- Tem um arquivo CLAUDE.md no repositório com as regras — leia antes de mexer.

COMO TRABALHAR
1. Sempre pegue a versão MAIS RECENTE do index.html antes de editar (o Jonas, dono do repo, também mexe nele).
2. Quando eu pedir uma mudança, edite só o que eu pedir, mantenha os comentários em português e as seções do arquivo (CONFIG DE CORES, VISUAL, TELAS, MOTOR, INÍCIO), e publique (commit) no branch main com uma mensagem curta.
3. NUNCA use force push nem reescreva o histórico. NUNCA apague o trabalho do Jonas.
4. Me avise quando publicar, e me lembre de avisar o Jonas, pra gente não editar o mesmo arquivo ao mesmo tempo.
5. Se der algum conflito ou erro de permissão, me explique em palavras simples o que fazer (como reconectar o GitHub).

Pode começar? Me diga o que precisa que eu conecte ou autorize, e depois é só eu pedir a mudança.
```

## 🗂️ Como o `index.html` é organizado

De cima pra baixo, com comentários em português:

- **CONFIG DE CORES** — as cores do jogo inteiro (fácil de mudar).
- **VISUAL** — o CSS das telas.
- **TELAS** — a estrutura HTML.
- **MOTOR** — a lógica e o balanceamento (HP, dano, temporadas, evolução). É a parte grande.
- **INÍCIO / SAVE** — configuração do save.

As imagens dos Pokémon ficam na pasta `assets/` — não precisa mexer nelas pra editar o jogo.

<!-- Teste de publicação pelo Claude (bunitolol) -->
