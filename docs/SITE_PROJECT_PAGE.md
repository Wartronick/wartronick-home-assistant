# Wartronick Lab — Hub IIoT com Home Assistant, Tailscale & IA por Voz

> *Material pronto para publicar na página de projetos do seu site.*

## Resumo do Projeto
Infraestrutura de automação e telemetria industrial/residencial rodando em um **Raspberry Pi 4 (Docker)** para gerenciar iluminação, disjuntor inteligente com medição de energia, duas impressoras 3D (**Ender 3A & Ender 3B** via OctoPrint), sensores ambientais (**ESP RainMaker / Tuya**) e mídia (**Google Cast & Spotify**), com controle por voz via **Google Home** e agente de IA (**LLuMy / Xiaozhi MCP**).

## Destaques Técnicos
- **Containerização & Rede Segura:** Home Assistant `2026.12.2` em Docker (`network_mode: host`), Mosquitto MQTT, go2rtc e acesso remoto HTTPS sem abertura de portas no roteador via **Tailscale Funnel**.
- **Dashboards Modulares (Tema `Wartronick Lab`):**
  - **Overview** em 3 colunas simétricas separando atuadores/switches de telemetria/sensores.
  - **3D Printers** com gauges em tempo real, controle direto de temperatura (`- / +`), scripts de **Preheat PLA (`60/200 °C`)** / **Cooldown (`0 °C`)** e câmeras ao vivo.
  - **Energy Dashboard** integrado ao disjuntor **Smart Meter WiFi Pro** (`kWh`, `W`, `V`, `A` e cálculo de tarifa).
- **Voz & IA Sem Duplicidade:**
  - **Google Home (Nest Mini + Nest Hub 7"):** integração Cloud-to-Cloud própria expondo apenas dispositivos não nativos (impressoras 3D, pré-aquecimento por voz e sensores MQTT).
  - **LLuMy (Xiaozhi):** integração via **MCP Server (`ws_mcp_server`)** com curadoria de ~50 entidades úteis.

## Stack Utilizada
`Home Assistant` · `Docker` · `Raspberry Pi 4` · `MQTT (Mosquitto)` · `OctoPrint` · `Tailscale Funnel` · `Google Cloud Smart Home` · `MCP (Xiaozhi)` · `ESP RainMaker` · `Tuya`

## Repositório no GitHub
- Código e configurações sanitizadas: `https://github.com/Wartronick/wartronick-home-assistant`
