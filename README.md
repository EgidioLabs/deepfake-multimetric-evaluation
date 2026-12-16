# Avaliação Multimétrica de Deepfakes

Framework de benchmark para análise comparativa de deepfakes baseados em vídeo, integrando métricas biométricas, perceptuais, estruturais e de consistência temporal para avaliação de identidades sintéticas.

Material suplementar do artigo *Avaliação Multimétrica de Deepfakes em Vídeo no Contexto de Ataques de Engenharia Social* (RITA).

---

## Visão Geral

Este projeto apresenta um procedimento experimental para avaliação multimétrica de vídeos deepfake gerados por técnicas de manipulação de identidade. O framework foi desenvolvido para investigar a relação entre fidelidade visual, preservação biométrica e coerência temporal em cenários de renderização facial sintética.

A metodologia de avaliação combina métricas de Visão Computacional, proporcionando uma análise abrangente da qualidade dos deepfakes além da avaliação puramente perceptual.

Os resultados do artigo vêm da execução **EXEC_20261207_014631**: 13 pares origem–alvo × 3 pipelines (DeepLiveCam, FaceFusion e NanoBanana Pro + Kling 3.0 Pro Motion Control), totalizando 39 vídeos avaliados.

---

## Métricas de Avaliação

O benchmark integra as seguintes dimensões analíticas:

- **Identity Similarity (IDS)**  
  Similaridade biométrica entre o rosto do vídeo gerado e a imagem de origem, baseada em embeddings faciais gerados com FaceNet512 via DeepFace.

- **LPIPS (Learned Perceptual Image Patch Similarity)**  
  Métrica de similaridade perceptual alinhada à percepção visual humana, calculada entre o vídeo gerado e o vídeo-alvo (AlexNet).

- **SSIM (Structural Similarity Index Measure)**  
  Avaliação da integridade estrutural entre os quadros do vídeo-alvo e os quadros sintéticos.

- **Temporal Identity Consistency (T-ID)**  
  Estabilidade da identidade facial entre amostras consecutivas do vídeo.

- **Temporal Visual Consistency (T-VIS)**  
  Estabilidade estrutural do rosto entre amostras consecutivas do vídeo.

- **Synthetic Integrity Score (SIS)**  
  Índice composto exploratório que combina as cinco métricas (pesos 0,40 / 0,20 / 0,15 / 0,15 / 0,10).

- **Análises complementares**  
  SSIM e LPIPS restritos à região facial e análise de movimento por pontos faciais (landmarks).

---

## Procedimento

- 60 amostras por vídeo, sincronizadas por tempo com o vídeo-alvo
- Detecção, alinhamento e recorte facial com RetinaFace (224 × 224 pixels)
- Quadros sem rosto detectado são registrados como falha e excluídos da média
- SIS não é calculado quando algum componente está ausente
- Comparação estatística pareada: Friedman com W de Kendall, Wilcoxon com correção de Holm e intervalos de confiança por bootstrap (10.000 reamostragens)
- Análise de sensibilidade dos pesos do SIS (11 cenários)

---

## Tecnologias e Bibliotecas

- Google Colab
- Python 3.12
- DeepFace (FaceNet512 e RetinaFace)
- OpenCV
- PyTorch
- LPIPS
- NumPy
- Pandas
- SciPy
- scikit-image
- Matplotlib
- tqdm

As versões exatas de cada execução estão registradas em `config_execucao.json`.

---

## Objetivo Experimental

O framework foi desenvolvido para apoiar investigações acadêmicas e experimentais envolvendo:

- Avaliação de fidelidade de deepfakes
- Análise de preservação de identidade sintética
- Avaliação de coerência temporal
- Análise comparativa entre pipelines generativos
- Estudos de segurança voltados a ataques de personificação sintética

---

## Estrutura do Repositório

```
├── README.md
├── README_EN.md
├── requirements.txt
├── .gitignore
├── Benchmark_de_Fidelidade_Visual_v4_1.ipynb
├── Benchmark_de_Fidelidade_Visual.ipynb
├── Prompt_1_P01-P03_P05-P13
├── Prompt_2_P04
├── resultados_EXEC_20261207_014631.zip
│   ├── consolidado_EXEC_20261207_014631/   resultados dos 13 pares reunidos
│   └── P01/ … P13/                         resultados de cada par
├── analises_artigo_EXEC_20261207_014631.zip
│   ├── analises_artigo.csv
│   └── robustez_subconjuntos.csv
└── Figuras/
    ├── Figura 1.png … Figura 3.png
    ├── Figura 4 PT.png  Figura 4 EN.png
    ├── Figura 5 PT.jpg  Figura 5 EN.jpg
    └── Mosaico Completo PT.jpg  Mosaico Completo EN.jpg
```

---

## Saídas Geradas

### Notebooks, prompts e dependências

