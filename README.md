<img src="docs/cover.svg" width="100%" alt="Context Guardian. Preserve decisões e prepare a próxima conversa.">

# Context Guardian

**Conversas longas precisam de um ponto de retomada.**

O Context Guardian é uma skill que orienta o Claude a registrar decisões, perceber sinais de perda de contexto e preparar uma passagem organizada para outra conversa. O resultado é um relatório em Markdown e prompts de retomada que ajudam você a continuar o trabalho.

**[Baixar a skill ↗](https://github.com/brunoflma/context-guardian/releases/latest/download/context-guardian.zip)** · [Ler as instruções](context-guardian/SKILL.md) · [Combinar com Context Status](https://github.com/brunoflma/context-status)

## Quando usar

- Um projeto atravessou várias etapas e as decisões ficaram espalhadas no chat.
- O assistente começou a repetir perguntas ou contradizer algo já combinado.
- Você quer encerrar uma etapa com um registro do que foi feito e do que falta.
- Uma nova conversa precisa receber o contexto essencial, sem depender de um histórico inteiro.

## Três modos, um objetivo

| Modo | O que as instruções orientam o assistente a fazer | Como pedir |
| :--- | :--- | :--- |
| **Sentinela** | Acompanhar a conversa e criar checkpoints nas mudanças de fase. | `ativar context guardian` ou `/cg` |
| **Silencioso** | Organizar checkpoints com menos interrupções na conversa. | `modo silencioso` ou `cg silent` |
| **Evacuação** | Consolidar o estado do trabalho em um relatório e preparar a retomada. | `compile tudo` ou `/evacuar` |

## Instalação no Claude

1. Baixe **`context-guardian.zip`** na [release mais recente](https://github.com/brunoflma/context-guardian/releases/latest).
2. Na área **Skills** das configurações de recursos do Claude, use a opção de enviar uma skill.
3. Envie o arquivo ZIP e habilite a skill.
4. Em uma conversa, peça: **“ativar context guardian”**.

A disponibilidade de skills depende dos recursos e das permissões da sua conta. Consulte o [guia oficial de skills no Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) se a opção não aparecer.

## O que você leva para a próxima conversa

| Entrega | Conteúdo |
| :--- | :--- |
| **Relatório `.md`** | Decisões, materiais produzidos, tentativas anteriores, estado atual e próximos passos. |
| **Prompt completo** | Contexto detalhado para trabalhos técnicos ou conversas extensas. |
| **Prompt compacto** | Uma retomada breve, com cerca de 150 palavras. |

O relatório se adapta ao perfil da conversa: **Técnico, Estratégico, Criativo ou Geral**. Revise o material, abra uma nova conversa e forneça o relatório com o prompt escolhido.

### Um pedido útil no fim de uma etapa

```text
Compile tudo com o Context Guardian. Registre o que foi decidido, o que foi
produzido, as alternativas descartadas e o próximo passo. Gere o relatório
em Markdown e um prompt de retomada para eu continuar em outra conversa.
```

<details>
<summary><strong>Todos os comandos e gatilhos</strong></summary>

**Sentinela:** `ativar context guardian`, `context guardian on`, `/cg`, `cg on`, `ativar sentinela`, `iniciar monitoramento`, `monitorar contexto`, `proteção de contexto`.

**Silencioso:** `modo silencioso`, `sentinela silencioso`, `cg silent`.

**Evacuação:** `compile tudo`, `gerar relatório`, `/evacuar`, `nova conversa`, `transferir conversa`, `checkpoint agora`, `o que discutimos`, `contexto perdido`, `você esqueceu`.

As instruções também preveem propor uma evacuação quando houver sinais de degradação ou mais de 50 turnos sem checkpoint.

</details>

## Com Context Status

O [Context Status](https://github.com/brunoflma/context-status) organiza a visibilidade da sessão. O Guardian organiza a continuidade do trabalho.

Quando os dois estão ativos, as instruções coordenam os lembretes, reaproveitam as decisões-âncora e associam a recomendação de transferência à preparação do relatório.

## O que esperar da proteção

Esta é uma **skill de instruções**, não um medidor de tokens nem um serviço em segundo plano. O resultado depende do contexto ainda disponível e de o assistente seguir as instruções. Um checkpoint ajuda a preservar o trabalho; não recupera conteúdo que já deixou de estar acessível.

No Claude, você continua responsável por abrir a nova conversa e fornecer o material. Integrações automáticas com outros programas precisam ser implementadas separadamente. O uso da memória depende dos recursos e das permissões do ambiente.

[Sugestões e problemas](https://github.com/brunoflma/context-guardian/issues) · [Bruno Ferreira](https://github.com/brunoflma)
