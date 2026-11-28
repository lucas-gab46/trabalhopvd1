# Falha de equipamentos industriais

Inspeções de 1.000 equipamentos de uma planta industrial. Cada linha é uma inspeção, com a
indicação de que o equipamento falhou nos 30 dias seguintes.

- **Linhas:** 50.000
- **Colunas:** 18
- **Período:** 01/01/2023 a 31/12/2025
- **Granularidade:** uma inspeção de um equipamento
- **Arquivo:** `falha_equipamento.csv`, separado por vírgula, codificação UTF-8

A planta tem férias coletivas no fim de dezembro e começo de janeiro. Em julho de 2024 o
setor de moagem começou um programa de manutenção preditiva.

## Colunas

| coluna | descrição | unidade |
|---|---|---|
| `id_inspecao` | identificador da inspeção | |
| `data_inspecao` | data da inspeção | AAAA-MM-DD |
| `codigo_equipamento` | código do equipamento | |
| `tipo_equipamento` | bomba, motor, compressor ou redutor | |
| `fabricante` | fabricante do equipamento | |
| `setor_planta` | setor da planta: moagem, envase, utilidades ou expedicao | |
| `criticidade` | criticidade do equipamento para a produção: baixa, media, alta ou critica | |
| `idade_equipamento_anos` | idade do equipamento na data da inspeção | anos |
| `horas_desde_manutencao` | horas de operação desde a última manutenção | h |
| `temperatura_media_c` | temperatura média de operação | °C |
| `vibracao_media_mm_s` | vibração média | mm/s |
| `pressao_media_bar` | pressão média de operação | bar |
| `nivel_oleo_pct` | nível de óleo | % |
| `num_alarmes_criticos_30d` | alarmes críticos nos 30 dias anteriores | |
| `indice_degradacao` | índice de degradação calculado pelo sistema de monitoramento, de 0 a 1 | |
| `custo_manutencao_12m` | custo de manutenção nos últimos 12 meses | R$ |
| `custo_parada_hora` | custo estimado de uma hora de parada do equipamento | R$/h |
| `falhou_em_30_dias` | 1 se o equipamento falhou nos 30 dias seguintes, 0 caso contrário | |
