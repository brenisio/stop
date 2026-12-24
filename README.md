# Stop

Stop que só precisa de papel e caneta: a página sorteia os temas e a letra (https://brenisio.github.io/stop/). O `mentira.html` ficou aqui mas não tem link.

- `index.html`: Stop com sorteio de 5 temas e depois da letra, com cronômetro. Cada um joga por si e toda a pontuação é no papel, dentro da mesa; a página só sorteia temas e letra (abre no celular, PC ou TV).
- `natal.html`: versão de Natal e Ano Novo (https://brenisio.github.io/stop/natal.html), com temas próprios, botões pra jogar só Natal, só Ano Novo ou os dois, e progresso salvo à parte. É uma cópia do `index.html`: mudança no motor precisa ir nos dois. Usa a mesma folha.
- `mentira.html`: Mentira Convincente. Cada mesa inventa uma resposta e todos votam na verdadeira.
- `folha-stop.html` / `folha-stop.pdf`: folha individual A4 deitada, preto e branco, frente e verso: 8 rodadas de 5 temas na frente e a final (4 rodadas) no verso. O PDF é gerado com `google-chrome --headless=new --no-pdf-header-footer --print-to-pdf=folha-stop.pdf folha-stop.html`; o botão "Baixar folha" do Stop baixa o PDF.
- `stop.html`: redireciona o link antigo pro `index.html`.
- `tema.css`: visual compartilhado.
- `papai-noel.svg`: Papai Noel de praia do `natal.html` (desenho próprio).
- `og-stop.png` / `icone-*.png`: banner do preview ao compartilhar e ícone do Stop. Fontes em `banner-src/`, geradas com screenshot do Chrome headless (1200×630 e 512×512).

Atalhos: `F` tela cheia, `espaço` ação principal. O progresso fica salvo no navegador.
