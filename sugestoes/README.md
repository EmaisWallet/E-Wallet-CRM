# Sugestões da semana (área da vendedora)

O CRM mostra, só para quem está em `SELLERS` (hoje: `gaby`) e para o administrador (prévia),
a tela **Sugestões da semana** com 20 empresas novas para prospectar.

## Arquivos
- `semana.json` — a lista da semana (pool de ~25–35 empresas). O CRM lê este arquivo.
- `historico.json` — todas as empresas já sugeridas, para não repetir.

## Como o CRM escolhe as 20
1. Tira o que já está no CRM (nome normalizado igual ao `normEmp`) e o que a vendedora já recusou.
2. Pontua de 0 a 100 (regras, como a pontuação do lead):
   - base 20
   - prova social do segmento (clientes E+ parecidos): forte +25, média +15, nenhuma +5
   - rede/força de vendas para premiar: forte +25, média +15
   - espaço no CRM: segmento com menos de 25 leads +15, menos de 100 +8
   - sede em RJ/SP +10 (outras +5)
   - gatilho recente +5
3. Ordena pela pontuação e espalha: no máximo 2 por subsegmento e 5 por segmento do CRM.

## Decisões
- **Aceitar**: a vendedora informa nome e cargo do contato (e opcionalmente LinkedIn, e-mail, telefone).
  O lead é criado com ela como responsável: Engajar se tiver e-mail, Qualificar se não.
  O `obs` leva a marca `#sugestao-semana:AAAA-MM-DD`.
- **Recusar**: motivo + comentário, guardados no perfil da vendedora (`user_metadata.sug_dec`).

## Renovação semanal (toda segunda-feira)
Uma rotina do Claude:
1. Lê `historico.json` e evita repetir empresas das últimas 8 semanas.
2. Pesquisa empresas novas (médio/grande porte, com equipe de vendas, revendas, corretores,
   franquias, consultoras ou campo para premiar), em pelo menos 10 segmentos do CRM.
   Prioriza segmentos com clientes E+ (saúde/operadoras, pesquisa de mercado, agências,
   indústria, automotivo, consultoria B2B, telecom, food service, corretoras, construção).
3. Grava `semana.json` (mesmo formato) com a data da segunda-feira e acrescenta ao `historico.json`.
