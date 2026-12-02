# Painel Squad 4 (Sekron)

Painel online, somente leitura, dos clientes do Squad 4: O.S. em aberto (no prazo x fora), equipamentos inoperantes com tratativa, e propostas (em andamento x aguardando resposta do cliente).

## Como funciona

- `index.html` e uma pagina estatica unica (HTML + CSS + JS, sem build). Fica no Render como Static Site.
- Os dados ficam no Supabase (tabela `kv`, chaves `os`, `inop`, `trat`, `prop`, `meta`). A pagina so le, chamando a funcao `get_panel` com um token de leitura que vai no link (`#k=...`). Nao ha acesso direto as tabelas.
- A coleta e feita de hora em hora (nunca mais rapido, para nao arriscar bloqueio da conta) lendo dois relatorios do Sekron Online: O.S. em aberto e equipamentos inoperantes. Nao ha API, entao a leitura e pelo navegador, somente leitura (nada e alterado no Sekron).
- Tratativas e propostas vem do Outlook e do WhatsApp e sao gravadas por quem mantem o painel (funcao de escrita protegida por outro token).

## Regras de negocio

- Escopo: so clientes do Squad 4 (mapeamento de empresa para cliente no codigo de coleta).
- No prazo / fora do prazo: compara a Data SLA da O.S. com hoje. Cada O.S. aparece em varias linhas no relatorio, entao vale a maior Data SLA entre as linhas.
- Inoperante: equipamento com 2 dias ou mais sem comunicar. Sem O.S. precisa de ao menos uma tratativa (e-mail ou zap).
- Propostas: se a ultima mensagem da conversa e da Sekron, esta aguardando resposta do cliente; se e do cliente, esta em andamento. O contador mostra dias desde a ultima mensagem.

## Seguranca

- A pagina nao mostra e-mails nem telefones de clientes.
- Nenhum token, senha ou chave secreta vai neste repositorio. Nunca commitar credenciais (Render, Supabase, Sekron, Outlook).
- A chave publishable do Supabase no `index.html` e publica por desenho; sem o token de leitura ela nao devolve dados.
- O link publico e leitura apenas, com token nao adivinhavel.

## Como contribuir

1. Faca as mudancas em `index.html` (visual e telas). Teste localmente com `python3 -m http.server` e abra a pagina com o `#k=` do link.
2. Faca commit na `main` ou abra um pull request.
3. O Render deste site nao publica sozinho: depois do commit, e preciso um "Manual Deploy" no Render (quem tem acesso ao Render faz).
4. Mudancas que mexam em dados, coleta ou credenciais passam por quem mantem o painel; nao compartilhar senhas ou tokens do Render/Supabase.

Padrao visual: cores e fontes seguem o arquivo de referencia Inoperantes-Squad4-Tratativas (vermelho, navy, ocre; Barlow, Barlow Condensed, IBM Plex Mono).
