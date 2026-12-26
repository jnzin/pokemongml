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
4. **Cole no GitHub.** Abra o editor direto do arquivo: **https://github.com/jnzin/pokemongml/edit/main/index.html** → apague tudo (Ctrl+A, Delete) → cole a versão nova.
5. **Salve (commit).** Clique em *Commit changes* com uma mensagem curta do que mudou.
6. **Veja no ar.** Espere ~1 minuto e recarregue o link do jogo.

### ⚠️ O arquivo é grande (~8.600 linhas)

O Gemini às vezes **corta** arquivos grandes. Antes de colar no GitHub, confira se o texto que ele devolveu:

- começa com `<!DOCTYPE html>` **e termina com `</html>`**.

Se ele cortou no meio, peça *"continue de onde parou"*, ou peça só o **trecho** que mudou e troque apenas aquele pedaço à mão.

> 💡 Pra mudanças pequenas, é mais seguro pedir ao Gemini **só o trecho alterado** em vez do arquivo inteiro.

> 🛠️ **Você não precisa saber nem instalar git.** Tudo é feito aqui no site do GitHub: abrir o `index.html`, clicar no lápis ✏️, colar e clicar em *Commit changes*.

## 🤖 Prompt pronto pro Gemini (cole isto PRIMEIRO)

Antes de pedir qualquer mudança, cole o texto abaixo no Gemini. Ele primeiro pergunta se o Gemini consegue mexer no repositório sozinho e, se não conseguir, ensina o jeito certo de copiar e colar (sempre o arquivo completo). Depois é só seguir o que o Gemini responder.

```text
Você vai me ajudar a editar um joguinho de navegador que fica guardado no GitHub.

PRIMEIRO, uma pergunta importante — responda com sinceridade:
Você consegue se conectar DIRETO a um repositório do GitHub (ler os arquivos, editar e enviar as alterações/commit por conta própria, usando alguma ferramenta, extensão ou integração sua)?

➡️ SE VOCÊ CONSEGUE: vamos pelo jeito direto. Os dados são:
- Repositório: https://github.com/jnzin/pokemongml
- Arquivo principal: index.html (branch main)
- Site do jogo (pra conferir depois): https://jnzin.github.io/pokemongml/
- Minha conta do GitHub: Bunitolol (sou colaborador com permissão de escrita)
Me diga o que você precisa que eu autorize ou conecte. Depois, quando eu pedir uma mudança, você mesmo edita o index.html e publica (commit) no repositório, e me avisa pra eu conferir no site.

➡️ SE VOCÊ NÃO CONSEGUE FAZER ISSO SOZINHO: tudo bem, a gente usa o método de copiar e colar. Nesse caso, entenda as regras:

1. O jogo inteiro é UM único arquivo chamado index.html (HTML, CSS e JavaScript juntos). Não tem build nem bibliotecas externas. As imagens ficam numa pasta assets/ à parte — você NÃO precisa mexer nelas.

2. Eu vou colar o conteúdo atual do index.html. Quando eu pedir uma mudança, você deve SEMPRE me devolver o arquivo index.html COMPLETO e já atualizado, do começo (<!DOCTYPE html>) até o fim (</html>).

3. NUNCA resuma, NUNCA corte e NUNCA escreva coisas como "resto do código continua igual" ou "// ... sem alterações". Eu vou colar o arquivo inteiro de volta substituindo tudo, então preciso dele completo.

4. O arquivo é grande (~8.600 linhas). Se não couber em uma resposta, continue em várias respostas até terminar em </html>, sem pular nada. Quando eu disser "continua", siga exatamente de onde parou.

5. Mexa só no que eu pedir. Não mude o visual, as regras do jogo nem o balanceamento sem eu pedir. Mantenha os comentários em português e as seções do arquivo (CONFIG DE CORES, VISUAL, TELAS, MOTOR, INÍCIO).

6. Eu NÃO sei mexer com git nem com programação. Então, DEPOIS de me devolver o arquivo completo, termine SEMPRE repetindo este passo a passo pra eu atualizar o jogo no GitHub:
   a) Abra este link (já logado na minha conta do GitHub): https://github.com/jnzin/pokemongml/edit/main/index.html
   b) Clique dentro do texto, aperte Ctrl+A (seleciona tudo) e depois Delete (apaga tudo).
   c) Cole o index.html novo que você me deu (Ctrl+V).
   d) Clique no botão verde "Commit changes..." (canto superior direito) e depois em "Commit changes" de novo na janelinha que abrir.
   e) Espere ~1 minuto e abra https://jnzin.github.io/pokemongml/ pra ver a mudança (atualize a página).

Então me responda primeiro: você consegue editar e publicar direto no GitHub, ou vamos de copiar e colar? Se for copiar e colar, é só avisar que eu já colo o index.html aqui.
```

## 🗂️ Como o `index.html` é organizado

De cima pra baixo, com comentários em português:

- **CONFIG DE CORES** — as cores do jogo inteiro (fácil de mudar).
- **VISUAL** — o CSS das telas.
- **TELAS** — a estrutura HTML.
- **MOTOR** — a lógica e o balanceamento (HP, dano, temporadas, evolução). É a parte grande.
- **INÍCIO / SAVE** — configuração do save.

As imagens dos Pokémon ficam na pasta `assets/` — não precisa mexer nelas pra editar o jogo.
