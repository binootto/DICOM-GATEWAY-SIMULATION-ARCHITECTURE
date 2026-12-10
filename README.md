<img width="1161" height="636" alt="image" src="https://github.com/user-attachments/assets/236056f6-df0e-4d47-b58e-dc1f3bbefdd4" />

# DICOM-GATEWAY-SIMULATION-ARCHITECTURE-WSL2

Laboratório prático em ambiente **WSL2 (Ubuntu Linux)** para simular o fluxo de geração, recepção, encaminhamento e armazenamento de imagens médicas **DICOM** (`C-STORE`), combinando Python, utilitários **DCMTK** e um servidor **Orthanc** em contêiner.

> **Aviso:** Este projeto é um simulador educacional e de laboratório em ambiente local. Todos os dados clínicos, nomes, identificadores e imagens gerados são fictícios/sintéticos e não se destinam a uso clínico real.

---

## Visão Geral da Arquitetura

O fluxo simula uma ponta hospitalar/clínica enviando exames para um gateway local, que recebe os arquivos, dispara ações na recepção e encaminha para o PACS:

```text
[simulador_continuo.py] --(C-STORE / storescu)--> [storescp :4242] --(recepção / encaminhamento)--> [Orthanc PACS (Docker :4243 / :8042)]
```

* **Gerador de exames (`simulador_continuo.py`):** monta datasets DICOM com perfis hospitalares realistas (como `CT`, `MR` e `DX`, com múltiplas instâncias/fatias, UIDs coerentes, metadados clínicos e imagens sintéticas) e envia via `storescu`.
* **Gateway DICOM (`storescp`):** escuta conexões na porta local (`4242`), grava os arquivos recebidos e executa ações na recepção (`--exec-on-reception`).
* **Servidor PACS (`Orthanc` via Docker Compose):** roda em contêiner integrado ao WSL2, expondo portas para tráfego DICOM e interface/API REST (como `4243` e `8042`).
* **Painel de acompanhamento:** interface HTML simples para visualizar e acompanhar o andamento das simulações.

---

## Tecnologias Utilizadas

* **WSL2 (Ubuntu Linux):** ambiente base para execução de scripts, comandos de rede, inspeção de logs e integração com Docker.
* **Python (`pydicom`, `numpy`):** criação e manipulação de datasets/tags DICOM, geração de UIDs, simulação de séries/fatias e geração de matrizes de imagem.
* **DCMTK (`storescu`, `storescp`):** envio e recepção de instâncias DICOM via `C-STORE` e execução de gatilhos na recepção.
* **Docker e Docker Compose:** orquestração e isolamento do contêiner do servidor **Orthanc**.
* **HTML:** painel operacional para apoio visual durante os testes.

---

## Estrutura do Projeto

```text
lab-dicom/
├── docker-compose.yml      # Configuração do serviço Orthanc
├── simulador_continuo.py   # Gerador contínuo de exames hospitalares e envio via storescu
├── painel.html             # Painel visual de acompanhamento (se aplicável)
├── recepcao/               # Arquivos recebidos pelo gateway storescp
└── ...                     # Outros diretórios e scripts auxiliares do laboratório
```

---

## Como Executar no WSL2

1. **Suba o servidor PACS (Orthanc) com Docker Compose:**
   ```bash
   docker compose up -d
   ```

2. **Inicie o receptor/gateway DICOM (`storescp`):**
   ```bash
   storescp -aet LAB_SCP -od ./recepcao 4242
   ```
   *(Ajuste os parâmetros de AE Title, diretório de saída e `--exec-on-reception` conforme o fluxo configurado no seu laboratório.)*

3. **Execute o simulador contínuo de exames:**
   ```bash
   python3 simulador_continuo.py
   ```

4. **Acompanhe o resultado:**
   * Verifique os logs no terminal do simulador e do gateway.
   * Acesse a interface/API do Orthanc no navegador (ex.: `http://localhost:8042`) para conferir os estudos, séries e instâncias recebidos.

---

## Pontos de Atenção no WSL2

* **Conflito de portas:** certifique-se de que as portas do gateway (`4242`), do Orthanc (`4243` / `8042`) e de outros serviços locais não estejam em uso.
* **Resolução de host e rede:** teste conectividade entre o shell do Ubuntu e os contêineres usando `127.0.0.1` / `localhost` e conferindo o mapeamento de portas no `docker compose ps`.
* **Higiene de repositório:** evite versionar arquivos temporários, dados sensíveis ou volumes grandes de exames gerados localmente (mantenha ignorados no `.gitignore`).
