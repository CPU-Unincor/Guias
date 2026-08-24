# Guia prático: análise estática de código com Semgrep

**Disciplina:** Modelagem e Análise de Sistemas Computacionais  
**Ferramenta:** Semgrep Community Edition  
**Finalidade:** laboratório de qualidade e segurança de software

---

## 1. Objetivos da atividade

Ao concluir este laboratório, você deverá ser capaz de:

- compreender o conceito de análise estática de código;
- instalar ou executar o Semgrep localmente;
- analisar um projeto sem precisar executar a aplicação;
- interpretar os resultados apresentados pela ferramenta;
- gerar relatórios em texto, JSON e SARIF;
- reconhecer que um alerta precisa ser analisado antes de ser classificado como defeito real;
- registrar evidências e propor uma correção tecnicamente justificada.

---

## 2. O que é o Semgrep?

O **Semgrep** é uma ferramenta de análise estática que procura padrões no código-fonte. Ele pode ajudar a identificar:

- construções potencialmente inseguras;
- validação insuficiente de entradas;
- uso inadequado de APIs;
- consultas ou comandos construídos dinamicamente;
- segredos escritos diretamente no código;
- configurações arriscadas;
- violações de padrões definidos pela equipe;
- trechos que merecem revisão manual.

O Semgrep não substitui testes, revisão por pares ou análise humana. Um resultado é um **achado** que precisa ser investigado. Ele pode representar uma vulnerabilidade real, um problema de qualidade ou um falso positivo.

---

## 3. Pré-requisitos

Escolha uma das formas de execução:

1. instalação nativa com Python e `pipx`; ou
2. execução em contêiner com Docker.

Para a instalação nativa, utilize:

- Python 3.10 ou superior;
- `pipx`, recomendado para instalar aplicações Python isoladamente;
- terminal, PowerShell ou shell compatível.

Para verificar o Python:

```bash
python3 --version
```

No Windows:

```powershell
py --version
```

---

## 4. Instalação no macOS

### Opção recomendada: pipx

Instale Python e pipx:

```bash
brew install python pipx
pipx ensurepath
```

Feche e abra novamente o terminal. Depois, instale o Semgrep:

```bash
pipx install semgrep
semgrep --version
```

### Alternativa: Homebrew

```bash
brew install semgrep
semgrep --version
```

> O método com `pipx` é preferível. A fórmula do Homebrew pode demorar para receber a versão mais recente.

---

## 5. Instalação no Linux

As instruções abaixo são destinadas ao Ubuntu e a distribuições derivadas do Debian.

```bash
sudo apt update
sudo apt install python3 python3-pip pipx
pipx ensurepath
```

Feche e abra novamente o terminal. Se necessário, recarregue o shell:

```bash
source ~/.bashrc
```

Instale e verifique o Semgrep:

```bash
pipx install semgrep
semgrep --version
```

Caso o pacote `pipx` não esteja disponível pelo gerenciador da distribuição:

```bash
python3 -m pip install --user pipx
python3 -m pipx ensurepath
pipx install semgrep
```

---

## 6. Instalação no Windows

O suporte nativo do Semgrep para Windows é classificado como **beta**. Caso ocorram problemas, utilize Docker ou WSL.

### 6.1 Instalação nativa com PowerShell

1. Instale o Python 3.10 ou superior.
2. Durante a instalação, marque a opção **Add python.exe to PATH**.
3. Abra o PowerShell e configure UTF-8:

```powershell
[System.Environment]::SetEnvironmentVariable('PYTHONUTF8', '1', 'User')
```

Instale o pipx:

```powershell
py -m pip install --user pipx
py -m pipx ensurepath
```

Feche e abra novamente o PowerShell. Depois:

```powershell
pipx install semgrep
semgrep --version
```

Se o comando `pipx` ainda não estiver disponível:

```powershell
py -m pipx install semgrep
py -m pipx run semgrep --version
```

### 6.2 Execução pelo WSL

Dentro do Ubuntu instalado no WSL:

```bash
sudo apt update
sudo apt install python3 python3-pip pipx
pipx ensurepath
```

Reabra o terminal e execute:

```bash
pipx install semgrep
semgrep --version
```

Para acessar um projeto armazenado no disco `C:`:

```bash
cd /mnt/c/caminho/do/projeto
```

---

## 7. Execução com Docker

