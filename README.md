# Estação Meteorológica — Projeto Final IoT

Interface web para monitoramento de uma estação meteorológica IoT instalada em Santa Cruz do Sul, exibindo leituras ambientais em tempo real, registro de extremos diários, mapa de localização e alternância entre tema claro e escuro.

## Captura de Tela

![Painel da Estação Meteorológica exibindo temperatura, pressão, luminosidade e chuva](docs/preview.png)

## Funcionalidades

- **Leitura de Sensores**: Exibição de temperatura atual, temperaturas máxima e mínima registradas no dia (com reinício automático na virada do dia), pressão atmosférica, índice de luminosidade, status de chuva e nível de bateria.
- **Geolocalização no Mapa**: Integração com a API do Google Maps (`initMap` e `Geocoder`) para exibir a posição da estação a partir das coordenadas geográficas configuradas.
- **Alternância de Tema**: Seletor de modo claro e escuro com ícones dedicados.
- **Data e Horário**: Atualização contínua de data e hora da última leitura na interface.

## Estrutura de Arquivos

| Caminho | Descrição |
| :--- | :--- |
| `index.html` | Estrutura do painel meteorológico com cartão principal, grade de sensores, contêiner do mapa e controle de tema. |
| `styles.css` | Estilização completa do painel, grade de cartões de sensores, gradiente de fundo e suporte ao tema escuro. |
| `script.js` | Lógica de atualização das leituras, cálculo de temperatura máxima e mínima diária, conversão de escalas (`map`), integração com Google Maps e alternância de tema. |
| `assets/` | Ícones vetoriais (`Sun.svg` e `MoonStars.svg`) utilizados no seletor de tema. |

## Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript (Vanilla JS)
- Google Maps JavaScript API

## Como Executar

1. Clone o repositório:

```bash
git clone https://github.com/LeonardoPick/projeto-final-iot.git
```

2. Abra o arquivo `index.html` no navegador ou execute um servidor HTTP local:

```bash
python -m http.server 8080
```

Para que o mapa interativo do Google Maps seja carregado corretamente, certifique-se de que a chave de API configurada no script do `index.html` esteja válida e habilitada.
