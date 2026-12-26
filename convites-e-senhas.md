# Convites e senhas: mostrar o sistema sem abrir mão do controle

[Voltar para a página inicial](README.md)

## O problema

Para vender ou validar um sistema, alguém precisa testar. Um link aberto circula sem controle. Uma senha emprestada nunca volta. E o contato de quem testou fica perdido em uma conversa.

## A resposta

Um módulo de acesso com duas portas: a equipe entra com senha, e o convidado entra com um passe que tem prazo e número limitado de pessoas.

![Tela do convite de degustação](telas/convite.png)

## O caminho do convidado

```mermaid
flowchart LR
    A[Responsável cria o convite] --> B[Convidado abre o link]
    B --> C[Lê os termos e ativa o passe]
    C --> D[Testa com dados fictícios]
    D --> E[O prazo termina e o acesso fecha]
```

## Ganhos prováveis

São ganhos esperados pelo desenho da solução. Ainda não foram medidos em operação.

- **Controle:** o responsável sabe quem ativou, quando e até que dia.
- **Menos esforço:** o acesso termina sozinho, sem precisar lembrar de cancelar.
- **Contato autorizado:** quem testa aceita, de forma clara, ser procurado depois.
- **Exposição menor:** a demonstração não chega perto dos dados reais.

## Privacidade no desenho

| Princípio da LGPD (art. 6º) | Aplicação no projeto |
| --- | --- |
| Finalidade | Os termos explicam para que servem os dados do convidado |
| Necessidade | O cadastro pede só nome e contato |
| Transparência | Termos em linguagem simples, antes da ativação |
| Segurança | Prazo e limite são conferidos no servidor, não na tela |

Os contatos têm prazo para ser apagados, e o responsável pode apagar um contato a pedido da pessoa.

## Pensado para se repetir

O módulo nasceu no projeto do consultório odontológico. O próximo passo é separá-lo como base comum, em que mudam só o nome, os textos e os prazos, para uso em outros sistemas.

## Situação

Em funcionamento para demonstração, em hospedagem de plano gratuito. Antes do uso em escala faltam contas individuais para a equipe e revisão jurídica dos termos.

O código e os detalhes de segurança são reservados.

© 2026 J. Rocha. Todos os direitos reservados. Dados fictícios em todas as telas.
