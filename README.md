<img width="1434" height="855" alt="image" src="https://github.com/user-attachments/assets/3be22bdf-7263-4946-a157-fa41bb228f4d" /># DICOM-GATEWAY-SIMULATION-ARCHITECTURE

O DICOM-GATEWAY-SIMULATION-ARCHITECTURE é um laboratório prático montado em ambiente Linux (WSL2) para simular o fluxo de recebimento, tratamento e encaminhamento de imagens médicas DICOM entre um simulador de equipamentos, um gateway local e um servidor PACS.

Como foi feito
O ambiente foi estruturado de forma modular em um diretório local (~/lab-dicom), separando arquivos base, recepção e armazenamento em PACS.

Um script em Python (simulador_continuo.py) gera estudos com perfis clínicos e hospitalares realistas (como CT, MR e DX, com nomes, identificadores, datas/horários coerentes e múltiplas fatias/instâncias) e os envia via protocolo DICOM (C-STORE) usando storescu para o gateway na porta local (4242).

O gateway (storescp) recebe os arquivos, salva localmente e dispara ações na recepção (--exec-on-reception), encaminhando o fluxo para o servidor Orthanc rodando em contêiner (com interface/API REST e porta DICOM configurada, como 8042 e 4243).

O laboratório também foi acompanhado de um painel operacional HTML para visualização e análise dos envios.

Tecnologias utilizadas
Python (pydicom e numpy) para manipulação de tags DICOM, geração de UIDs, metadados clínicos e datasets/imagens sintéticas.

DCMTK (storescu e storescp) para simulação de envio e recepção DICOM (C-STORE) e execução de gatilhos na recepção.

Docker e Docker Compose para subir e isolar o servidor PACS Orthanc com facilidade.

Linux (Ubuntu no WSL2) como ambiente base de execução, automação e diagnóstico de rede/logs.

HTML para o painel operacional de acompanhamento do laboratório.
