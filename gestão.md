
```mermaid
flowchart TD
    A["Monitoramento Inteligente de Plantas (EAP)"]

    A --> E1["E1 Projeto de Engenharia do Sistema"]
    A --> E2["E2 Desenvolvimento e Integração da Solução"]
    A --> E3["E3 Implantação Piloto, Treinamento e Encerramento"]

    %% --------- Nível 2 (E1)
    E1 --> E1_1["1.1 Projeto Conceitual"]
    E1 --> E1_2["1.2 Projeto Básico"]
    E1 --> E1_3["1.3 Projeto Detalhado"]

    %% --------- Nível 3 (E1_1)
    E1_1 --> E1_1_1["1.1.1 Levantamento de requisitos (RF e RNF)"]
    E1_1 --> E1_1_2["1.1.2 Definição de KPIs agronômicos"]
    E1_1 --> E1_1_3["1.1.3 Arquitetura de alto nível"]
    E1_1 --> E1_1_4["1.1.4 Riscos e restrições"]

    %% --------- Nível 3 (E1_2)
    E1_2 --> E1_2_1["1.2.1 Rede de sensores e comunicação (WiFi ou LoRa)"]
    E1_2 --> E1_2_2["1.2.2 Projeto elétrico (alimentação e proteção)"]
    E1_2 --> E1_2_3["1.2.3 Instrumentação e calibração"]
    E1_2 --> E1_2_4["1.2.4 Arquitetura de dados e segurança"]

    %% --------- Nível 3 (E1_3)
    E1_3 --> E1_3_1["1.3.1 Esquemáticos BoM e PCB"]
    E1_3 --> E1_3_2["1.3.2 Modelo PostgreSQL"]
    E1_3 --> E1_3_3["1.3.3 Contratos API REST e tópicos MQTT"]
    E1_3 --> E1_3_4["1.3.4 Plano de testes e protótipos"]

    %% --------- Nível 2 (E2)
    E2 --> E2_1["2.1 Hardware IoT"]
    E2 --> E2_2["2.2 Backend e Nuvem"]
    E2 --> E2_3["2.3 App Android"]
    E2 --> E2_4["2.4 Web Dashboard"]
    E2 --> E2_5["2.5 IA e Analytics"]
    E2 --> E2_6["2.6 Testes e Homologação"]

    %% --------- Nível 3 (E2_1)
    E2_1 --> E2_1_1["2.1.1 Protótipos e housing"]
    E2_1 --> E2_1_2["2.1.2 Firmware de coleta e envio"]
    E2_1 --> E2_1_3["2.1.3 Calibração e validação"]

    %% --------- Nível 3 (E2_2)
    E2_2 --> E2_2_1["2.2.1 AWS compute storage observability"]
    E2_2 --> E2_2_2["2.2.2 Banco PostgreSQL e migrações"]
    E2_2 --> E2_2_3["2.2.3 API REST e broker MQTT"]
    E2_2 --> E2_2_4["2.2.4 Autenticação JWT OAuth e criptografia"]

    %% --------- Nível 3 (E2_3)
    E2_3 --> E2_3_1["2.3.1 UI/UX login dashboard alertas"]
    E2_3 --> E2_3_2["2.3.2 Integração com API e push"]
    E2_3 --> E2_3_3["2.3.3 Perfis de usuário"]

    %% --------- Nível 3 (E2_4)
    E2_4 --> E2_4_1["2.4.1 Visualizações em tempo real"]
    E2_4 --> E2_4_2["2.4.2 Gestão de dispositivos e usuários"]
    E2_4 --> E2_4_3["2.4.3 Alertas, relatórios e exportação"]

    %% --------- Nível 3 (E2_5)
    E2_5 --> E2_5_1["2.5.1 Pipeline de dados"]
    E2_5 --> E2_5_2["2.5.2 Regras e modelos de anomalias"]
    E2_5 --> E2_5_3["2.5.3 Avaliação e versionamento"]

    %% --------- Nível 3 (E2_6)
    E2_6 --> E2_6_1["2.6.1 Testes unitários, integração e contrato"]
    E2_6 --> E2_6_2["2.6.2 Desempenho e resiliência"]
    E2_6 --> E2_6_3["2.6.3 Homologação com stakeholders"]

    %% --------- Nível 2 (E3)
    E3 --> E3_1["3.1 Piloto (horta experimental)"]
    E3 --> E3_2["3.2 Operação assistida"]
    E3 --> E3_3["3.3 Treinamento e materiais"]
    E3 --> E3_4["3.4 Release v1 e documentação"]
    E3 --> E3_5["3.5 Encerramento"]

    %% --------- Nível 3 (E3)
    E3_1 --> E3_1_1["3.1.1 Instalação física e rede"]
    E3_1 --> E3_1_2["3.1.2 Configuração de dispositivos"]
    E3_2 --> E3_2_1["3.2.1 Monitoramento por período"]
    E3_2 --> E3_2_2["3.2.2 Ajustes e correções"]
    E3_3 --> E3_3_1["3.3.1 Guia do usuário e vídeos"]
    E3_3 --> E3_3_2["3.3.2 Sessões de capacitação"]
    E3_4 --> E3_4_1["3.4.1 Go live e acompanhamento"]
    E3_4 --> E3_4_2["3.4.2 Documentação técnica e operacional"]
    E3_5 --> E3_5_1["3.5.1 Lições aprendidas e KPIs"]
    E3_5 --> E3_5_2["3.5.2 Termo de aceite e fechamento"]
