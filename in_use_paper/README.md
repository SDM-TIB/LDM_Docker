# The Leibniz Data Manager in Use: A Semantic Ecosystem for Research Data Management

## LDM as a Semantic Ecosystem

![LDM as a Semantic Ecosystem](./figures/LDM-SemanticEcosystem.png)

**The Leibniz Data Manager (LDM) as a Semantic Ecosystem ($SE=(A,D,K,S,M,I)$).** The LDM Semantic Hub coordinates Knowledge Resources ($K$) and twelve Computational Services ($S$) to integrate Digital Resources ($D$, $L_1$), federate with external scholarly KGs ($I$), and support autonomous actors across seven research communities ($A, M$) through continuous state evolution ($SE_t < SE_{t+1}$).

## LDM Architecture

![LDM Architecture](./figures/ldm_architecture.png)

**The LDM Architecture.** Operationalization of $SE=(A,D,K,S,M,I)$ and lifecycles $L_1$--$L_5$ across four layers and twelve services serving seven research communities.

## LDM Usage

![Average time of visits](./figures/avg_time.png)
![Visits in 2026](./figures/year_visit.png) 

Average time global users visit the LDM and all the visits in 2026.


## L2 - Metadata Extraction from Publications

### Effectiveness and Efficiency of the ***LDM Assistant***

![Extracted Metadata](./figures/extrated_metadata.png)

Field-wise F1-scores across eleven DCAT and ML-Schema properties (gold indicates best).

![Effectiveness](./figures/effectiveness.png)

Overall precision, recall, and F1-score.

![Efficiency](./figures/efficiency.png)

Average inference time per paper in seconds.

***LDM Assistant*** can be found [here](https://github.com/SDM-TIB/TIB-LDM-Assistant/tree/main).

## L3 - Dataset Discovery and Exploration

### Federated Query Performance

![Federated Query Performance](./figures/query_execution_time.png)

Federated queries Q1--Q5. The used queries are available [here](https://github.com/SDM-TIB/LDM_Docker/tree/main/in_use_paper/L3_Dataset_Discovery_and_Exploration).