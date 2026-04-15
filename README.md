# 📊 Documentação da Arquitetura Medallion
## Catálogo: `workspace` | Schemas: `bronze` → `silver` → `gold`

---

## Visão Geral

Esta documentação descreve a arquitetura **Medallion (Bronze → Silver → Gold)** implementada no catálogo `workspace` do Unity Catalog. O pipeline de dados segue o fluxo clássico de ingestão, limpeza e modelagem dimensional para suportar análises de **vendas, logística, atendimento e gestão comercial**.

---

## Diagrama de Fluxo

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                           FONTES DE DADOS (Origens)                             │
│  CRM  │  ERP  │  API Produtos  │  Legado Regiões  │  Logística  │  Comercial   │
└───┬───┴───┬───┴───────┬────────┴────────┬──────────┴──────┬──────┴──────┬───────┘
    │       │           │                 │                 │             │
    ▼       ▼           ▼                 ▼                 ▼             ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        🥉 BRONZE (Raw / Ingestão)                               │
│  9 tabelas — Dados brutos com dat_carga como controle de ingestão               │
└───────────────────────────────────┬─────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                        🥈 SILVER (Cleaned / Conformado)                         │
│  9 tabelas — Dados limpos com dat_processamento                                 │
└───────────────────────────────────┬─────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         🥇 GOLD (Business / Analítico)                          │
│  Star Schema para consumo analítico                                             │
└─────────────────────────────────────────────────────────────────────────────────┘
```

---

## Convenções

- `dat_carga`: Timestamp de ingestão
- `dat_processamento`: Timestamp de processamento
- IDs em UPPERCASE
- Status em lowercase
- Nulos → `nao_informado`

---

# 🥉 Camada Bronze

## Objetivo
Ingestão bruta dos dados, sem transformações.

## Tabelas
- tbl_crm_clientes
- tbl_vendedores
- tbl_erp_pedidos_cabecalho_2025
- tbl_erp_pedidos_itens_2025
- tbl_cadastro_produtos_api_dump
- tbl_legado_regioes_pipe
- tbl_logistica_entregas
- tbl_comercial_canais
- tbl_atendimento_ocorrencias

---

# 🥈 Camada Silver

## Objetivo
Dados limpos, tipados e padronizados.

## Transformações
- Tipagem
- Padronização
- Normalização
- Tratamento de nulos
- Limpeza de strings

---

# 🥇 Camada Gold

## Objetivo
Modelo analítico (Star Schema)

## Tabelas
### Dimensões
- tbl_dim_cliente
- tbl_dim_vendedor
- tbl_dim_produto
- tbl_dim_regiao
- tbl_dim_canal

### Fato
- tbl_fato_pedidos

---

# 🔗 Lineage

Bronze → Silver → Gold

- crm_clientes → crm_clientes_export → dim_cliente
- vendedores → vendedores → dim_vendedor
- produtos → produtos → dim_produto
- regioes → regioes → dim_regiao
- canais → canais → dim_canal
- pedidos → pedidos → fato_pedidos

---

# 📈 Métricas

- Receita Bruta
- Receita Líquida
- Ticket Médio
- Taxa de Cancelamento
- Taxa de Atraso
- Taxa de Ocorrências
- Custo Logístico
- Volume de Itens

---

# 🚀 Conclusão

Arquitetura organizada, escalável e pronta para BI.

