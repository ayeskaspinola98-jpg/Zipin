# Zipin — entregas na ordem certa

App web (funciona como aplicativo no celular e no computador) para **empresas e pessoas físicas** que fazem entregas.
Você informa os endereços por **foto** ou **texto**, define de onde sai, e o Zipin monta a rota **do endereço mais perto ao mais distante**, mostra no mapa em tempo real e transforma cada entrega em pontos.

## Como rodar

Requer Node.js 22.13 ou mais novo.

```bash
npm install
npm start          # http://localhost:3000
```

Na primeira vez, crie uma conta em **Criar conta** (pessoa física ou empresa). O banco de dados (SQLite) é criado sozinho em `data/zipin.db`.

Para testar no celular, abra o endereço do computador na mesma rede. O GPS do navegador só funciona em **HTTPS** (ou em `localhost`); em produção, coloque o Zipin atrás de um proxy com HTTPS e defina `TRUST_PROXY=1`.

### Variáveis de ambiente

| Variável | Padrão | Para que serve |
|---|---|---|
| `PORT` | `3000` | Porta do servidor |
| `DB_FILE` | `data/zipin.db` | Local do banco SQLite |
| `CONTACT_EMAIL` | — | **Seu e-mail**, enviado no `User-Agent` ao Nominatim (exigido pela política de uso deles) |
| `NOMINATIM_URL` | servidor público do OpenStreetMap | Serviço de endereços (veja "Para uso comercial") |
| `OSRM_URL` | servidor de demonstração do OSRM | Serviço de rotas pelas ruas |
| `TILE_URL` | tiles do OpenStreetMap | Imagens do mapa |
| `GEOCODE_COUNTRY` | `br` | País usado na busca de endereços |
| `APP_TZ` | `America/Sao_Paulo` | Fuso usado para missões diárias e sequências |
| `TRUST_PROXY` | — | `1` quando estiver atrás de proxy/HTTPS |
| `COOKIE_SECURE` | — | `1` força cookie só em HTTPS (já ativo com `NODE_ENV=production`) |

## O que o app faz

- **Conta com login e senha**: senhas com bcrypt, sessão em cookie `HttpOnly`, limite de tentativas de login, proteção contra requisições de outros sites.
- **Endereços por texto, foto ou lista colada**: a leitura da foto (OCR em português) roda **no próprio aparelho**; a imagem não sai dele. Você revisa o texto lido antes de adicionar.
- **Localização do endereço**: cada endereço mostra o que foi encontrado; dá para trocar por outra opção, buscar de novo ou marcar o ponto no mapa. Endereços encontrados só pela rua ou de forma aproximada são sinalizados.
- **Rota do mais perto ao mais distante**: distâncias reais pelas ruas (OSRM). Há também o modo **menor trajeto total**, e o app avisa quando ele economizaria quilômetros.
- **Mapa em tempo real**: sua posição por GPS (com direção e precisão), parada atual destacada, trechos desenhados pelas ruas, aviso de chegada a 60 m do destino, botão para abrir o endereço no app de navegação e **recalcular a partir de onde você está**.
- **Gamificação**: XP por entrega, combos (entregas seguidas), sequência de dias, níveis, 15 conquistas, 3 missões novas por dia, ranking semanal e resumo da rota com comemoração. Regras contra abuso: entregas registradas com menos de 15 s de intervalo não pontuam e há um teto diário de entregas que pontuam.
- **Logo interativa**: o pino pula ao passar o mouse ou tocar; cinco toques seguidos ativam o modo turbo.

## Para uso comercial

Os serviços gratuitos usados por padrão têm regras de uso justo e **não são adequados para muitas empresas ao mesmo tempo**:

- O **Nominatim público** permite no máximo 1 busca por segundo (o Zipin já respeita isso e guarda resultados em cache) e proíbe busca-enquanto-digita, por isso o app só busca ao adicionar.
- O **OSRM de demonstração** e os **tiles do OpenStreetMap** também são de uso moderado.

Para operar em escala, aponte `NOMINATIM_URL`, `OSRM_URL` e `TILE_URL` para servidores próprios ou para um provedor pago compatível. Nada mais no código precisa mudar.

Se o serviço de rotas ficar fora do ar, o app continua funcionando com distâncias estimadas em linha reta e avisa isso na tela.

## Estrutura

```
server/    API (Express) · banco SQLite · login · geocodificação · roteirização · gamificação
public/    Interface (HTML, CSS e JavaScript sem etapa de build)
test/      Testes automáticos da API
scripts/   Gerador de ícones e teste de ponta a ponta no navegador
```

## Testes

```bash
npm test                       # testes da API (sem internet)
```

O teste no navegador (`scripts/e2e.mjs`) sobe o app em **modo demonstração** (endereços simulados, sem internet) com `GEOCODER=mock ROUTING=haversine` e o parâmetro `?sim=1` na URL, que simula o GPS andando pela rota. **Não use esse modo em produção.**
