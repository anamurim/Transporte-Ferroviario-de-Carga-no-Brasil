# DESAFIO 02 — Investigue uma pergunta com Python
# **Transporte Ferroviário de Cargas no Brasil**
> **Materiais utilizados:** O dataset, disponível no Kaggle.com, reúne dados do transporte ferroviário de cargas no Brasil realizados de 2006 a 2025 e consolidados a partir dos arquivos anuais disponibilizados pela Agência Nacional de Transportes Terrestres (ANTT) através do SIADE, o Sistema de Acompanhamento do Desempenho Operacional das Concessionárias. Os dados do dataset apresentam informações de cargas transportadas, ferrovias, origem, destino, quantidade transportada e distância percorrida.

 **Equipe:** Ana Cristina Amurim Costa

 ## **Perguntas**

**1.** Quais ferrovias e estados de origem concentram a maior parte das toneladas úteis (TU) transportadas no Brasil?

**2.** Quais são as cinco mercadorias mais transportadas em volume total de toneladas (TU) na EFC, e quanto o Minério de Ferro representa em relação às demais?

**3.** Na EFC, as cargas que têm origem no Pará possuem um volume médio de toneladas (TU) significativamente maior do que as cargas que têm origem no Maranhão?

## **Principais Conclusões**
- As ferrovias EFC, MRS e EFVM reunem 80,98% do volume nacional de transporte de cargas no Brail e Minas Gerais e Pará somam 79,67% dos estados onde as cargas são originadas.
- Na Estrada de Ferro Carajás (EFC), principal corredor em toneladas úteis (2,92 bilhões de TU), o minério de ferro é a principal mercadoria transportada, representando 97,28% de todo o volume transportado frente a apenas 2,72% das demais mercadorias somadas.
- O teste *t* de Welch confirmou estatisticamente ($t = 20,50$; $p = 1,36 X 10^{-84}$) que o volume médio das cargas originadas no Pará (1.502.702 TU) é significativamente superior ao das originadas no Maranhão (21.444 TU), o que evidencia que a dinâmica operacional e econômica da EFC é estruturada essencialmente pelo escoamento mineral de larga escala a partir do Pará rumo aos terminais portuários maranhenses.

## **Arquivos**
- `dados/dados_ferro_limpo_original.csv`:
- `dados/dados_ferro_limpo_tratados.csv`:
- `transporte_cargas.ipynb`:

## **Como Rodar**