Esta é a forma mais padronizada para o laboratório, pois reduz diferenças entre os sistemas operacionais.

Baixe a imagem:

```bash
docker pull semgrep/semgrep
```

Verifique a versão:

```bash
docker run --rm semgrep/semgrep semgrep --version
```

### macOS e Linux

Execute na raiz do projeto:

```bash
docker run --rm -v "${PWD}:/src" semgrep/semgrep semgrep scan --config auto /src
```

### Windows PowerShell

```powershell
docker run --rm -v "${PWD}:/src" semgrep/semgrep semgrep scan --config auto /src
```

### Windows CMD

```cmd
docker run --rm -v "%cd%:/src" semgrep/semgrep semgrep scan --config auto /src
```

O parâmetro `--rm` remove o contêiner após a execução. O parâmetro `-v` disponibiliza o diretório atual dentro do contêiner em `/src`.

---

## 8. Primeira análise

Abra o terminal na raiz do projeto:

```bash
cd caminho/do/projeto
```

Execute:

```bash
semgrep scan --config auto .
```

Significado do comando:

| Elemento        | Função                                            |
| --------------- | ------------------------------------------------- |
| `semgrep`       | Executa a ferramenta                              |
| `scan`          | Inicia uma análise local                          |
| `--config auto` | Detecta tecnologias e seleciona regras aplicáveis |
| `.`             | Analisa o diretório atual                         |

Esse tipo de análise local pode ser executado sem criar uma conta no Semgrep.

---

## 9. Entendendo os resultados

Um achado normalmente apresenta informações como:

- regra que identificou o padrão;
- severidade;
- arquivo afetado;
- linha ou trecho do código;
- descrição do possível problema;
- orientação ou referência para correção.

Para cada achado, investigue:

1. Qual regra foi acionada?
2. Em qual arquivo e linha ocorreu?
3. Existe entrada controlada pelo usuário?
4. O trecho pode ser efetivamente alcançado durante a execução?
5. Existe validação, sanitização ou proteção em outra camada?
6. O resultado representa um problema real ou falso positivo?
7. Qual alteração reduziria o risco sem prejudicar o comportamento do sistema?

> Não corrija mecanicamente todos os alertas. Primeiro compreenda o contexto e justifique a decisão.

---

## 10. Geração de relatórios

### Relatório em texto

```bash
semgrep scan --config auto --text --text-output=semgrep.txt .
```

### Relatório JSON

```bash
semgrep scan --config auto --json --json-output=semgrep.json .
```

### Relatório SARIF

```bash
semgrep scan --config auto --sarif --sarif-output=semgrep.sarif .
```

O JSON facilita o processamento por programas. O SARIF é um formato padronizado para resultados de ferramentas de análise estática e pode ser utilizado por plataformas de desenvolvimento e segurança.

---

## 11. Utilização em scripts e pipelines

Por padrão, uma análise local pode retornar código de saída `0` mesmo quando existem achados. Para retornar erro quando violações forem encontradas:

```bash
semgrep scan --config auto --error .
```

Em um projeto Node.js, podem ser adicionados os seguintes scripts ao `package.json`:

```json
{
  "scripts": {
    "security:scan": "semgrep scan --config auto .",
    "security:check": "semgrep scan --config auto --error ."
  }
}
```

Execução:

```bash
npm run security:scan
```

O uso de `--error` é apropriado para uma verificação obrigatória em um pipeline. Antes disso, a equipe deve avaliar as regras e os resultados para evitar bloqueios causados por achados irrelevantes.

---

## 12. Diferença entre `scan` e `ci`

| Comando                                | Aplicação                                                                            |
| -------------------------------------- | ------------------------------------------------------------------------------------ |
| `semgrep scan`                         | Análise local de arquivos ou diretórios                                              |
| `semgrep scan --config auto .`         | Primeiro diagnóstico do projeto                                                      |
| `semgrep scan --config .semgrep.yml .` | Execução de regras definidas no repositório                                          |
| `semgrep ci`                           | Integração com políticas organizacionais e pipelines associados à plataforma Semgrep |

Para este laboratório, utilize inicialmente:

```bash
semgrep scan --config auto .
```

---

## 13. Arquivos que não devem ser analisados

Projetos podem possuir código gerado, dependências ou diretórios que não precisam fazer parte da análise. O Semgrep utiliza o arquivo `.semgrepignore` para exclusões específicas.

