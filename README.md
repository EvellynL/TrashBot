# ♻️ TrashBot — Sistema Autônomo de Separação de Lixo Utilizando Visão Computacional com Inteligência Artificial

> Projeto de Iniciação Científica (PAIC/FAPEAM) — Escola Superior de Tecnologia (EST) da Universidade do Estado do Amazonas (UEA)
> **SISPROJ nº 59236** · Apresentado no **ENAEPE 2026**

<p align="center">
  <img src="docs/estrutura_mecanica.png" alt="Modelo 3D da estrutura mecânica do TrashBot" width="480">
  <br><em>Fig. 1 — Estrutura mecânica do sistema.</em>
</p>

## 📌 Sobre o projeto

O acúmulo de resíduos sólidos urbanos é um desafio ambiental crescente. Segundo o *Panorama dos Resíduos Sólidos no Brasil* (ABREMA), em 2024 foram geradas cerca de **81,6 milhões de toneladas** de lixo nas áreas urbanas, o que dá em média **384 kg por pessoa por ano** (mais de 1 kg por dia). A maior parte dos centros de triagem de recicláveis no Brasil ainda faz a separação à mão: um processo lento, repetitivo e que expõe os trabalhadores a riscos.

Este projeto propõe um **protótipo de sistema autônomo de triagem** que usa **Visão Computacional** e **Inteligência Artificial** para classificar resíduos recicláveis e separá-los fisicamente, deixando a triagem mais ágil, segura e precisa.

### 🎯 Objetivos

**Objetivo geral:** desenvolver um sistema autônomo de classificação de resíduos (**metal, vidro e papel**) com visão computacional e aprendizado de máquina, integrado a mecanismos de automação para a separação física dos materiais.

**Objetivos específicos:**
- Aplicar técnicas de visão computacional e processamento de imagem, junto com algoritmos de aprendizado de máquina, para identificar materiais recicláveis.
- Integrar o sistema a mecanismos de automação para fazer a separação dos materiais.
- Contribuir para o desenvolvimento de soluções tecnológicas voltadas à sustentabilidade.

## ⚙️ Como funciona

1. O resíduo é colocado no compartimento superior, posicionado sob o módulo de câmera.
2. A **Raspberry Pi 4** captura a imagem e o modelo **YOLOv8** classifica o material como `METAL`, `GLASS` (vidro) ou `PAPER` (papel).
3. O **servomotor de triagem** gira a base circular para alinhar o recipiente correto (um para cada material) e o **servomotor de empurrão** despeja o resíduo nele.
4. A Raspberry Pi envia o resultado da classificação, a imagem e o status do sistema para o **servidor de monitoramento**, que mostra a triagem em tempo real e guarda o histórico.
5. Um display **LCD** mostra o status localmente no protótipo.

### 🔩 Hardware

| Componente | Função |
|---|---|
| Raspberry Pi 4 | Processamento, inferência do modelo e controle dos atuadores |
| Módulo de câmera | Captura das imagens dos resíduos |
| 2 servomotores | Triagem (giro da base com os recipientes) e empurrão do resíduo |
| Display LCD | Exibição local do status do sistema |
| Estrutura impressa em 3D | Suporte da câmera, compartimento de entrada e base giratória com 3 recipientes |

O diagrama elétrico está em [`eletronica/trashbot_diagrama_eletrico.png`](eletronica/trashbot_diagrama_eletrico.png).

## 🧪 Metodologia

O desenvolvimento foi dividido em quatro etapas:

