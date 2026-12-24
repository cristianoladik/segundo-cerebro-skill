---
name: segundo-cerebro-skill
description: Monta o Segundo Cérebro de quem está começando no Claude Code - uma pasta única com o nome da pessoa, onde a IA trabalha e guarda tudo. Use ao pedir "monta meu segundo cérebro", "primeira vez no Claude Code", "trabalhe sempre na mesma pasta" ou "onde você vai guardar as minhas coisas?".
---

# Segundo Cérebro

É uma pasta só, onde a IA trabalha e guarda tudo: regras, projetos e memória. Assim nada se perde entre uma conversa e outra. Responda no idioma de quem está usando. A pessoa pode nunca ter usado o Claude Code: uma pergunta por vez, sem termo técnico.

## O que NÃO fazer (ler antes de começar)

- Não crie nem mude arquivo antes do OK.
- Não crie um segundo Segundo Cérebro: antes, veja se já existe.
- Não regrave arquivo que já existe (`MAPA-PROJETOS.md`, `.gitignore`, memórias): só acrescente o que faltar.
- Não mova, renomeie ou apague arquivo da pessoa. Se ela quiser trazer algo, copie só com o OK.
- Não use como pasta principal Downloads, Área de Trabalho, pasta temporária, a pasta do usuário inteira nem a raiz do disco.
- Não anote senha, token, documento pessoal ou dado de cartão em arquivo nenhum.
- Não regrave um `CLAUDE.md` que já existe: só acrescente.

## 1. Conferir

Leia `~/.claude/CLAUDE.md`. Se já houver a linha "Pasta dos projetos:", mostre a pasta e pergunte se quer continuar usando. Se sim, vá para o passo 4. Se ela quiser outra pasta, troque só essa linha, com o OK: nunca deixe duas.

## 2. Perguntar

1. Qual é o seu nome?
2. Onde quer guardar? Sugira um lugar fácil de achar, como Documentos ou outro disco. Descubra o caminho real de Documentos neste computador (pode estar no OneDrive ou no iCloud). Avise que a pasta só tem cópia de segurança se ela ligar uma.

A pasta se chama `SegundoCerebro<Nome>`, sem espaços nem acentos (ex.: `SegundoCerebroMaria`). Mostre o caminho completo e o que vai criar, e espere o OK.

## 3. Criar

Antes de criar, veja se já existe no lugar escolhido uma pasta que começa com `SegundoCerebro`; se existir, mostre e pergunte se é para usar essa. Na pasta:

- `CLAUDE.md`, com:
  - "Este é o Segundo Cérebro de <Nome>."
  - "Trabalhe e guarde tudo dentro desta pasta. Se precisar mexer fora dela, pergunte antes."
  - "Cada assunto grande é um projeto: a pasta `Projeto - <Assunto>`, com a memória em `memoria/INDICE.md` (1 linha por assunto) e `memoria/comeco.md` (o que foi feito e o que falta). Ao criar o projeto, acrescente 1 linha no MAPA-PROJETOS.md."
  - "Ao terminar um trabalho, anote o que foi feito e o que falta na memória do projeto."
  - "Nunca anote senha nem token."
  - numa linha sozinha e sem crases: @./MAPA-PROJETOS.md
- `MAPA-PROJETOS.md`: título e 1 linha por projeto (começa vazio).
- `.gitignore` com as linhas `Configuracoes/` e `*.env`.

Depois, com o OK da pessoa, acrescente no `~/.claude/CLAUDE.md`:

```
Pasta dos projetos: <caminho completo>
Trabalhe e guarde tudo nessa pasta. Fora dela, pergunte antes.
```

Se a pessoa disser que é só um teste, não escreva no `~/.claude/CLAUDE.md`.

## 4. Ensinar a abrir sempre no mesmo lugar

Explique que a regra ajuda, mas o que vale é abrir a conversa na pasta certa:

- **Aplicativo:** na conversa nova, escolher a pasta `SegundoCerebro<Nome>`.
- **Terminal:** `cd "<caminho completo>"` e depois `claude`.

## 5. Testar e responder

Peça para a pessoa abrir uma conversa nova na pasta e perguntar "em que pasta você está agora?". A resposta tem que ser a pasta dela; se for outra, repita o passo 4. Diga o que foi criado e o caminho.