Exemplo:

```text
node_modules/
dist/
build/
coverage/
generated/
```

Não utilize exclusões apenas para esconder resultados. Toda exclusão deve possuir uma justificativa técnica.

---

## 14. Atividade prática

### Parte A — Preparação

1. Escolha um projeto do grupo.
2. Registre a versão do sistema operacional.
3. Registre a versão do Semgrep.
4. Informe se utilizou instalação nativa, Docker ou WSL.

### Parte B — Análise

Execute:

```bash
semgrep scan --config auto .
```

Depois, gere um relatório JSON:

```bash
semgrep scan --config auto --json --json-output=semgrep.json .
```

### Parte C — Investigação

Selecione até três achados relevantes e, para cada um, documente:

- identificador ou nome da regra;
- arquivo e linha;
- trecho afetado;
- explicação do possível problema;
- classificação: problema real, falso positivo ou inconclusivo;
- impacto provável;
- correção proposta;
- evidência depois da correção.

### Parte D — Comparação

Após corrigir pelo menos um problema, execute novamente o Semgrep e compare:

- quantidade de achados antes e depois;
- regras que deixaram de ser acionadas;
- possíveis novos achados;
- efeito da correção no comportamento e na qualidade do sistema.

---

## 15. Entrega sugerida

Entregue no repositório:

```text
docs/
└── qualidade/
    ├── analise-semgrep.md
    └── evidencias/
```

O arquivo `analise-semgrep.md` deve conter:

1. identificação do projeto e do grupo;
2. ambiente utilizado;
3. comando executado;
4. resumo dos resultados;
5. análise dos achados selecionados;
6. correção realizada;
7. comparação antes e depois;
8. conclusão do grupo.

Não é necessário versionar o relatório JSON completo caso ele exponha dados sensíveis ou gere ruído excessivo no repositório. Nesse caso, registre somente as evidências necessárias no documento.

---

## 16. Critérios de avaliação sugeridos

| Critério                            | Pontuação |
| ----------------------------------- | --------: |
| Instalação e execução correta       |       1,5 |
| Registro do ambiente e dos comandos |       1,0 |
| Seleção de achados relevantes       |       1,5 |
| Interpretação técnica dos achados   |       2,5 |
| Correção e justificativa            |       2,0 |
| Comparação antes e depois           |       1,0 |
| Organização da documentação         |       0,5 |
| **Total**                           |  **10,0** |

---

## 17. Problemas comuns

### `semgrep: command not found`

- feche e abra novamente o terminal;
- execute `pipx ensurepath`;
- verifique se o diretório do pipx está no `PATH`;
- confirme a instalação com `pipx list`.

### Python incompatível

Verifique a versão:

```bash
python3 --version
```

No Windows:

```powershell
py --version
```

Utilize Python 3.10 ou superior.

### Erro de permissão no Docker

Confirme se o Docker Desktop ou o serviço Docker está em execução. No Linux, verifique se o usuário possui permissão para executar Docker.

### Análise demorada

Evite analisar dependências, builds e artefatos gerados. Revise o `.semgrepignore` e execute a ferramenta a partir da raiz correta do projeto.

### Muitos resultados

Comece pelos achados de maior severidade e pelos trechos que recebem dados externos. O objetivo não é apenas reduzir o número de alertas, mas compreender e priorizar riscos reais.

---

## 18. Referências oficiais

- [Semgrep — Quickstart](https://docs.semgrep.dev/getting-started/quickstart)
- [Semgrep — Local scans with Semgrep](https://docs.semgrep.dev/getting-started/cli)
- [Semgrep — CLI reference](https://docs.semgrep.dev/cli-reference)
- [Semgrep Registry](https://semgrep.dev/explore)

---

## Checklist final

- [ ] Instalei ou executei o Semgrep com Docker.
- [ ] Confirmei a versão da ferramenta.
- [ ] Executei a análise na raiz correta do projeto.
- [ ] Analisei os achados em vez de apenas copiar o resultado.
- [ ] Classifiquei os achados selecionados.
- [ ] Corrigi pelo menos um problema justificadamente.
- [ ] Executei novamente a análise.
- [ ] Comparei o resultado antes e depois.
- [ ] Documentei comandos, decisões e evidências.
