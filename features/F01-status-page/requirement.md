# Requisito F01 — Página de status

Preciso de uma página HTML estática, de arquivo único, que mostre o status
de saúde dos engines de IA do harness. Ela deve ler o arquivo
engine_health.json gerado pelo healthcheck e renderizar uma tabela com
nome do engine, status, latência em milissegundos e horário da coleta.
Sem backend, sem dependências externas, sem build. Deve funcionar aberta
direto do sistema de arquivos.
