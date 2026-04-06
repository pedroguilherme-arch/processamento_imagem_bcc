# Prova de Processamento de Imagem — Guia de Execução no Google Colab

## Estrutura do projeto

```
/
├── imgs/                        # Imagens utilizadas na prova (img_1.jpeg ... img_12.jpeg)
├── prova_processamento_imagem.ipynb
└── requirements.txt
```

---

## Passo a passo

### 1. Abrir o notebook no Colab

Acesse [https://colab.research.google.com](https://colab.research.google.com), clique em **Arquivo > Fazer upload de notebook** e selecione o arquivo `prova_processamento_imagem.ipynb`.

---

### 2. Executar a célula de setup

A primeira célula instala e valida todas as dependências automaticamente:

- `opencv-python-headless`
- `numpy`
- `matplotlib`
- `scikit-image`
- `Pillow`
- `scipy`

Ao final você verá a versão de cada biblioteca e a mensagem `Ambiente pronto!`.

> Se aparecer algum erro nessa etapa, vá em **Ambiente de execução > Reiniciar sessão** e execute a célula novamente.

---

### 3. Fazer upload das imagens

A segunda célula abre um seletor de arquivos. Selecione **todos os arquivos** da pasta `imgs/` do seu computador (`img_1.jpeg` até `img_12.jpeg`).

Aguarde o upload completo. Você verá `[OK] imgs/img_X.jpeg` para cada arquivo e ao final o total de imagens disponíveis.

> Selecione todos os arquivos de uma vez (Ctrl+A ou Cmd+A na janela de seleção) para agilizar.

---

### 4. Visualizar as imagens

A terceira célula lê todos os arquivos da pasta `imgs/` e exibe em grade com 4 colunas. Confirme que todas as 12 imagens aparecem corretamente antes de começar.

---

### 5. Escrever e executar seu código

A partir daqui o ambiente está pronto. Todas as bibliotecas já estão importadas e as imagens estão em `imgs/`. Para carregar uma imagem no seu código:

```python
import cv2

img = cv2.imread('imgs/img_1.jpeg')
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```

---

## Observações importantes

- O Colab **reinicia o ambiente após ~90 min de inatividade**. Se isso acontecer, execute as células de setup e upload novamente.
- Não feche a aba durante o upload das imagens.
- O `opencv-python-headless` é a versão correta para ambientes sem interface gráfica como o Colab. Não instale `opencv-python`.
- Para exibir imagens com `cv2`, sempre converta de BGR para RGB antes de usar `matplotlib`:
  ```python
  img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
  plt.imshow(img_rgb)
  ```
