# Regras pra editar este projeto

Este repositório é editado por **duas pessoas**: o Jonas (usa o Claude Code) e o amigo dele, **bunitolol** (usa o Claude conectado ao GitHub — o app do Claude está instalado no repositório — e, quando precisa, edita direto pelo site). Como os dois mexem no mesmo arquivo, siga **sempre** estas regras:

1. **Sempre rode `git pull` antes de mexer** em qualquer coisa — o outro pode ter commitado (pelo Claude ou pelo site).
2. **Nunca use force push** (`git push --force`, `-f`). Nunca reescreva o histórico.
3. **Preserve as mudanças do outro.** Nunca descarte nem sobrescreva o trabalho dele.
4. **Se houver conflito, pare e pergunte ao Jonas.** Não resolva sozinho.
5. **Avise o outro antes de subir uma mudança.** Não precisa de "ok" formal, mas combinem antes (ou lembre quem está editando de avisar o outro), pra os dois não mexerem no `index.html` ao mesmo tempo e um sobrescrever o outro.

## Sobre o projeto

- O jogo é **um único `index.html`** (HTML + CSS + JS juntos), **sem etapa de build e sem dependências**. Não introduza build nem bibliotecas externas.
- O save é **local** (localStorage do navegador), em 5 slots. **Não há servidor nem banco de dados.**
- As imagens ficam em `assets/pmd/` e `assets/sprites/` (sprites dos 151 de Kanto). Não precisa mexer nelas pra editar o jogo.
- Hospedado no **GitHub Pages** (branch `main`, pasta raiz): https://jnzin.github.io/pokemongml/
- Mantenha tudo num arquivo só e os comentários/seções **em português** — assim qualquer um dos dois (ou a IA de cada um) consegue abrir e editar o arquivo inteiro com facilidade.