| Arquivo | Conteúdo |
|---|---|
| `Benchmark_de_Fidelidade_Visual_v4_1.ipynb` | Notebook de avaliação usado no artigo, com a célula final que gera as análises da Seção 4 |
| `Benchmark_de_Fidelidade_Visual.ipynb` | Primeira versão do notebook (histórico) |
| `Prompt_1_P01-P03_P05-P13` | Prompt do NanoBanana Pro usado nos pares P01 a P03 e P05 a P13 |
| `Prompt_2_P04` | Prompt do NanoBanana Pro usado no par P04 |
| `requirements.txt` | Bibliotecas necessárias |

### `resultados_EXEC_20261207_014631.zip` → pasta `consolidado_EXEC_20261207_014631/`

| Arquivo | Conteúdo | No artigo |
|---|---|---|
| `config_execucao.json` | Parâmetros, pesos do SIS, versões das bibliotecas e alertas de cada resultado | Seção 3 |
| `projetos_encontrados.csv` | Pares e arquivos de entrada localizados | Seção 3 |
| `geral_metricas_por_frame.csv` | Métricas de cada uma das 60 amostras de cada resultado | Seção 4.1 |
| `geral_resumo.csv` | Médias por resultado (39 linhas), com o SIS | Seções 4.2 e 4.3 |
| `medias_por_pipeline.csv` | Médias por pipeline (formato completo) | Tabela 7 |
| `medias_por_pipeline_tabela.csv` | Médias com intervalo de confiança de 95% | Tabela 7 |
| `estatistica_friedman.csv` | Teste de Friedman e W de Kendall por métrica | Tabela 8 |
| `estatistica_wilcoxon.csv` | Wilcoxon pareado com correção de Holm | Tabela 8 |
| `vitorias_por_projeto.csv` | Número de pares vencidos em cada comparação | Tabela 8 |
| `ids_por_projeto.csv` | IDS por par e pipeline | Seção 4.2 |
| `sis_por_projeto.csv` | SIS por par e pipeline | Seção 4.2 |
| `ranking_por_projeto.csv` | Pipeline com maior SIS em cada par | Seção 4.5 |
| `sensibilidade_pesos.csv` | Ordenação dos pipelines nos 11 cenários de pesos | Seção 4.5 |
| `landmarks_por_frame.csv` | Pontos faciais de cada amostra | Seção 4.4 |
| `landmarks_resumo.csv` | Razão de movimento e correlação por resultado | Seção 4.4 |
| `landmarks_por_pipeline.csv` | Médias dos pontos faciais por pipeline | Seção 4.4 |

### `resultados_EXEC_20261207_014631.zip` → pastas `P01/` a `P13/`

Os mesmos resultados, separados por par (`Pxx` = número do par):

| Arquivo | Conteúdo |
|---|---|
| `Pxx_config_execucao.json` | Configuração e alertas do par |
| `Pxx_metricas_por_frame_testes.csv` | Métricas de cada amostra dos três resultados |
| `Pxx_resumo_comparativo_testes.csv` | Médias dos três resultados |
| `Pxx_ranking_final_testes.csv` | Ordenação dos três resultados pelo SIS |
| `Pxx_landmarks_por_frame_testes.csv` | Pontos faciais de cada amostra |
| `Pxx_landmarks_resumo_testes.csv` | Razão de movimento e correlação |

### `analises_artigo_EXEC_20261207_014631.zip`

| Arquivo | Conteúdo | No artigo |
|---|---|---|
| `analises_artigo.csv` | Taxa de detecção, alertas, desvios-padrão, correlação de Spearman, linhas de base temporais e medianas dos pontos faciais | Seções 4.1 a 4.4 |
| `robustez_subconjuntos.csv` | Testes repetidos sem P05, sem os pares com alerta e sem os pares com inconsistência | Seção 4.1 |

### `Figuras/`

| Arquivo | Conteúdo |
|---|---|
| `Figura 1.png` a `Figura 3.png` | Figuras 1 a 3 do artigo |
| `Figura 4 PT.png`, `Figura 4 EN.png` | SSIM com o vídeo-alvo × IDS com a imagem de origem nos 39 resultados (Figura 4) |
| `Figura 5 PT.jpg`, `Figura 5 EN.jpg` | Quadros dos pares P02, P08 e P05 (Figura 5) |
| `Mosaico Completo PT.jpg`, `Mosaico Completo EN.jpg` | Quadros dos três pipelines nos 13 pares, com IDS e SSIM |

Cada resultado é identificado como `Pxx_pipeline`, por exemplo `P01_deeplivecam`, `P01_facefusion` e `P01_kling`. O sufixo `kling` corresponde ao pipeline NanoBanana Pro + Kling 3.0 Pro Motion Control.

---

## Mídias

As imagens-fonte, os vídeos-alvo e os vídeos sintéticos não estão neste repositório. As mídias dos pares P02 a P13 podem ser obtidas nos endereços originais do Pexels indicados no artigo; as do par P01, do Adobe Stock, não podem ser redistribuídas. Os vídeos sintéticos podem ser solicitados aos autores para fins de pesquisa.

---

## Contexto de Pesquisa

Este benchmark foi desenvolvido como parte de um estudo acadêmico focado na avaliação de ataques de engenharia social baseados em deepfakes em ambientes de geração assíncrona de vídeo.
