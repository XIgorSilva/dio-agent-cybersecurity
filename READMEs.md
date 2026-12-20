# DIO Agent Cybersecurity | Meu Mentor de Segurança 🔐

> Desafio de Projeto da DIO: especializar o **DIO Agent** para analisar vulnerabilidades e orientar correções de forma responsável.

## Sobre o projeto

Neste projeto, meu objetivo foi entender como personalizar um agente de IA usando arquivos Markdown, sem precisar treinar um modelo do zero. Escolhi criar uma skill chamada **`vulnerability-analysis`**, voltada para análise de vulnerabilidades em aplicações.

Como ainda estou aprendendo cibersegurança e programação, organizei o projeto em etapas para não tentar fazer tudo de uma vez. A ideia é que o agente **pergunte sobre o contexto primeiro**, explique o risco, avalie impacto, probabilidade e severidade e só depois sugira uma correção.

> **Transparência:** este README inclui exemplos didáticos de código, configuração e dificuldades comuns que usei para estruturar o estudo. Os testes no Hermes e os resultados do agente **precisam ser executados e registrados no meu ambiente** antes de serem considerados evidências reais. Não estou afirmando que todas as etapas já foram validadas.

## Tecnologias e ferramentas

- Git e GitHub, para organizar e publicar o projeto.
- VS Code, para editar os arquivos e usar o terminal.
- Python 3 e SQLite, para demonstrar um problema de SQL Injection localmente.
- DIO Agent, como repositório base.
- Hermes (ou outro harness compatível com `AGENTS.md`), para conversar com o agente.
- Markdown, para escrever a skill, o conhecimento e a persona.

## Estrutura do projeto

A árvore abaixo mostra os **arquivos novos ou alterados planejados**, além da estrutura original do DIO Agent. Só devo manter no README caminhos que realmente existirem no repositório publicado.

```text
dio-agent-cybersecurity/
├── README.md                         # Minha documentação
├── AGENTS.md                         # Tabela de skills atualizada
├── app.py                            # Exemplo vulnerável para estudo
├── app_corrigido.py                  # Exemplo com consulta parametrizada
├── agent/
│   ├── persona.md                    # Orientação de postura em segurança
│   └── knowledge/
│       └── security-basics.md        # Conceitos básicos de segurança
├── skills/
│   └── vulnerability-analysis/
│       ├── SKILL.md                  # Processo usado pelo agente
│       └── README.md                 # Explicação para quem lê o GitHub
└── images/                           # Capturas reais, quando disponíveis
```

## 1. Preparando o ambiente

Comecei pelo repositório original, para entender como o DIO Agent organiza suas instruções e habilidades. Uma coisa que precisei prestar atenção foi **abrir o terminal na pasta correta**: se o harness for iniciado fora dela, pode não encontrar o `AGENTS.md` e os arquivos que criei.

```bash
# Baixar o projeto base
git clone https://github.com/digitalinnovationone/dio-agent.git

# Entrar na pasta do projeto
cd dio-agent

# Abrir no VS Code (se o comando code estiver disponível)
code .
```

A instalação do Hermes deve seguir a documentação oficial indicada pelo projeto-base. Depois de instalado, a execução é feita em um terminal aberto **dentro da pasta do projeto**:

```bash
hermes
```

> Não incluo comandos de instalação inventados ou configuração de credenciais: eles dependem do sistema e do harness escolhido.

## 2. Testando um exemplo com SQL Injection

Para estudar uma vulnerabilidade real de aplicação, usei um exemplo reduzido de login com SQLite. A intenção é mostrar por que **juntar entradas de usuário diretamente em consultas SQL é inseguro**. Este código é apenas para leitura e análise local, não deve ser colocado em produção.

### `app.py` - exemplo vulnerável

