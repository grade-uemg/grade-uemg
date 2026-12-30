# Acabamento da grade

- Pessoa: Gabriel
- Situação: pronto
- Arquivos reservados: `site/estilo.css` e `site/app.js`

## O que mudou

- Um fio embaixo do número de cada período.
- Borda esverdeada nas matérias que dá para cursar, com um fundo leve ao passar o mouse.
- Barra de progresso com 10 px, em vez de 8, e números do resumo um pouco maiores.
- Ao marcar uma matéria, a borda do que destravou pisca uma vez.

## Por quê

- As matérias liberadas e as travadas tinham bordas parecidas, e era preciso ler cada cartão para saber o que abriu.
- Um visual bem diferente, com faixa escura no topo e uma torre por período, foi testado fora do repositório e descartado: a grade simples lê melhor.
- As cores novas são variáveis no `:root`, nos dois temas: `--livre`, `--livre-fundo` e `--destravou`.

## Como foi conferido

- `python ferramentas/conferir.py` terminou com "Pode enviar."
- No Chromium, em 320, 360, 1024, 1280 e 1440 px: marcar pelo teclado, desfazer, trocar de aba e usar o arquivo sem internet.
- Tema claro e escuro em 1440 px. Quem pede menos movimento no sistema não vê a borda piscar.
- Não foi conferido: celular de verdade, Safari, Firefox e entrar com conta.

## Próximo passo

- Os ramos `gabriel/relatorio-e-planilha` e `gabriel/ligacao-com-o-mural` também mudam `site/app.js` e `site/estilo.css`. Quem entrar depois junta `desenvolvimento` antes.
