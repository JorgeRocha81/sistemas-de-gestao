# Convites e senhas: mostrar o sistema sem abrir mão do controle

[Voltar para a página inicial](README.md)

## O problema

Para vender ou validar um sistema, alguém precisa testar. Um link aberto circula sem controle. Uma senha emprestada nunca volta. E o contato de quem testou fica perdido em uma conversa.

## A resposta

Um módulo de acesso com duas portas: o responsável entra com senha, e o convidado entra com um passe que tem prazo e número limitado de pessoas.

![Tela do convite](telas/convite-modulo.png)

## O caminho do convidado

```mermaid
flowchart LR
    A[Responsável cria o convite] --> B[Convidado abre o link]
    B --> C[Lê os termos e ativa o passe]
    C --> D[Testa com dados fictícios]
    D --> E[O prazo termina e o acesso fecha]
```

## O painel do responsável

Cria o convite, copia o link, vê quem ativou e encerra quando quiser.

![Painel de convites](telas/convites-painel.png)

## Um módulo, vários sistemas

O módulo nasceu em um projeto de consultório odontológico e virou uma base comum. Para levá-lo a outro sistema, mudam a configuração (nome, cores, textos e prazos) e a demonstração. As regras de acesso continuam as mesmas. O segundo uso já está montado: a gestão condominial.

A demonstração também é planejada: o convidado recebe uma amostra, e o conteúdo completo nem chega a ser publicado nela.

## Ganhos prováveis

São ganhos esperados pelo desenho da solução. Ainda não foram medidos em operação.

- **Controle:** o responsável sabe quem ativou, quando e até que dia.
- **Menos esforço:** o acesso termina sozinho, sem precisar lembrar de cancelar.
- **Reaproveitamento:** cada novo sistema começa com o acesso resolvido.
- **Exposição menor:** a demonstração não chega perto dos dados reais.

## Privacidade no desenho

| Princípio da LGPD (art. 6º) | Aplicação no projeto |
| --- | --- |
| Finalidade | Os termos explicam para que servem os dados do convidado |
| Necessidade | O cadastro pede só nome e telefone |
| Transparência | Termos em linguagem simples, antes da ativação |
| Segurança | Prazo e limite são conferidos no servidor, não na tela |

Receber contato comercial é uma escolha separada: quem não aceita testa do mesmo jeito. Os contatos têm prazo para ser apagados, e o responsável pode apagar antes, a pedido da pessoa.

## Situação

Protótipo funcional, com 20 testes automáticos aprovados em 26/12/2026. A versão reutilizável foi testada em ambiente local e ainda não está em operação. Antes do uso em escala faltam contas individuais para a equipe e revisão jurídica dos termos.

O código e os detalhes de segurança são reservados.

© 2026 J. Rocha. Todos os direitos reservados. Dados fictícios em todas as telas.
