(README)

Site fictício de cursos de programação, criado com HTML, CSS, JavaScript e Bootstrap 5.3. Inclui carrossel, pesquisa com abas, cartões, formulário de contato, página de login, modo claro/escuro e aba de acessibilidade, seguindo a WCAG 2.2 (nível AA).



Passo a passo da construçãc
Estrutura e head. Criei index.html com lang="pt -BR", meta viewport (responsividade), title description e os links do Bootstrap (CDN) e de css/style.css. O script do Bootstrap e o app.js ficam fim
body
Paleta e temas. Em style.css defini variáveis (--c-bg, -c-text, --c-primary...) para o tema claro (iroot ) e escuro ( (data-bs-theme="dark"). O Bootstrap 5.3 usa esse atributo, então basta trocá-lo vic JavaScript. Todas as combinações de texto e fundo foram calculadas com a fórmula de contraste da WCAG
Acessibilidade de base. Adicionei o link "Pular para o conteúdo" (skip-link), foco visível (: focus-visible), label em todos os campos, alt em todas imagens e aria-live nas mensagens, Cabeçalho. navbar com navbar-expand-lg (vira menu "hambúrguer" no celular), botão de modo escuro, botãc que abre aba acessibilidade link para login.
Carrossel. Componente carousel do Bootstrap com 3 slides (SVG), indicadores, setas e legendas sobre fundo escuro. Criei o botão Pausar/Reproduzir (critério WCAG 2.2.2), controlado por bootstrap.carouselCursos: pesquisa, abas e cartões. Seis cartöes ( card)
grade row-cols-1 row-cols-md-2 row-cols-lg-3. Cada cartão tem data-cat (categoria) e data-busca (texto pesquisável). As abas (Todos, Web, Programação, Ferramentas) e o campo de busca chamam a função filtrar(), que mostra/oculta os cartões e atualiza o contador aria-live. A busca ignora acentos e maiúsculas. Cartỏes explicativos e FAQ. Três cartões numerados ("Como funciona") e um accordion com perguntas frequentes,
Contato. Formulário com novalidate
validação própria em JavaScript (nome, e-mail com expressão regular, assunto, mensagem, aceite). Cada erro aparece em texto junto ao campo (não depende só da cor), com aria-invalid e foco no primeiro campo com err
Login. login.html reaproveita cabeçalho, rodapé, temas e script Tem validação, opção "Mostrar senha" e mensagem de sucesso simulada (não há servidor
10. Aba de acessibilidade. Painel of fcanvas com: modo escuro, alto contraste, espaçamento maior letras/inhas (WCAG 1.4.12), reduzir animações e tamanho da fonte (100% a 150%). A escala usa fs aplicada em html { font - size },e como o Bootstrap usa rem, tudo aumenta junto. As escolhas
são salvas em localSto rage
11. Rodapé. Descrição, links, contato, "Voltar ao topo" e direitos.
12. Testes realizados. Navegação só com o teclado (Tab/Shift+ Tab/Enter/Espaço), visualização em 390
px de largura (celular), modo claro, escuro, alto contraste e fonte ampliada, e cálculo de contraste das
cores.
13. Versionamento com GitHub. Sugestão de commits para mostrar a evolução: 1) estrutura e
Bootstrap, 2) paleta e temas, 3) carrossel, 4) cursos com busca e abas, 5) cartões explicativos e
FAQ, 6) contato com validação, 7) Login, 8) aba de acessibilidade, 9) README e ajustes finais .
Atualização: "Meus cursos" e efeitos de hover
1. Inscrição salva. Ao clicar em "Inscrever-se", o curso é gravado em localStorage ( devcursos
inscricoes ), o botão passa a mostrar " Inscrito" e o contador na navbar é atualizado. Os dados dos
cursos ficam em js/cursos.js.
2. Aba "Meus cursos". Nova página meus-cursos . html, com link na navbar (com contador de
inscrições), que lista os cursos inscritos, a data da inscrição e os botões "Abrir curso" e "Cancelar
inscrição". Sem inscrições, mostra uma mensagem com link para a lista de cursos.
3. Abrir o curso. O botāo "Abrir curso" abre uma janela ( modal do Bootstrap) com imagem, nível, carga
horária, para quem é, pré-requisitos, introdução, o que será aprendido, módulos e aulas (acordeão) e
a primeira aula.
4. Hover com borda. Ao passar o mouse, além do movimento, a borda muda para a cor de apoio (
-C-accent, contraste > 3:1 nos dois temas) em cartões, botões, abas, itens do acordeão, campos de
formulário, links do menu e do rodapé. O mesmo efeito vale para o foco do teclado (:focus -within ).
Com "Reduzir animações" (ou a preferência do sistema), o movimento é desligado e só a borda muda.
Observação: as inscrições ficam no navegador. Para que elas apareçam em todas as
páginas, abra o site com o Live Server ou pelo GitHub Pages (abrindo o arquivo direto,
alguns navegadores separamo armazenamento de cada arquivo).