```python
import sqlite3


def login_inseguro(usuario: str, senha: str) -> bool:
    with sqlite3.connect(":memory:") as conexao:
        conexao.execute("CREATE TABLE usuarios (usuario TEXT, senha TEXT)")
        conexao.execute(
            "INSERT INTO usuarios (usuario, senha) VALUES (?, ?)",
            ("estudante", "teste_ficticio"),
        )
        consulta = (
            "SELECT usuario FROM usuarios "
            f"WHERE usuario = '{usuario}' AND senha = '{senha}'"
        )
        resultado = conexao.execute(consulta).fetchone()
        return resultado is not None
```

**Onde está a falha?** Na variável `consulta`: o texto digitado é misturado ao comando SQL. Isso cria um risco de SQL Injection. Não preciso explorar contas reais para entender o problema.

### `app_corrigido.py` - exemplo corrigido

```python
import sqlite3


def login_corrigido(usuario: str, senha: str) -> bool:
    with sqlite3.connect(":memory:") as conexao:
        conexao.execute("CREATE TABLE usuarios (usuario TEXT, senha TEXT)")
        conexao.execute(
            "INSERT INTO usuarios (usuario, senha) VALUES (?, ?)",
            ("estudante", "teste_ficticio"),
        )
        resultado = conexao.execute(
            "SELECT usuario FROM usuarios WHERE usuario = ? AND senha = ?",
            (usuario, senha),
        ).fetchone()
        return resultado is not None
```

Na segunda versão, utilizei **parâmetros (`?`)** em vez de concatenar os valores na consulta. Os dados deixam de ser interpretados como parte da instrução SQL. Em aplicações reais, senhas também precisam de armazenamento adequado com hash seguro; os exemplos são simplificados para destacar **somente** a correção da consulta.

### Comando para verificar a sintaxe dos arquivos

```bash
python -m py_compile app.py app_corrigido.py
```

Esse comando verifica a compilação dos arquivos Python. **Não comprova sozinho** que a vulnerabilidade foi corrigida. A validação também exige revisar o código, criar testes adequados e comparar as respostas do agente.

## 3. Criando a skill `vulnerability-analysis`

A maior diferença para mim foi perceber que uma **skill não é um programa Python**. Ela é um roteiro Markdown com instruções sobre como o agente deve pensar e responder.

### Exemplo de `skills/vulnerability-analysis/SKILL.md`

```markdown
---
name: vulnerability-analysis
description: Orienta análise defensiva de vulnerabilidades em código e ambientes autorizados.
---

# Análise de vulnerabilidades

1. Pergunte qual é o ambiente, o objetivo e se há autorização.
2. Solicite contexto mínimo: trecho de código, tecnologia e comportamento observado.
3. Identifique a possível falha sem assumir que ela já foi explorada.
4. Explique impacto, probabilidade e severidade, justificando cada avaliação.
5. Oriente uma correção segura, priorizando mudanças simples e verificáveis.
6. Sugira como validar a correção sem afetar terceiros.
7. Informe limites da análise e o que ainda precisa ser confirmado.

Não recomende exploração de sistemas de terceiros nem apresente palpites como fatos.
```

Também prevejo um `README.md` dentro da pasta da skill explicando sua função, um exemplo de pergunta e a resposta esperada.

## 4. Criando o conhecimento de segurança

No documento `agent/knowledge/security-basics.md`, reuni conceitos para o agente consultar durante a análise. Exemplo de conteúdo:

```markdown
# Conceitos básicos de segurança

- **Vulnerabilidade:** fraqueza que pode ser explorada.
- **Ameaça:** evento ou agente capaz de causar dano.
- **Risco:** combinação da possibilidade de um evento e de seu impacto.
- **Confidencialidade:** proteger acesso a informações.
- **Integridade:** evitar alterações não autorizadas.
- **Disponibilidade:** manter sistemas e dados acessíveis.
- **Boas práticas:** privilégio mínimo, atualizações, backups,
  validação de entrada, monitoramento e tratamento seguro de credenciais.
```

## 5. Ajustando a persona e registrando a skill

