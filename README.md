# Pokémon Gym Master League

Jogo-manager de ginásio Pokémon: monte seu elenco, assine Vínculos, use o mercado e o caça-talentos, dispute as temporadas dos Juniores e jogue as partidas MD3 com combate automático. Funciona no celular e no computador.

## 🎮 Jogar

**https://jnzin.github.io/pokemongml/**

É só abrir o link. O progresso fica salvo no próprio navegador (até 5 saves).

> **Obs. sobre o save:** ele é **local** — cada aparelho/navegador tem o seu, e o save **não** passa de um pro outro. Seu progresso e o do seu amigo são separados.

## ✏️ Como editar o jogo (passo a passo pro bunitolol)

O jogo inteiro é **um arquivo só**: o `index.html`. Pra mudar qualquer coisa:

1. **Pegue a versão mais recente.** Aqui no GitHub, abra o `index.html` e copie o conteúdo (sempre o **mais novo** — nunca uma cópia antiga guardada no seu PC).
2. **Peça a mudança ao Gemini.** Cole o arquivo e explique o que quer mudar.
3. **Exija o arquivo COMPLETO de volta.** Peça pro Gemini devolver o `index.html` **inteiro**, do começo (`<!DOCTYPE html>`) ao fim (`</html>`), sem cortar nem resumir nada.
4. **Cole no GitHub.** Abra o `index.html` → clique no lápis ✏️ (*Edit*) → apague tudo (Ctrl+A, Delete) → cole a versão nova.
5. **Salve (commit).** Clique em *Commit changes* com uma mensagem curta do que mudou.
6. **Veja no ar.** Espere ~1 minuto e recarregue o link do jogo.

### ⚠️ O arquivo é grande (~8.600 linhas)

O Gemini às vezes **corta** arquivos grandes. Antes de colar no GitHub, confira se o texto que ele devolveu:

- começa com `<!DOCTYPE html>` **e termina com `</html>`**.

Se ele cortou no meio, peça *"continue de onde parou"*, ou peça só o **trecho** que mudou e troque apenas aquele pedaço à mão.

> 💡 Pra mudanças pequenas, é mais seguro pedir ao Gemini **só o trecho alterado** em vez do arquivo inteiro.

## 🗂️ Como o `index.html` é organizado

De cima pra baixo, com comentários em português:

- **CONFIG DE CORES** — as cores do jogo inteiro (fácil de mudar).
- **VISUAL** — o CSS das telas.
- **TELAS** — a estrutura HTML.
- **MOTOR** — a lógica e o balanceamento (HP, dano, temporadas, evolução). É a parte grande.
- **INÍCIO / SAVE** — configuração do save.

As imagens dos Pokémon ficam na pasta `assets/` — não precisa mexer nelas pra editar o jogo.