1. **Pesquisa bibliográfica** de projetos semelhantes.
2. **Construção do dataset** na plataforma [Roboflow](https://universe.roboflow.com/garbarge-detection/trash-detector-xvu2c/dataset/4), com cerca de **2500 imagens** divididas em treino, validação e teste (3 classes: `GLASS`, `METAL`, `PAPER`; licença CC BY 4.0).
3. **Treinamento do modelo YOLOv8** em Python (VS Code), com ajuste de hiperparâmetros (otimizador AdamW, *cosine learning rate* e *data augmentation*), chegando a **91% de precisão**.
4. **Integração hardware + software**: a Raspberry Pi captura as imagens, classifica os resíduos, aciona os servomotores e envia os resultados para o servidor de monitoramento remoto.

## 📊 Resultados

| Métrica | Valor |
|---|---|
| Precisão do modelo (ambiente computacional) | **91%** |
| Acurácia nos testes práticos (90 resíduos) | **69%** |
| Precisão — papel | ~70% |
| Precisão — metal | ~70% |
| Precisão — vidro | ~67% |

- O sistema teve **desempenho satisfatório** mesmo com as limitações de hardware da Raspberry Pi, principalmente sob variações de iluminação, que foram atenuadas com técnicas de pré-processamento de imagem.
- O **servidor de monitoramento** se mostrou eficaz para registrar a quantidade de cada material reciclado e o status operacional do sistema.
- A **estrutura mecânica** ainda precisa de melhorias: reduzir as vibrações dos servomotores e aumentar as dimensões do protótipo para dar mais estabilidade e capacidade de manuseio dos resíduos.

As curvas de treinamento, matrizes de confusão e pesos dos modelos estão em [`runs/detect/`](runs/detect/).

## 🖥️ Servidor de monitoramento

O servidor (`server_trashbot/`) acompanha a triagem em tempo real e tem duas partes:

- **Back-end** (`server_trashbot/server`): API em **Node.js + Express** (com `multer` para receber as imagens), na porta `3000`.
  - `POST /api/connect` — a Raspberry Pi avisa que está conectada.
  - `POST /api/systemStatus` — atualiza o status do sistema e o log de atividades.
  - `POST /api/classification` — recebe a classe detectada e a imagem do resíduo.
  - `GET /api/status` — devolve contagem por material, status, última imagem e log.
- **Interface** (`server_trashbot/interface/trashbot`): painel em **React + Vite** que mostra a contagem de materiais, o status da Raspberry Pi, a última detecção e o histórico de atividades.

## 🧠 Tecnologias

- **Python 3** · [Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics) · OpenCV · NumPy · Roboflow
- **Raspberry Pi** · RPi.GPIO · RPLCD · requests
- **Node.js** · Express · Multer · CORS
- **React** · Vite

## 📁 Estrutura do repositório

```
detector_lixo/
├── docs/                    # Imagens do README (modelo 3D)
├── eletronica/              # Diagrama elétrico do TrashBot
├── programacao/
│   ├── treino_yolo.py       # Treinamento do modelo YOLOv8
│   ├── server.py            # Script principal da Raspberry Pi (câmera + YOLO + servos + LCD + servidor)
│   ├── camera_yolo.py       # Detecção em tempo real com a câmera da Raspberry Pi
│   ├── tirar_foto.py        # Captura de fotos com a PiCamera para novos treinamentos
│   ├── servo_teste.py       # Teste dos servomotores
│   ├── lcd.py               # Teste do display LCD
│   └── ...                  # Outros scripts de teste e versões anteriores
├── runs/detect/             # Resultados e pesos dos treinamentos e validações
└── server_trashbot/
    ├── server/              # API Node.js/Express
    └── interface/trashbot/  # Painel de monitoramento React + Vite
```

## 🚀 Como executar

### 1. Treinar o modelo (opcional)

Baixe o dataset do Roboflow no formato YOLOv8, ajuste o caminho do `data.yaml` em `programacao/treino_yolo.py` e execute:

```bash
pip install ultralytics opencv-python
python programacao/treino_yolo.py
```

### 2. Subir o servidor de monitoramento

```bash
cd server_trashbot/server
npm install
mkdir uploads
node server.js
```

### 3. Subir a interface

```bash
cd server_trashbot/interface/trashbot
npm install
npm run dev
```

### 4. Rodar o sistema na Raspberry Pi

Ajuste o IP do servidor na variável `SERVER` em `programacao/server.py` e execute:

```bash
pip install ultralytics opencv-python requests RPLCD
python programacao/server.py
```

## 🔭 Trabalhos futuros

- Melhorar a estrutura mecânica (menos vibração e dimensões maiores).
- Otimizar o modelo de classificação, aumentando o número de classes e o desempenho do sistema.

## 👩‍💻 Autores

- **Evellyn Lindoso Serrão** — Engenharia de Controle e Automação, UEA · GitHub: [EvellynL](https://github.com/EvellynL) · evellserrao@icloud.com
- **Almir Kimura Junior** — Orientador

**Apoio:** FAPEAM — Programa de Apoio à Iniciação Científica (PAIC) · Programa de Iniciação Científica e Tecnológica da UEA
