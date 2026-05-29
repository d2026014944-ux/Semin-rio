# Projeto: Interactive Projection Mapping (SurfaBeam Clone)

## Status
Fundação e Arquitetura

## 1. Stack Tecnológica
- **Linguagem:** Python 3.10+
- **Computer Vision (Tracking/Detecção):** OpenCV, MediaPipe (Hands/Pose), Ultralytics (YOLOv8/11)
- **Física e Renderização:** Pygame ou Arcade (para o motor de física 2D e renderização da projeção)
- **Comunicação Inter-processos (IPC):** ZeroMQ ou OSC (Open Sound Control) para separar o processamento de CV da Renderização em tempo real.
- **Ambiente:** Docker (com suporte a NVIDIA Container Toolkit para YOLO/CUDA).

## 2. Estrutura do Monorepo (Arquitetura)
```text
/project-root
  /cv-tracker-service      # Serviço de captura (Câmera), MediaPipe e YOLO. Publica coordenadas.
  /physics-render-service  # Serviço que recebe coordenadas, calcula física e renderiza tela (Projetor).
  /calibration-module      # Módulo matemático (Homografia, ArUco).
  /shared-interfaces       # Schemas de dados (Pydantic) para comunicação entre serviços.
  /tests                   # Testes unitários e de integração (Pytest).
```
