# pihole-times

Tail ao vivo do Pi-hole v6, uma linha por consulta, com tempo de resposta (ms). Lê a API `/api/queries`.

Usando: `pihole-times [host]` (host por defeito 10.0.1.3 no Mac, 127.0.0.1 na VM). Ctrl+C para sair. Não altera nada no Pi-hole.

A largura do terminal define as colunas (cliente, upstream, estado por extenso, tipo de resposta).
Cores do ms: cinza claro até 30 ms, amarelo acima de 30, vermelho acima de 100.
