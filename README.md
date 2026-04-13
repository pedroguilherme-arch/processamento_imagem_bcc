# Processamento de Imagem — BCC

Repositório da prova de Processamento de Imagem contendo 20 exercícios resolvidos com OpenCV, NumPy e Matplotlib.

## Abrir no Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/pedroguilherme-arch/processamento_imagem_bcc/blob/master/prova_processamento_imagem.ipynb)

> Clique no botão acima para abrir o notebook diretamente no Colab. Nenhuma configuração local é necessária.

## Estrutura do Repositório

```
├── imgs/                              # Imagens de autoria própria (img_1.jpeg ... img_12.jpeg)
├── prova_processamento_imagem.ipynb   # Notebook com os 20 exercícios resolvidos
├── instrucao.md                       # Enunciado da prova
├── requirements.txt                   # Dependências do projeto
└── README.md
```

## Instalação das Bibliotecas

```bash
pip install opencv-python numpy matplotlib scikit-image Pillow scipy
```

No Google Colab as dependências são instaladas automaticamente pela primeira célula do notebook.

## Como Executar no Google Colab

1. Clique no botão "Open in Colab" acima (ou faça upload manual do `.ipynb`)
2. Execute a primeira célula — ela clona este repositório via `!git clone` e disponibiliza todas as imagens da pasta `imgs/` automaticamente
3. Execute a segunda célula — instala e valida todas as dependências
4. Execute as demais células em sequência

As imagens são importadas diretamente do GitHub para o ambiente do Colab. Nenhum upload manual ou caminho local é necessário.

## Dependências

| Biblioteca | Uso |
|---|---|
| `opencv-python-headless` | Processamento de imagem (leitura, filtros, transformações) |
| `numpy` | Manipulação de arrays e operações numéricas |
| `matplotlib` | Visualização e plotagem de imagens e histogramas |
| `scikit-image` | Funções complementares de processamento |
| `Pillow` | Suporte a formatos de imagem |
| `scipy` | Operações de filtragem e morfologia |

## Exercícios

| # | Descrição | Pts |
|---|---|---|
| 1 | Carregar imagem colorida e exibir com correção BGR → RGB | 0,15 |
| 2 | Imprimir shape, size e dtype | 0,15 |
| 3 | Salvar cópia em formato diferente | 0,15 |
| 4 | Acessar pixel central e exibir R, G, B | 0,15 |
| 5 | Modificar região 100×100 com cor sólida | 0,15 |
| 6 | Recorte (ROI) de detalhe da foto | 0,15 |
| 7 | Separar canais B, G e R | 0,15 |
| 8 | Exibir canal Verde isoladamente | 0,15 |
| 9 | Merge com troca de R e B | 0,15 |
| 10 | Converter para tons de cinza | 0,15 |
| 11 | Converter para HSV e extrair Saturação | 0,15 |
| 12 | Aumentar brilho com cv2.add | 0,15 |
| 13 | Mesclar duas fotos com addWeighted | 0,15 |
| 14 | Negativo fotográfico | 0,15 |
| 15 | Máscara binária circular | 0,15 |
| 16 | Reduzir imagem para 30% | 0,15 |
| 17 | Calcular valores do histograma | 0,15 |
| 18 | Plotar histograma por canal de cor | 0,15 |
| 19 | Equalização de histograma | 0,15 |
| 20 | Threshold binário | 0,15 |
