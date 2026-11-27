# Classificação de Flores com EfficientNetB0 e Fine-Tuning

Projeto Final – Processamento de Imagens

## Equipe
- *Gabriel Almeida*


## Descrição da abordagem
Abordagem 2 do enunciado: **CNN pré-treinada com fine-tuning**.

- **Modelo:** EfficientNetB0 pré-treinada na ImageNet.
- **Dataset:** TF Flowers, cerca de 3.670 imagens coloridas em 5 classes (daisy, dandelion, roses, sunflowers, tulips).
- **Divisão:** estratificada, 70% treino / 15% validação / 15% teste.
- **Modificações na rede:**
  - remoção do topo original (`include_top=False`);
  - data augmentation (flip horizontal, rotação, zoom, contraste);
  - nova cabeça: `GlobalAveragePooling2D → BatchNormalization → Dropout(0.3) → Dense(256, ReLU) → Dropout(0.3) → Dense(5, Softmax)`.
- **Treinamento em duas fases:**
  1. base congelada, treino apenas da nova cabeça (Adam, lr = 1e-3, 12 épocas no máximo);
  2. fine-tuning das últimas 30 camadas da base, mantendo as BatchNorm congeladas (Adam, lr = 1e-5, 15 épocas no máximo).
- **Callbacks:** EarlyStopping (patience 4) e ReduceLROnPlateau (fator 0.3).
- **Métricas:** matriz de confusão, precisão, recall, F1-score e acurácia no conjunto de teste.
- **Bibliotecas:** TensorFlow/Keras, Scikit-learn, NumPy, Matplotlib, Seaborn.

## Links
- Repositório (código + vídeo, sem o dataset): *https://github.com/almeidaaaaaaaa/Projeto_Final_Processamento_de_Imagens/edit/main/README.md*
- Vídeo de apresentação: *(https://drive.google.com/file/d/1MPsnTfF8YJsdYmJy7tIlXKogTVhXB99H/view?usp=drive_link)*
- Dataset: https://www.tensorflow.org/datasets/catalog/tf_flowers

## Resultados
- Acurácia no teste: **92.74%**

## Instruções de uso
1. Abrir `projeto_final_processamento_de_imagens.ipynb` no Google Colab.
2. Menu *Ambiente de execução → Alterar tipo de ambiente de execução → GPU (T4)*.
3. Executar *Ambiente de execução → Executar tudo*. O dataset é baixado automaticamente.