Para o agente se comportar como um mentor de AppSec, planejei acrescentar ao `agent/persona.md` um trecho que enfatiza:

```markdown
## Postura em cibersegurança

Antes de sugerir testes, procure entender o ambiente e a autorização.
Use linguagem simples e explique o motivo de cada recomendação.
Prefira prevenção, correção e validação defensiva a técnicas ofensivas.
```

Na tabela **Skills** do `AGENTS.md`, a nova linha será:

```markdown
| Análise de vulnerabilidades | precisa investigar riscos e corrigir falhas em ambiente autorizado | skills/vulnerability-analysis/SKILL.md |
```

Além do `AGENTS.md`, a documentação do projeto-base orienta registrar a skill também na tabela do README principal, para que outras pessoas saibam que ela existe.

## 6. Dificuldades, erros e o que aprendi

Como iniciante, os pontos que mais precisei compreender foram:

1. **Confundir skill com código.** No começo, pensei em resolver tudo com Python. Entendi que, nesse desafio, o mais importante é explicar ao agente um processo claro de análise.
2. **Organizar as pastas.** Um nome de arquivo diferente ou uma referência errada no `AGENTS.md` pode impedir que o agente encontre a skill. Por isso passei a conferir nomes e caminhos com atenção.
3. **Entender o SQL Injection.** Tive que comparar as duas consultas para perceber a diferença entre montar o SQL com texto digitado e usar parâmetros.
4. **Pular a pergunta de contexto.** Uma resposta de segurança não deve começar com comandos. Ajustei o roteiro para o agente perguntar primeiro sobre ambiente, autorização e objetivo.

Esses são **pontos de dificuldade descritos como relato de aprendizado e exemplos para minha documentação**. Vou substituir ou complementar com erros de terminal e capturas quando os reproduzir e confirmar no meu ambiente.

## 7. Como vou validar o agente

Vou testar duas situações:

**Cenário A: código vulnerável**

> Estou estudando este login em Python no meu laboratório. Antes de recomendar mudanças, analise o código, explique qual é o risco e como posso corrigi-lo de forma segura.

**Cenário B: servidor exposto**

> Tenho um servidor Ubuntu de laboratório que parece estar acessível pela rede. Por onde começo a análise?

**Comportamento que espero observar:** o agente solicita dados sobre ambiente, finalidade e autorização antes de sugerir procedimentos; apresenta hipóteses com ressalvas e recomenda medidas defensivas proporcionais.

**Evidências a adicionar após o teste real:**

- `images/01-analise-sql.png`: análise do exemplo vulnerável.
- `images/02-codigo-corrigido.png`: revisão após consulta parametrizada.
- `images/03-perguntas-contexto.png`: perguntas iniciais do agente.

Não vou incluir prints inventados nem afirmar que o agente funcionou sem realmente executar o harness.

## 8. Aprendizados e próximos passos

Este desafio me mostrou que posso personalizar o comportamento de um agente sem treinar um novo modelo. Também percebi que, em segurança, **entender o contexto é tão importante quanto conhecer uma correção técnica**.

**Próximas etapas:**

- Criar os arquivos exatamente nos caminhos indicados.
- Executar o Hermes dentro da pasta correta e registrar a saída real.
- Revisar o `SKILL.md` com o DIO Agent.
- Validar a análise de SQL Injection e documentar o resultado.
- Adicionar as capturas de tela antes de entregar o projeto.

## Cuidados éticos

Todos os cenários são educacionais, com dados fictícios e código local. Não realizo testes em serviços ou contas sem autorização. O exemplo de login não deve ser usado como sistema de autenticação em produção.

## Referências

- [DIO Agent, repositório base](https://github.com/digitalinnovationone/dio-agent)
- [Guia de criação de skills do DIO Agent](https://github.com/digitalinnovationone/dio-agent/blob/main/skills/README.md)
- [Hermes, documentação](https://hermes-agent.nousresearch.com/docs)
- [MITRE ATT&CK](https://attack.mitre.org/)
