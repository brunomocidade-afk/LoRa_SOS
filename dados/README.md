# Dados Experimentais — Rede LoRa SOS (Figuras 13 e 14)

Este diretório contém as séries tratadas e exportadas utilizadas na geração dos gráficos e tabelas do Capítulo 4 da monografia (*Rede LoRa Mesh para Emergências e Catástrofes com Transceptor REYAX RYLR998*).

## 1. Arquivos Disponíveis

* **`dados_figura_13_comunicacao_direta.csv`** (`n = 157` registros): Ensaios de comunicação direta (`0 hops`) realizados em três sessões independentes (`28/09/2026`, `01/10/2026` e `02/10/2026`).
* **`dados_figura_14_com_repetidora.csv`** (`n = 27` registros): Ensaio de campo com Estação Repetidora fixa (`08/10/2026`), separando pacotes recebidos diretamente (`0 hops`, `n = 7`) e retransmitidos (`1 hop`, `n = 20`, sendo `14 PING` e `6 SOS`).

---

## 2. Tratamento Aplicado aos Logs Originais

1. **Cálculo de distância:** Distância geodésica em metros entre as coordenadas do emissor e do receptor (`Distancia_m` / `Distancia_Total_m`).
2. **Remoção de duplicatas e repetições estacionárias (Figura 13):** A partir das `449` linhas originais de `Sem repetidora.csv`, foram descartadas `136` duplicatas exatas e `156` repetições estacionárias (mantendo-se 1 registro único por par de coordenadas dentro de cada sessão), resultando em `157` pontos espaciais únicos.
3. **Limpeza e decomposição de saltos (Figura 14):** A partir das `28` linhas de `Com Repetidora.csv`, excluiu-se o marcador inicial da própria repetidora em `0 m` (`n = 27`). Para os pacotes com `Hops = 1`, foram calculadas separadamente as distâncias do **Trecho 1** (Emissor → Repetidora) e do **Trecho 2** (Repetidora → Receptor). Os valores de `RSSI_dBm` e `SNR_dB` nos pacotes retransmitidos referem-se ao último salto (Repetidora → Receptor).
4. **Privacidade:** As coordenadas geográficas (`Lat_*`, `Lon_*`) das sessões externas ao campus universitário (`28/09` e `02/10`) foram substituídas por `OMITIDO_PRIVACIDADE`, preservando integralmente as distâncias e métricas de sinal. As coordenadas públicas do campus da UNESP FCLAr (`01/10` e `08/10`) foram mantidas.

---

## 3. Dicionário de Colunas

### `dados_figura_13_comunicacao_direta.csv`
| Coluna | Descrição |
| :--- | :--- |
| `Sessao` | Data e turno da coleta (`28/09`, `01/10` ou `02/10/2026`) |
| `Ambiente` | Contexto geográfico do percurso |
| `Timestamp` | Data e hora da recepção do pacote |
| `Modo_Radio` | Perfil físico configurado (`MAXIMO: SF11, BW 125 kHz, CR 4/8, 22 dBm`) |
| `Hops` | Número de saltos (`0` = enlace direto) |
| `Distancia_m` | Distância geodésica entre emissor e receptor (m) |
| `RSSI_dBm` | Potência do sinal recebido (dBm) |
| `SNR_dB` | Relação sinal-ruído na recepção (dB) |
| `Lat_Emissor`, `Lon_Emissor` | Coordenadas do emissor (ou `OMITIDO_PRIVACIDADE`) |
| `Lat_Receptor`, `Lon_Receptor` | Coordenadas do receptor (ou `OMITIDO_PRIVACIDADE`) |

### `dados_figura_14_com_repetidora.csv`
Inclui as mesmas métricas de sinal e coordenadas, acrescidas de:
| Coluna | Descrição |
| :--- | :--- |
| `Serie` | `Enlace direto (0 hops)` ou `Via repetidora (1 hop)` |
| `Identificacao` | Rótulo da unidade emissora |
| `ID_Origem` | Endereço LoRa do remetente do último salto (`1`/`3` = nós móveis; `11` = Repetidora) |
| `Tipo_Msg` | Tipo do pacote (`PING`, `PONG` ou `SOS`) |
| `Distancia_Total_m` | Distância geodésica em linha reta entre emissor original e receptor final (m) |
| `Dist_Trecho1_Emissor_Rep_m` | Distância do emissor original até a Repetidora (`ID 11`), quando `Hops = 1` (m) |
| `Dist_Trecho2_Rep_Receptor_m` | Distância da Repetidora (`ID 11`) até o receptor final, quando `Hops = 1` (m) |
📋 Como agora você já tem os gráficos, os CSVs tratados e todos os textos revisados da 
