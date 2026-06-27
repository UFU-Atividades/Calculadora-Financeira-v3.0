<div align="center">

<img src="./frontend/ufu.png" alt="Logo da Universidade Federal de Uberlândia" width="90">

# Calculadora Financeira

Aplicação web full stack para cálculos de **capitalização simples**, **capitalização composta**, **amortização SAC** e **Valor Presente Líquido (VPL)**.

[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.14-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-Build-C71A36?logo=apachemaven&logoColor=white)](https://maven.apache.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=000000)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-CDN-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-Backend-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

**Raphael Muniz · Ygor Marangoni**

</div>

## Preview

### Parte 1 — Capitalização simples

<p align="center">
  <img src="./docs/preview-parte-1.png" alt="Interface da Parte 1 da Calculadora Financeira" width="100%">
</p>

### Parte 2 — Capitalização composta

<p align="center">
  <img src="./docs/preview-parte-2.png" alt="Interface da Parte 2 da Calculadora Financeira" width="100%">
</p>

### Parte 3 — Amortização e VPL

<p align="center">
  <img src="./docs/preview-parte-3.png" alt="Interface da Parte 3 da Calculadora Financeira" width="100%">
</p>

### Interface responsiva

<p align="center">
  <img src="./docs/preview-mobile-parte-1.png" alt="Calculadora Financeira em dispositivo móvel" width="320">
  <img src="./docs/preview-mobile-parte-2.png" alt="Calculadora Financeira em dispositivo móvel" width="320">
</p>

## Sobre o projeto

A **Calculadora Financeira** reúne operações de matemática financeira em uma interface web integrada a uma API REST desenvolvida com Spring Boot.

O projeto foi organizado em três partes:

| Parte | Conteúdo |
|---|---|
| **Parte 1** | Capitalização simples, desconto comercial e taxa efetiva |
| **Parte 2** | Capitalização composta, taxas proporcionais, nominais e equivalentes |
| **Parte 3** | Sistema de Amortização Constante e Valor Presente Líquido |

A interface envia os dados por requisições HTTP `GET`, utilizando parâmetros na URL. O backend recebe esses parâmetros em DTOs validados, executa os cálculos nos services e devolve valores numéricos ou respostas JSON estruturadas.

O projeto não utiliza banco de dados: cada resultado é calculado sob demanda.

## Funcionalidades

### Parte 1 — Capitalização simples

- valor presente — `VP`;
- valor futuro ou montante — `VF`;
- juros — `J`;
- taxa de juros — `i`;
- tempo — `n`;
- taxa de desconto comercial — `Ic`;
- taxa efetiva — `I`;
- conversão entre unidades de taxa e tempo.

### Parte 2 — Capitalização composta

- valor presente composto;
- valor futuro composto;
- juros compostos;
- taxa composta;
- tempo composto;
- taxa proporcional;
- taxa nominal;
- taxa equivalente;
- conversão entre dia, mês, trimestre, semestre e ano;
- ano comercial de 360 dias nas conversões diárias.

### Parte 3 — Amortização e VPL

- amortização pelo sistema SAC;
- amortização constante;
- juros de cada período;
- prestação — `PMT`;
- saldo devedor inicial e final;
- total de juros;
- total das prestações;
- cálculo do VPL;
- fluxos de caixa com valores diferentes;
- valor residual em período independente.

### Interface

- navegação por abas;
- menu específico para cada parte;
- formulários gerados dinamicamente;
- seleção de unidades de tempo;
- entrada de múltiplos fluxos de caixa;
- mensagens de validação e erro;
- tabela detalhada do SAC;
- apresentação estruturada do VPL;
- layout responsivo;
- seleção entre API local e API publicada.

## Arquitetura

```mermaid
flowchart LR
    U[Usuário] --> F[Frontend HTML, Tailwind e JavaScript]
    F -->|GET + query parameters| C[Controllers Spring]
    C -->|DTO validado| S[Services]
    S --> R[Regras e fórmulas financeiras]
    R --> S
    S -->|BigDecimal ou DTO de resposta| C
    C -->|JSON| F
    F --> V[Resultado na interface]
```

### Fluxo de uma operação

1. O usuário seleciona uma das três partes.
2. A interface exibe as operações disponíveis.
3. O formulário é montado dinamicamente pelo JavaScript.
4. Os campos são convertidos em query parameters.
5. O controller recebe os parâmetros com `@ModelAttribute`.
6. O Jakarta Validation verifica as restrições dos DTOs.
7. O service executa conversões, fórmulas e arredondamentos.
8. O controller devolve a resposta por meio de `ResponseEntity`.
9. A interface exibe o valor, o VPL detalhado ou a tabela SAC.

## Tecnologias

### Backend

| Tecnologia | Utilização |
|---|---|
| Java 21 | Linguagem principal |
| Spring Boot 3.5.14 | Inicialização e configuração |
| Spring Web | Controllers e API REST |
| Jakarta Validation | Validação dos DTOs |
| Maven | Gerenciamento de dependências e build |
| BigDecimal | Representação dos valores financeiros |
| Docker | Build e execução do backend |

### Frontend

| Tecnologia | Utilização |
|---|---|
| HTML5 | Estrutura da página |
| Tailwind CSS via CDN | Estilização |
| CSS | Ajustes visuais próprios |
| JavaScript com ES Modules | Interface e regras de apresentação |
| Fetch API | Comunicação com o backend |
| SweetAlert2 | Mensagens e erros |
| Phosphor Icons | Ícones |
| Google Fonts | Fonte Poppins |

> O frontend carrega Tailwind CSS, SweetAlert2, Phosphor Icons e Google Fonts por CDN. Portanto, a apresentação completa da interface depende de acesso à internet.

## Estrutura do projeto

```text
Calculadora-Financeira-v3.0/
├── backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── calculadora_financeira/
│   │   │   │       ├── config/
│   │   │   │       │   └── CorsConfiguration.java
│   │   │   │       ├── controllers/
│   │   │   │       │   ├── CapitalizacaoSimplesController.java
│   │   │   │       │   ├── CapitalizacaoCompostaController.java
│   │   │   │       │   └── AmortizacaoEVPLController.java
│   │   │   │       ├── dtos/
│   │   │   │       │   ├── req/
│   │   │   │       │   └── res/
│   │   │   │       ├── enums/
│   │   │   │       │   └── UnidadeTempoEnum.java
│   │   │   │       ├── exceptions/
│   │   │   │       │   └── GlobalExceptionHandler.java
│   │   │   │       ├── services/
│   │   │   │       │   ├── CapitalizacaoSimplesService.java
│   │   │   │       │   ├── CapitalizacaoCompostaService.java
│   │   │   │       │   └── AmortizacaoEVPLService.java
│   │   │   │       └── Startup.java
│   │   │   └── resources/
│   │   │       └── application.yaml
│   │   └── test/
│   │       └── java/
│   │           └── calculadora_financeira/
│   │               ├── StartupTests.java
│   │               └── services/
│   │                   └── CapitalizacaoSimplesServiceTest.java
│   ├── Dockerfile
│   └── pom.xml
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── ufu.png
│   └── js/
│       ├── api.js
│       ├── main.js
│       └── ui.js
├── docs/
│   ├── preview-parte-1.png
│   ├── preview-parte-2.png
│   ├── preview-parte-3.png
│   └── preview-mobile.png
└── README.md
```

## Regras e fórmulas

### Capitalização simples

```text
VF = VP × (1 + i × n)
J  = VP × i × n
VP = VF ÷ (1 + i × n)
i  = (VF ÷ VP - 1) ÷ n
n  = (VF ÷ VP - 1) ÷ i
```

Taxa de desconto comercial e taxa efetiva:

```text
Ic = I ÷ (1 + I × n)
I  = Ic ÷ (1 - Ic × n)
```

Na capitalização simples, a taxa e o tempo são convertidos para dias antes dos cálculos que recebem ambas as unidades:

| Unidade | Quantidade de dias |
|---|---:|
| Dia | 1 |
| Mês | 30 |
| Trimestre | 90 |
| Semestre | 180 |
| Ano | 360 |

### Capitalização composta

```text
VF = VP × (1 + i)ⁿ
VP = VF ÷ (1 + i)ⁿ
J  = VF - VP
i  = (VF ÷ VP)^(1 ÷ n) - 1
n  = log(VF ÷ VP) ÷ log(1 + i)
```

Taxas:

```text
i_proporcional = i_nominal ÷ k
i_nominal = i_proporcional × k
i_destino = (1 + i_origem)^(períodos_origem_por_ano ÷ períodos_destino_por_ano) - 1
```

Períodos utilizados na conversão:

| Unidade | Períodos por ano |
|---|---:|
| Dia | 360 |
| Mês | 12 |
| Trimestre | 4 |
| Semestre | 2 |
| Ano | 1 |

### Sistema de Amortização Constante — SAC

```text
Amortização = VP ÷ n
Juros do período = saldo devedor inicial × i
Prestação = amortização + juros
Saldo devedor final = saldo devedor inicial - amortização
```

No SAC, a amortização é constante. Os juros e as prestações diminuem porque são calculados sobre o saldo devedor restante.

A última amortização utiliza o saldo restante para evitar resíduos causados pelo arredondamento.

### Valor Presente Líquido — VPL

```text
VPL = -Investimento
      + Σ [Fluxoₜ ÷ (1 + i)ᵗ]
      + [Valor residual ÷ (1 + i)ʳ]
```

Em que:

- `t` representa o período de cada fluxo;
- `r` representa o período do valor residual;
- `i` representa a taxa de desconto por período.

Interpretação básica:

| Resultado | Interpretação |
|---|---|
| `VPL > 0` | O valor presente dos retornos supera o investimento |
| `VPL = 0` | O valor presente dos retornos equivale ao investimento |
| `VPL < 0` | O valor presente dos retornos não recupera o investimento |

## Unidades aceitas

O enum atual possui os seguintes valores:

```java
public enum UnidadeTempoEnum {
    Ano,
    Semestre,
    Trimestre,
    Mes,
    Dia
}
```

Os nomes enviados à API devem respeitar exatamente essa grafia. Por exemplo, utilize `Mes`, sem acento.

### Regra específica da Parte 3

Nos cálculos de SAC e VPL, a unidade da taxa deve ser igual à unidade do tempo:

```text
Taxa ao mês + tempo em meses → válido
Taxa ao ano + tempo em anos → válido
Taxa ao mês + tempo em anos → inválido
```

A Parte 3 não converte automaticamente unidades diferentes.

## Endpoints

### Parte 1 — Capitalização simples

Base:

```text
/capitalizacao-simples
```

| Método | Endpoint | Parâmetros |
|---|---|---|
| GET | `/valor-presente` | `VF`, `i`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum` |
| GET | `/valor-futuro` | `VP`, `i`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum` |
| GET | `/juros` | `VP`, `i`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum` |
| GET | `/taxa` | `VP`, `VF`, `n`, `unidadeTempoEnum` |
| GET | `/tempo` | `VP`, `VF`, `i`, `unidadeTaxaJurosEnum` |
| GET | `/taxa-desconto-comercial` | `I`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum` |
| GET | `/taxa-efetiva` | `Ic`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum` |

### Parte 2 — Capitalização composta

Base:

```text
/capitalizacao-composta
```

| Método | Endpoint | Parâmetros |
|---|---|---|
| GET | `/valor-presente` | `VF`, `i`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum` |
| GET | `/valor-futuro` | `VP`, `i`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum` |
| GET | `/juros` | `VP`, `i`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum` |
| GET | `/taxa` | `VP`, `VF`, `n`, `unidadeTempoEnum`, `unidadeTaxaJurosEnum` |
| GET | `/tempo` | `VP`, `VF`, `i`, `unidadeTaxaJurosEnum`, `unidadeTempoEnum` |
| GET | `/taxa-proporcional` | `iNominal`, `k` |
| GET | `/taxa-nominal` | `iProporcional`, `k` |
| GET | `/taxa-equivalente` | `i`, `unidadeTaxaOrigemEnum`, `unidadeTaxaDestinoEnum` |

### Parte 3 — Amortização e VPL

Base:

```text
/amortizacao-vpl
```

| Método | Endpoint | Parâmetros |
|---|---|---|
| GET | `/amortizacao-sac` | `VP`, `i`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum` |
| GET | `/vpl` | `investimento`, `i`, `unidadeTaxaJurosEnum`, `n`, `unidadeTempoEnum`, `fluxosCaixa`, `valorResidual`, `periodoValorResidual` |

## Como executar

### Pré-requisitos

- Java 21;
- Maven 3.9 ou superior;
- navegador moderno;
- Python, Live Server ou outro servidor HTTP para o frontend;
- Docker, opcionalmente.

> O projeto não inclui Maven Wrapper. Os comandos abaixo pressupõem que o Maven esteja instalado e disponível no `PATH`.

### Clonar o repositório

```bash
git clone https://github.com/UFU-Atividades/Calculadora-Financeira-v3.0.git
cd Calculadora-Financeira-v3.0
```

### Executar o backend com Maven

O `pom.xml` está dentro da pasta `backend`:

```bash
cd backend
mvn spring-boot:run
```

A API ficará disponível em:

```text
http://localhost:8080
```

### Compilar o backend

```bash
cd backend
mvn clean compile
```

### Executar os testes

```bash
cd backend
mvn test
```

### Gerar um novo JAR

```bash
cd backend
mvn clean package
```

O arquivo será criado em:

```text
backend/target/calculadora-financeira-0.0.1-SNAPSHOT.jar
```

Execute-o com:

```bash
java -jar backend/target/calculadora-financeira-0.0.1-SNAPSHOT.jar
```

> Sempre gere um novo JAR depois de alterar o código-fonte, para evitar a execução de um artefato desatualizado.

### Executar o backend com Docker

Na raiz do repositório:

```bash
docker build -t calculadora-financeira ./backend
docker run --rm -p 8080:8080 calculadora-financeira
```

O Dockerfile usa build em múltiplos estágios com Maven 3.9.6 e Eclipse Temurin 21.

### Executar o frontend

Na raiz do projeto:

```bash
cd frontend
python -m http.server 5500
```

Acesse:

```text
http://localhost:5500
```

Também é possível usar a extensão **Live Server** no Visual Studio Code.

> Não é recomendado abrir `index.html` diretamente pelo protocolo `file://`, pois a aplicação utiliza módulos JavaScript.

## Configuração do frontend

O ambiente é configurado em:

```text
frontend/js/main.js
```

A versão atual do projeto está configurada para usar a API publicada:

```javascript
const isLocalhost = false;
```

Para usar o backend local, altere para:

```javascript
const isLocalhost = true;
```

Configuração atual:

```javascript
const baseUrl = isLocalhost
    ? "http://localhost:8080"
    : "https://spring-calculadora-financeira.onrender.com";
```

Caso o endereço de produção seja alterado, atualize a segunda URL.

## Configuração de CORS

O backend lê as origens permitidas em:

```text
backend/src/main/resources/application.yaml
```

Configuração atual:

```yaml
spring:
  application:
    name: calculadora-financeira

cors:
  originPatterns: "*"
```

A classe `CorsConfiguration` aplica o valor em todas as rotas:

```java
registry.addMapping("/**")
    .allowedOriginPatterns(corsOriginPatterns.split(","))
    .allowedMethods("GET", "POST", "PUT", "DELETE", "PATCH", "OPTIONS")
    .allowedHeaders(
        "Authorization",
        "Content-Type",
        "X-Requested-With",
        "x-auth-token"
    )
    .allowCredentials(true);
```

Para restringir o acesso, substitua `*` por origens separadas por vírgula:

```yaml
cors:
  originPatterns: "http://localhost:5500,https://seu-frontend.com"
```

## Exemplos de uso

As taxas são enviadas no formato decimal:

| Percentual | Valor |
|---:|---:|
| 1% | `0.01` |
| 2% | `0.02` |
| 10% | `0.10` |
| 24% | `0.24` |

### Valor futuro simples

Capital de `1000`, taxa de `2%` ao mês e prazo de `12` meses:

```bash
curl "http://localhost:8080/capitalizacao-simples/valor-futuro?VP=1000&i=0.02&unidadeTaxaJurosEnum=Mes&n=12&unidadeTempoEnum=Mes"
```

Resposta:

```json
1240.000000
```

### Valor futuro composto

Capital de `1000`, taxa de `10%` ao ano e prazo de `2` anos:

```bash
curl "http://localhost:8080/capitalizacao-composta/valor-futuro?VP=1000&i=0.10&unidadeTaxaJurosEnum=Ano&n=2&unidadeTempoEnum=Ano"
```

Resposta:

```json
1210.000000
```

### Taxa proporcional

```bash
curl "http://localhost:8080/capitalizacao-composta/taxa-proporcional?iNominal=0.24&k=12"
```

Resposta:

```json
0.020000
```

### Taxa nominal

```bash
curl "http://localhost:8080/capitalizacao-composta/taxa-nominal?iProporcional=0.02&k=12"
```

Resposta:

```json
0.240000
```

### Taxa equivalente

Converter `1%` ao mês para uma taxa anual equivalente:

```bash
curl "http://localhost:8080/capitalizacao-composta/taxa-equivalente?i=0.01&unidadeTaxaOrigemEnum=Mes&unidadeTaxaDestinoEnum=Ano"
```

Resposta aproximada:

```json
0.126825
```

### Amortização SAC

Financiamento de `10000`, taxa de `2%` ao mês e `4` parcelas:

```bash
curl "http://localhost:8080/amortizacao-vpl/amortizacao-sac?VP=10000&i=0.02&unidadeTaxaJurosEnum=Mes&n=4&unidadeTempoEnum=Mes"
```

Exemplo resumido de resposta:

```json
{
  "VP": 10000.000000,
  "i": 0.020000,
  "unidadeTaxaJurosEnum": "Mes",
  "n": 4,
  "unidadeTempoEnum": "Mes",
  "amortizacaoConstante": 2500.000000,
  "parcelas": [
    {
      "periodo": 1,
      "saldoDevedorInicial": 10000.000000,
      "amortizacao": 2500.000000,
      "juros": 200.000000,
      "PMT": 2700.000000,
      "saldoDevedorFinal": 7500.000000
    }
  ],
  "totalJuros": 500.000000,
  "totalPrestacoes": 10500.000000
}
```

### Valor Presente Líquido

Para enviar múltiplos fluxos pela URL, repita o parâmetro `fluxosCaixa`:

```bash
curl "http://localhost:8080/amortizacao-vpl/vpl?investimento=10000&i=0.01&unidadeTaxaJurosEnum=Mes&n=3&unidadeTempoEnum=Mes&fluxosCaixa=3000&fluxosCaixa=4000&fluxosCaixa=5000&valorResidual=1000&periodoValorResidual=3"
```

Exemplo de resposta:

```json
{
  "investimento": 10000.000000,
  "i": 0.010000,
  "unidadeTaxaJurosEnum": "Mes",
  "n": 3,
  "unidadeTempoEnum": "Mes",
  "valorPresenteFluxos": 11744.432724,
  "valorPresenteResidual": 970.590148,
  "VPL": 2715.022872
}
```

Na interface, os fluxos podem ser separados por vírgula, ponto e vírgula ou quebra de linha:

```text
3000, 4000, 5000
```

## Validações

Os DTOs utilizam Jakarta Validation com anotações como:

- `@NotNull`;
- `@Positive`;
- `@PositiveOrZero`;
- `@Digits`;
- `@Size`.

Os services complementam essas verificações com regras como:

- divisores diferentes de zero;
- taxa positiva para cálculo de tempo composto;
- quantidade de fluxos igual ao valor de `n`;
- períodos inteiros na Parte 3;
- valor residual não negativo;
- compatibilidade das unidades no SAC e no VPL;
- validação dos resultados de potência e logaritmo.

## Respostas de erro

A classe `GlobalExceptionHandler` padroniza as respostas.

### Erro de regra de negócio

```json
{
  "timestamp": "2026-06-27T12:00:00",
  "status": 400,
  "error": "Bad Request",
  "message": "A unidade da taxa de juros deve ser igual à unidade de tempo."
}
```

### Erro de validação

```json
{
  "timestamp": "2026-06-27T12:00:00",
  "status": 400,
  "error": "Validation Error",
  "messages": {
    "VP": "VP deve ser maior que zero."
  }
}
```

## Precisão e arredondamento

Os valores financeiros são representados com `BigDecimal`.

- A maior parte das respostas utiliza escala de 6 casas decimais.
- O arredondamento é `RoundingMode.HALF_UP`.
- O VPL utiliza escala interna de 12 casas antes do arredondamento final.
- Os serviços de capitalização composta usam `Math.pow` e `Math.log` nas operações que exigem expoentes não inteiros ou logaritmos, convertendo o resultado novamente para `BigDecimal`.

## Testes

O projeto possui atualmente:

- teste de inicialização do contexto Spring;
- testes do `CapitalizacaoSimplesService`.

Execute-os com:

```bash
cd backend
mvn test
```

## Solução de problemas

### O frontend abre, mas não calcula

Verifique:

1. se o backend está em execução;
2. se `isLocalhost` corresponde ao ambiente utilizado;
3. se a porta da API é `8080`;
4. se o navegador está bloqueando a requisição por CORS;
5. se a URL de produção continua disponível.

### A unidade de tempo é rejeitada

Use exatamente os nomes do enum:

```text
Ano
Semestre
Trimestre
Mes
Dia
```

### O VPL informa quantidade incorreta de fluxos

A quantidade de valores em `fluxosCaixa` deve ser igual a `n`.

```text
n = 3
fluxosCaixa = 3000, 4000, 5000
```

### O SAC rejeita o número de parcelas

O campo `n` deve ser um número inteiro maior que zero.

```text
12    → válido
12.5  → inválido
```

### A Parte 3 rejeita as unidades

A taxa e o tempo precisam usar a mesma unidade:

```text
unidadeTaxaJurosEnum=Mes
unidadeTempoEnum=Mes
```

### Alterei o backend, mas a mudança não apareceu

Recompile o projeto e gere um novo JAR:

```bash
cd backend
mvn clean package
```

Evite executar um arquivo antigo da pasta `target`.

### A interface perde a estilização

O frontend usa dependências via CDN. Verifique a conexão com a internet e se o navegador consegue acessar os serviços externos.

## Possíveis evoluções

- documentação automática com Swagger/OpenAPI;
- testes unitários para as Partes 2 e 3;
- testes de integração dos controllers;
- exportação da tabela SAC em CSV ou PDF;
- gráfico da evolução do saldo devedor;
- sistemas Price/SAF e SAA;
- cálculo de TIR;
- payback simples e descontado;
- histórico local de cálculos;
- tema escuro;
- Docker Compose;
- pipeline de integração contínua.

## Autores

- Raphael Muniz
- Ygor Marangoni

## Licença

Projeto acadêmico. Nenhuma licença de distribuição foi definida até o momento.
