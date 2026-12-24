# Processador Estatístico · v1 (versão anterior)

Versão anterior do primeiro projeto de POO II: lê um arquivo com 10 mil valores, calcula estatísticas descritivas e exporta em JSON, XML e HTML. A versão final está em [processador-estatistico](https://github.com/GeovanaBlasius/processador-estatistico).

![Java](https://img.shields.io/badge/Java-21-orange) ![Maven](https://img.shields.io/badge/build-Maven-blue)

## Contexto

Disciplina **Programação Orientada a Objetos II** (Ciência da Computação, IFC Campus Rio do Sul). Este repositório guarda a etapa anterior do projeto, antes do controle de geração.

## Funcionalidades

- Lê `dados_10000.txt`
- Calcula média, mediana, moda, variância (populacional) e desvio padrão
- Gera em `saida/`: `estatistica.json`, `estatistica.xml` e `resultado.html` (gráfico do Google Charts)
- Tem a classe `WebServiceIBGE` (busca população no web service do IBGE) ativa, mas ela **não é chamada** pelo `Main`
- A gravação em SQLite (`EstatisticaRepositorio`) está comentada

## Diferença para a versão final

| | v1 (este) | Final |
|---|---|---|
| Pergunta antes de regerar a saída | Não | Sim (`ControleGeracaoService`) |
| Nomes dos arquivos de saída | `estatistica.json`, `estatistica.xml`, `resultado.html` | `estatistica-JSON.json`, `estatistica-XML.xml`, `estatistica-HTML.html` |
| `WebServiceIBGE` | Ativo (não usado) | Comentado |
| Arquivo extra de dados | Não | `dados_12000.txt` |

O restante do código (`dto`, cálculo, JSON, XML e HTML) é igual.

## Stack

- Java 21, Maven, Jackson Databind 2.17.0, SQLite JDBC 3.45.1.0 (não usado)

## Como rodar

```bash
cd "PrimeiroProjeto POO2"
mvn compile exec:java
```

> O `pom.xml` agora declara `<sourceDirectory>src</sourceDirectory>`, porque o código fica direto em `src/`; sem isso o Maven não compilava nada.

## Estrutura

```
PrimeiroProjeto POO2/
├── pom.xml
├── dados_10000.txt
├── estatistica.db
└── src/
    ├── Main.java
    ├── dto/Estatistica.java
    ├── repositorio/EstatisticaRepositorio.java   # comentado
    └── service/   CalculadoraEstatistica, ControleArquivo, DadosService, HtmlService,
                   PersistenciaService, WebServiceIBGE, XmlService
```

## Status

Histórico, sem manutenção. Mantido só como registro da evolução do projeto.

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
