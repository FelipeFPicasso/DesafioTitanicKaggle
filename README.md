# Spaceship Titanic — comparação de técnicas de aprendizado supervisionado

**Autores:** Guilherme Reginato da Silva e Felipe Frantz Picasso

Trabalho prático da disciplina de Aprendizado de Máquina sobre o desafio
[Spaceship Titanic](https://www.kaggle.com/competitions/spaceship-titanic) do Kaggle: prever quais
passageiros foram transportados para outra dimensão (classificação binária, métrica oficial: acurácia).

O projeto faz a análise exploratória dos dados, prepara os atributos sem vazamento de dados e compara,
sob um mesmo protocolo de validação agrupada por grupo de viagem, um baseline e sete tentativas:
Regressão Logística, LightGBM, SVM com kernel RBF, rede neural MLP, k-NN, um ensemble por votação suave
e um ensemble por stacking, além da MLP com limiar de decisão ajustado. Gera os arquivos de submissão
para o Kaggle, as figuras, as tabelas comparativas e (à parte) o relatório.

## Como executar

Requisitos: Python 3.10 ou superior e Git. As sementes são fixas, então os resultados se repetem a cada
execução. O pipeline completo leva alguns minutos numa CPU comum (não precisa de GPU).

### Ubuntu (Linux)

1. **Instale o Python e o Git** (se ainda não tiver):
   ```bash
   sudo apt update
   sudo apt install -y python3 python3-venv python3-pip git
   ```
2. **Baixe o projeto e entre na pasta:**
   ```bash
   git clone https://github.com/FelipeFPicasso/DesafioTitanicKaggle.git
   cd DesafioTitanicKaggle
   ```
3. **Crie o ambiente virtual e instale as dependências:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
4. **Coloque os dados:** baixe `train.csv` e `test.csv` da
   [aba Data do desafio](https://www.kaggle.com/competitions/spaceship-titanic/data) (é preciso aceitar as
   regras do desafio) e salve na pasta `data/`:
   ```bash
   mkdir -p data
   mv ~/Downloads/train.csv ~/Downloads/test.csv data/
   ```
5. **Rode o pipeline completo** (o `run_all.sh` executa os 6 scripts nesta ordem: `01_eda.py`,
   `02_modelos.py`, `02b_tentativas_extras.py`, `02c_ablacao_familia.py`, `02d_importancia_permutacao.py`
   e `03_comparacao.py`):
   ```bash
   chmod +x run_all.sh
   ./run_all.sh
   ```

### Windows (PowerShell)

1. **Instale o Python e o Git:** baixe o Python 3.10+ em [python.org](https://www.python.org/downloads/)
   (marque **"Add python.exe to PATH"** na instalação) e o Git em [git-scm.com](https://git-scm.com/download/win).
2. **Baixe o projeto e entre na pasta:**
   ```powershell
   git clone https://github.com/FelipeFPicasso/DesafioTitanicKaggle.git
   cd DesafioTitanicKaggle
   ```
3. **Crie o ambiente virtual e instale as dependências:**
   ```powershell
   python -m venv .venv
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass   # libera a ativação só nesta janela
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
4. **Coloque os dados:** baixe `train.csv` e `test.csv` da
   [aba Data do desafio](https://www.kaggle.com/competitions/spaceship-titanic/data) e salve na pasta `data\`:
   ```powershell
   mkdir data
   Move-Item $HOME\Downloads\train.csv, $HOME\Downloads\test.csv data\
   ```
5. **Rode o pipeline completo** (o `run_all.sh` é para Linux; no Windows, rode os scripts nesta ordem):
   ```powershell
   $env:PYTHONUTF8 = "1"
   python 01_eda.py
   python 02_modelos.py
   python 02b_tentativas_extras.py
   python 02c_ablacao_familia.py
   python 02d_importancia_permutacao.py
   python 03_comparacao.py
   ```

Os scripts rodam nessa ordem porque os `02b`, `02c` e `02d` usam os hiperparâmetros salvos pelo `02_modelos.py`.
As submissões ficam em `submissoes/`, as tabelas em `resultados/` e as figuras em `graficos/`.
