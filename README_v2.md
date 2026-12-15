# Avaliação Multimétrica de Deepfakes

Benchmark para avaliação de vídeos deepfake com métricas biométricas, perceptuais, estruturais e temporais. Material suplementar do artigo *Avaliação Multimétrica de Deepfakes em Vídeo no Contexto de Ataques de Engenharia Social* (RITA).

Os resultados do artigo vêm da execução **EXEC_20261207_014631**: 13 pares origem–alvo avaliados em três pipelines (DeepLiveCam, FaceFusion e NanoBanana Pro + Kling 3.0 Pro Motion Control), totalizando 39 vídeos.

## Métricas

- **IDS:** similaridade de identidade com a imagem de origem (FaceNet512 via DeepFace)
- **LPIPS:** similaridade perceptual com o vídeo-alvo (AlexNet)
- **SSIM:** similaridade estrutural com o vídeo-alvo
- **T-ID e T-VIS:** estabilidade da identidade e da aparência do rosto entre amostras consecutivas
- **SIS:** índice composto exploratório que combina as cinco métricas

A detecção facial usa RetinaFace, e a comparação entre pipelines usa os testes de Friedman e Wilcoxon (correção de Holm).

## Conteúdo

| Arquivo ou pasta | Conteúdo |
|---|---|
| `Benchmark_de_Fidelidade_Visual_v4_1.ipynb` | Notebook de avaliação usado no artigo, com a célula final que gera as análises da Seção 4 |
| `Prompt_1_P01-P03_P05-P13.txt` | Prompt do NanoBanana Pro usado nos pares P01 a P03 e P05 a P13 |
| `Prompt_2_P04.txt` | Prompt do NanoBanana Pro usado no par P04 |
| `requirements.txt` | Bibliotecas necessárias |
| `resultados/EXEC_20261207_014631/` | Resultados por par (`P01` a `P13`) e consolidados (`consolidado`) |
| `analises_artigo/` | Análises complementares e de robustez da Seção 4 |
| `figuras/` | Figuras 4 e 5 do artigo, em português e inglês |
| `mosaico/` | Quadros dos três pipelines nos 13 pares |
| `Benchmark_de_Fidelidade_Visual.ipynb` | Primeira versão do notebook (histórico) |

Cada resultado é identificado como `Pxx_pipeline`, por exemplo `P01_deeplivecam`, `P01_facefusion` e `P01_kling`. As versões das bibliotecas e os parâmetros de cada execução estão em `config_execucao.json`.

## Como usar

Abra o notebook no Google Colab, instale as dependências de `requirements.txt` e siga as instruções das células.

## Mídias

As imagens-fonte, os vídeos-alvo e os vídeos sintéticos não estão neste repositório. As mídias dos pares P02 a P13 podem ser obtidas nos endereços do Pexels indicados no artigo; as do par P01, do Adobe Stock, não podem ser redistribuídas. Os vídeos sintéticos podem ser solicitados aos autores para fins de pesquisa.
