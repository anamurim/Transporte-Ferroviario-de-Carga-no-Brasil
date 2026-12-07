# DESAFIO 02 — Investigue uma pergunta com Python
# **Transporte Ferroviário de Cargas no Brasil**
> **Materiais utilizados:** O dataset, disponível no Kaggle.com, reúne dados do transporte ferroviário de cargas no Brasil realizados de 2006 a 2025 e consolidados a partir dos arquivos anuais disponibilizados pela Agência Nacional de Transportes Terrestres (ANTT) através do SIADE, o Sistema de Acompanhamento do Desempenho Operacional das Concessionárias. Os dados do dataset apresentam informações de cargas transportadas, ferrovias, origem, destino, quantidade transportada e distância percorrida.

 **Equipe:** Ana Cristina Amurim Costa

 ## **Perguntas**

**1.** Quais ferrovias e estados de origem concentram a maior parte das toneladas úteis (TU) transportadas no Brasil?

**2.** Quais são as cinco mercadorias mais transportadas em volume total de toneladas (TU) na EFC, e quanto o Minério de Ferro representa em relação às demais?

**3.** Na EFC, as cargas que têm origem no Pará possuem um volume médio de toneladas (TU) significativamente maior do que as cargas que têm origem no Maranhão? (Teste de hipótese)

## **Principais Conclusões**
- As ferrovias EFC, MRS e EFVM reunem 80,98% do volume nacional de transporte de cargas no Brail e Minas Gerais e Pará somam 79,67% dos estados onde as cargas são originadas.
- Na Estrada de Ferro Carajás (EFC), principal corredor em toneladas úteis (2,92 bilhões de TU), o minério de ferro é a principal mercadoria transportada, representando 97,28% de todo o volume transportado frente a apenas 2,72% das demais mercadorias somadas.
- O teste *t* de Welch confirmou estatisticamente ($t = 20,50$; $p = 1,36 X 10^{-84}$) que o volume médio das cargas originadas no Pará (1.502.702 TU) é significativamente superior ao das originadas no Maranhão (21.444 TU), o que evidencia que a dinâmica operacional e econômica da EFC é estruturada essencialmente pelo escoamento mineral de larga escala a partir do Pará rumo aos terminais portuários maranhenses.

## **Arquivos**
- `dados/dados_ferro_limpo_original.csv`: Base de dados original sem alterações
- `dados/dados_ferro_limpo_tratados.csv`: Base de dados após a limpeza
- `transporte_cargas.ipynb`: Notebook com análise completa


## **Como Rodar**
> Para utilizar o arquivo `transporte_cargas.ipynb` no GitHub, você tem duas possibilidades principais: apenas visualizar o notebook (ler o código e os resultados já salvos) ou executar o código online. 

### **Passo 1: Abrir o notebook do GitHub no Colab**

**Opção 1: Link direto**

1. No GitHub, abra o arquivo transporte_cargas.ipynb
2. Copie a URL da barra de endereços do navegador. Ela será algo como: 
`https://github.com/anamurim/Transporte-Ferroviario-de-Carga-no-Brasil/blob/main/transporte_cargas.ipynb`
3. No navegador, substitua github.com por colab.research.google.com/github . O link final ficará assim:
`https://colab.research.google.com/github/anamurim/Transporte-Ferroviario-de-Carga-no-Brasil/blob/main/transporte_cargas.ipynb`
4. Pressione Enter. O Colab abrirá o notebook diretamente.


**Opção 2: Menu do Colab**
1. Abra o Google Colab.

2. Clique em File > Open notebook (Arquivo > Abrir notebook).

3. Vá para a aba GitHub, cole a URL do seu repositório ou do arquivo e selecione o notebook .


### **Passo 2: Fazer o download do arquivo .csv (dataset)**

**Opção 1: Enviar o CSV para a sessão do Colab**
1. No painel lateral esquerdo do Colab, clique no ícone de pasta (Files).

2. Clique no ícone de upload (seta para cima) e selecione o arquivo `dados_ferro_limpo_original.csv` do seu computador.

3. Ajuste o código: Como o arquivo será enviado para a raiz do ambiente, você precisa mudar a variável no seu código. Na célula de código, altere a linha:
**de**
    `ARQUIVO_DADOS = 'dados/dados_ferro_limpo_original.csv'`
**Para:**
    `ARQUIVO_DADOS = 'dados_ferro_limpo_original.csv'`
(ou simplesmente `dados_ferro_limpo_original.csv`, dependendo de onde o upload for feito).

**Opção B: Carregar o CSV direto do GitHub** (Recomendada se for usar várias vezes)
1. No GitHub, navegue até o arquivo CSV, clique no botão "Raw" e copie a URL [transporte_cargas.ipynb](https://raw.githubusercontent.com/anamurim/Transporte-Ferroviario-de-Carga-no-Brasil/refs/heads/main/transporte_cargas.ipynb).

2. No notebook do Colab, altere a linha do ARQUIVO_DADOS para essa URL:
    ARQUIVO_DADOS = 'https://raw.githubusercontent.com/seu-usuario/seu-repo/main/caminho/para/dados_ferro_limpo_original.csv'. O Pandas consegue ler CSVs diretamente de URLs como essa.

### **Passo 3: Executar as células**
Após garantir que o CSV está acessível:

1. Clique em Runtime > Run all (Ambiente de execução > Executar tudo) para rodar o notebook inteiro de uma vez.

2. Ou vá clicando no botão de "play" (▶️) ao lado de cada célula, de cima para baixo, para acompanhar os resultados passo a passo.

**Dica importante:** O ambiente do Colab é temporário. Se a aba for fechada ou ficar muito tempo inativo, o arquivo CSV que (Opção A) será apagado. Se continuar o trabalho depois, use a Opção B (ler do GitHub) ou salve uma cópia do notebook no seu Google Drive (File > Save a copy in Drive).