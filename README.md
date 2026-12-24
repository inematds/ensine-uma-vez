# Ensine Uma Vez

[![Ensine Uma Vez](guia/assets/banner-pt.jpg)](https://inematds.github.io/ensine-uma-vez/guia/)

**🇧🇷 [Português](README.md) · 🇬🇧 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Ensine Uma Vez é um kit para transformar uma conversa que deu certo em um procedimento que a IA consegue repetir. Serve para quem ainda explica a mesma tarefa toda semana e quer começar a delegá-la. Você guarda as correções, testa o procedimento com um novo caso e decide quando pode parar de revisar cada entrega. Use com Claude Code ou Codex e uma tarefa que você já conseguiu fazer junto com a IA.

[Passo a passo](https://inematds.github.io/ensine-uma-vez/guia/)

## A escada de autonomia

| Nível | Como fica o trabalho |
|---|---|
| AL1 | Você faz sozinho. |
| AL2 | A IA sugere. Você executa. |
| AL3 | A IA faz a tarefa com você, passo a passo. |
| AL4 | A IA segue o procedimento salvo e entrega para você revisar. |
| AL5 | A rotina roda com regra, limite e aviso. Você é chamado nas exceções. |

Classifique a tarefa pelo que ela consegue fazer hoje. Comece com uma rotina pequena, como transformar notas de reunião em próximos passos. Guarde como regra apenas a correção que vale para a próxima reunião. Experimente o procedimento em uma situação comum e em outra que deve chamar uma pessoa.

## Quanto custa

O guia e o kit são gratuitos. Você precisa ter acesso ao Claude Code ou ao Codex, e cada conversa gasta o limite do seu plano. O kit não chama nenhuma API nem cobra por uso. Para saber quanto custa o plano, confira o preço no site oficial.

- **🧠 IA:** Lê a conversa aprovada, escreve o procedimento, testa com casos novos e corrige o que falhou. Cada rodada gasta o limite do seu plano.
- **⚙️ Programa, sem IA:** O ensaio com reuniões fictícias roda em Python 3 no seu computador, sem internet e sem IA. Pode repetir à vontade.

## O que vem no kit

Este kit serve para transformar uma tarefa que já deu certo com a IA em um procedimento que ela repete, com você decidindo quando dar mais autonomia. Para isso, você recebe:

**As peças principais**

- **[Instruções para a IA](skill/ensine-uma-vez/SKILL.md)**: orienta a IA a tirar da conversa aprovada os passos, as checagens e a hora de chamar você.
- **[Roteiro de teste e melhoria](skill/ensine-uma-vez/SKILL.md)**: pede teste com caso novo e caso incompleto, corrige o passo que falhou e repete a rodada.
- **[Regras para dar autonomia](skill/ensine-uma-vez/SKILL.md)**: exige rodadas aprovadas, limite e forma de aviso antes de propor que a rotina rode sem revisão sua a cada entrega.

**O que vem junto para praticar**

- **[Conversa de exemplo](exemplos/conversa-aprovada.md)**: mostra um caso fictício completo: pedido, primeira tentativa, correção, entrega aprovada e regra guardada.
- **[Programa de ensaio](exemplos/reuniao.py)**: monta a tabela de ações de uma reunião e aponta falta de responsável ou de prazo válido.
- **[Três reuniões fictícias](exemplos)**: traz duas reuniões completas e uma com ação sem responsável, para você ver quando a rotina chama uma pessoa.

## Instalação técnica

Abra a pasta deste kit no Claude Code ou no Codex. Comece pedindo para ler `skill/ensine-uma-vez/SKILL.md` e `exemplos/conversa-aprovada.md` e criar um procedimento para o exemplo. Para usar com seu trabalho, aponte para a conversa e a entrega aprovada na sua própria pasta. A skill pode ser usada diretamente pelo arquivo ou copiada para a pasta de skills do agente.

O ensaio determinístico usa Python 3 e dados fictícios. Observe a saída em cada nível e confira que o terceiro comando retorna código 2 e registra um aviso local, sem publicar nem enviar mensagens.

```sh
python3 exemplos/reuniao.py exemplos/reuniao-nova.json --nivel 4 --saida /tmp/ensine-al4
python3 exemplos/reuniao.py exemplos/reuniao-normal.json --nivel 5 --saida /tmp/ensine-al5
python3 exemplos/reuniao.py exemplos/reuniao-excecao.json --nivel 5 --saida /tmp/ensine-al5
```

O exemplo reproduz a regra de verificação previamente definida. Uma tarefa real sobe para AL5 quando as entregas novas passam pelos critérios acordados e as exceções chegam até a pessoa responsável. Cada equipe define o número de rodadas, o limite e o destino autorizado.
