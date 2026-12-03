# Bot de agendamento IA GoHighLevel: o Conversation AI nativo já resolve ou vale pagar pelo CloseBot? (preços, limites de calendário e o que testar antes de assinar)

O GoHighLevel já traz um bot de agendamento com IA embutido. O Conversation AI conversa com o contato, consulta os horários livres do calendário, sugere opções e fecha a reserva dentro da própria conversa. Se você habilitar, ele também remarca e cancela. Para uma clínica com um calendário só, ou um prestador com um tipo de atendimento, isso cobre a maior parte do trabalho.

A conta muda quando a operação tem vários calendários, serviços com equipe e adicionais, ou quando a agência quer entregar o atendimento com a própria marca e revender o consumo. É aí que entra o CloseBot, um bot de agendamento IA que roda em cima do GoHighLevel via OAuth. Ele tem plano gratuito de até 100 respostas de IA por mês, Business a US$ 97/mês (US$ 81/mês no anual) e 7 dias de teste nos planos pagos.

> **Escolha rápida**
> - **Um calendário, um serviço, sem revenda** → Conversation AI nativo do GoHighLevel.
> - **Vários calendários, vários serviços ou portal white-label** → CloseBot. Gratuito até 100 respostas de IA por mês; Business a US$ 97/mês ou US$ 81/mês no anual; 7 dias de teste; sem reembolso.
>
> 👉 [Criar a conta gratuita do CloseBot e testar com o seu calendário](https://app.closebot.com/a?fpr=li87)

## Planos e preços do CloseBot

A CloseBot vende três níveis. O gratuito serve para testar o fluxo com volume baixo. O Business é o plano pago de entrada e não cobra por mensagem adicional. O Agency é para quem revende: a cobrança é por mensagem, a US$ 0,012, e o valor pode ser repassado ao cliente final.

| Plano | Para quem | O que inclui | Preço | Assinar |
| --- | --- | --- | --- | --- |
| Free | Teste e volume baixo | Até 100 respostas de IA por mês | US$ 0 | [Abrir conta gratuita](https://app.closebot.com/a?fpr=li87) |
| Business | Negócio único ou agência com operação própria | Respostas de IA incluídas no plano, sem custo extra por mensagem | US$ 97/mês no mensal ou US$ 81/mês no anual | [Ver o Business na página de planos](https://closebot.com/plans?fpr=li87) |
| Agency | Agências que revendem para clientes | Portal white-label, re-billing de custos e teto de 100 mil respostas de IA | US$ 0,012 por mensagem, revendável | [Ver o Agency na página de planos](https://closebot.com/plans?fpr=li87) |

O Agency aparece com cobrança por mensagem; confirme no checkout se existe mensalidade base além do consumo. Não há reembolso. A própria CloseBot afirma que o plano gratuito e os 7 dias de teste existem para você decidir antes da primeira cobrança. Os preços mudaram duas vezes ao longo de 2026, então o valor que aparece hoje pode não ser o de seis meses atrás. O teste serve para fechar a decisão com o preço atual na tela.

## O que o Conversation AI do GoHighLevel já resolve sozinho

O bot nativo combina quatro peças: o objetivo de agendamento, o calendário escolhido, o treinamento (ou prompt) e o comportamento de resposta. Quando o contato pede para marcar, ele coleta os dados definidos, consulta a disponibilidade real, oferece horários e confirma a reserva na conversa.

Existem três formas de montar esse bot: um formulário guiado para agendamento simples, um bot baseado em prompt com controle total sobre personalidade e ações, e o Flow Builder para conversas com ramificações. As três chegam ao mesmo mecanismo de reserva por baixo.

O mesmo mecanismo aparece como ação de workflow separada, chamada Appointment Booking Conversation AI Bot, em Automações > Workflows. A ação gera três saídas automáticas:

- **Timeout**: o contato não respondeu dentro do prazo configurado.
- **Appointment Was Booked**: a reserva foi criada. É aqui que entram confirmação, lembrete ou notificação interna.
- **Appointment Was Not Booked**: a IA atingiu o limite de mensagens sem concluir a reserva.

Timeout e não agendado são coisas diferentes, e a distinção muda o follow-up. Quem parou de responder precisa de um empurrão; quem respondeu tudo e não escolheu horário precisa de outra abordagem.

O limite de mensagens dessa ação vai de 5 a 25. O timeout é configurado em minutos, horas ou dias. Calendários recorrentes não aparecem na lista de seleção da ação, então operações de recorrência precisam desenhar o agendamento por outro caminho. Existe ainda o campo de espera antes de responder, em segundos, que junta mensagens picadas: o contato manda "oi" e, dois segundos depois, "quero marcar uma consulta"; com a espera, a IA lê as duas juntas.

Por padrão, o bot envia a confirmação depois de criar o agendamento. Se você desmarcar essa opção, o workflow precisa assumir a confirmação na saída Appointment Was Booked. Sem isso, o contato fica sem resposta.

Dentro dessa ação de workflow, os canais disponíveis são Facebook, Instagram, SMS e WhatsApp. O Conversation AI como um todo alcança mais canais, incluindo e-mail, chat widget e live chat. São listas diferentes; não trate uma como se fosse a outra.

Todo bot do GoHighLevel nasce em um de três modos: desligado, sugestivo e autopilot. No sugestivo, a IA escreve a resposta e espera alguém enviar; no autopilot, ela envia sozinha. Bots novos vêm desligados, e a prática comum é rodar em sugestivo até confiar no que sai.

## Os limites do bot nativo que aparecem depois da compra

Três restrições decidem se o nativo serve para o seu caso.

**Vários calendários só em bot de prompt.** O roteamento por intenção, com descrição e palavras-chave por calendário e um calendário de fallback, existe apenas nos bots criados a partir de prompt. Formulário guiado e Flow Builder trabalham com calendário único. Se a operação tem neurologia, cardiologia e dermatologia em calendários separados, o caminho nativo exige o bot de prompt, não o formulário.

**Services (v2) também é só para prompt, e com duas travas.** Você escolhe os serviços públicos que a IA pode oferecer, com seleção de profissional, adicionais e variações. Serviços privados não são suportados, e o bot não cobra pagamento online durante o fluxo de agendamento. Quem vende pacote ou sinal fecha o pagamento em outro passo.

**A descrição do calendário serve para rotear, não para conversar.** Se você quer que o bot explique o serviço, o convênio ou o preparo, essa informação precisa estar no prompt principal ou no treinamento. A descrição é lida pelo sistema para escolher o destino, não pelo cliente.

## Quando o CloseBot passa a fazer sentido

Um calendário, um serviço e atendimento em português pedem o nativo. Pagar duas ferramentas para o mesmo fluxo só se justifica quando um dos limites acima aparece no seu dia a dia.

Vários calendários ou serviços com equipe e adicionais, em que o bot precisa conduzir a conversa em vez de apenas rotear, pedem o CloseBot com job flows por tipo de atendimento. Agência que entrega atendimento com a própria marca, cobra do cliente e quer margem sobre o consumo encontra no Agency o desenho pronto, com portal white-label e re-billing por mensagem.

A própria CloseBot descreve comportamentos que o nativo não replica de forma direta: respostas em várias bolhas curtas com atraso entre elas, FAQ que avisa quando não sabe a resposta e depois volta em todos os leads que perguntaram, portal de testes que não contamina os relatórios, fallback entre provedores de modelo e um agente atendendo várias subcontas. São descrições da fabricante. Trate como promessa a validar no teste, não como fato medido por terceiros.

## Como o CloseBot se conecta ao GoHighLevel

A conexão é por OAuth: você liga uma subconta do GoHighLevel como fonte de conversa, e o CloseBot passa a ouvir as conversas elegíveis nos canais suportados. A estrutura gira em torno de três peças: a fonte, a persona e o job flow.

O GoHighLevel continua sendo o CRM. O CloseBot não substitui a plataforma; ele lê e escreve nas conversas, atualiza campos, aplica tags e dispara ações. Ferramentas personalizadas, que chamam APIs externas, ficam nos planos pagos. Existe também um pixel de inteligência de vendas associado às fontes conectadas.

Essa arquitetura explica o tipo de operação que se beneficia: quem já tem o CRM rodando e quer uma camada de conversa por cima, sem migrar dado.

## Datas relativas, fuso e português

O Conversation AI interpreta datas e horas pelo timestamp original da mensagem. Parece detalhe técnico até o contato mandar "amanhã" às 23h e confirmar só na manhã seguinte: o sistema continua calculando "amanhã" a partir do dia em que o pedido foi feito, não da resposta.

A documentação oficial cita suporte a expressões relativas em vários idiomas, com exemplos em turco ("kal") e francês ("demain"). Datas inválidas, datas no passado, virada de mês, virada de ano e mudança de horário de verão são tratadas. Se o horário oferecido expirou, o bot avisa e propõe o próximo; se o contato já tem compromisso no mesmo horário, a reserva conflitante é bloqueada.

Para quem atende em português, o teste óbvio é mandar as expressões que os clientes usam de verdade: "semana que vem", "dia 15 à tarde", "depois de amanhã de manhã". O desempenho do CloseBot em português não está documentado nas páginas públicas da fabricante, então use o portal de testes com conversas reais em pt-BR antes de ligar o modo automático.

## O custo real no ano

O Business no mensal custa US$ 97 por mês, ou US$ 1.164 no ano. No anual, US$ 81 por mês dão US$ 972 no ano, uma diferença de US$ 192. O gratuito cobre 100 respostas de IA por mês, o que serve para testar mas não para operar.

No Agency, o consumo é cobrado a US$ 0,012 por mensagem. Mil mensagens dão US$ 12; dez mil, US$ 120. Como o valor é revendável, a conta deixa de ser custo e vira margem.

Fora isso, existe a assinatura do GoHighLevel, cobrada separadamente no seu plano atual, e o consumo de IA da própria plataforma, que pode ser cobrado por uso ou por pacote. Uma comparação de ferramentas publicada em novembro de 2026 registra o AI Employee do GoHighLevel a US$ 50 por mês por subconta, com 1.000 respostas. Confirme na sua conta antes de somar, porque o valor muda conforme o plano e o volume.

Como não há reembolso, os 7 dias de teste são a única janela para desistir sem prejuízo.

👉 [Ver os planos do CloseBot e começar o teste de 7 dias](https://closebot.com/plans?fpr=li87)

## Perguntas que aparecem antes de assinar

**Preciso do CloseBot se já tenho o Conversation AI?**
Só se um dos limites do nativo travar a operação: vários calendários, serviços com equipe e adicionais, ou revenda com marca própria. Fora disso, o nativo resolve.

**O CloseBot funciona com múltiplos calendários?**
O roteamento entre calendários no GoHighLevel só existe em bot de prompt. No CloseBot, a lógica é montada em job flows e ferramentas, sem depender do campo de descrição de calendário.

**Dá para cancelar e remarcar pelo WhatsApp?**
No nativo, sim, desde que você habilite cancelamento e remarcação nas configurações do bot, e a documentação recomenda testar esses fluxos de verdade. No CloseBot, a remarcação conversacional vem desligada por padrão e é habilitada por job flow, segundo a fabricante.

**Calendário recorrente funciona?**
Na ação de workflow do GoHighLevel, não: calendários recorrentes não aparecem para seleção. Se a sua operação é de recorrência, o desenho precisa passar por outro caminho.

**Tem teste grátis e reembolso?**
Plano gratuito com 100 respostas de IA por mês e 7 dias de teste em qualquer plano pago. Reembolso não existe.

**Quais canais cada um cobre?**
Na ação de workflow do GoHighLevel: Facebook, Instagram, SMS e WhatsApp. O bot como um todo alcança e-mail, chat widget e live chat. O CloseBot se descreve como texto, sem voz, e opera nos canais ligados à fonte conectada.

## Como decidir

Se o seu caso é um calendário, um serviço e atendimento em português, o Conversation AI do GoHighLevel resolve e você não precisa de outra assinatura. Se a operação tem vários calendários, serviços com equipe e adicionais, ou se você revende atendimento com a sua marca, o CloseBot cobre o que o nativo não cobre, e o Agency existe justamente para o modelo de revenda.

Antes de pagar, confirme duas coisas: se o seu fluxo depende de calendário recorrente, o que muda o desenho, e se o atendimento em português passou pelo portal de testes com conversas reais, não só no papel. Como não há reembolso, os 7 dias são a sua única janela de arrependimento.

👉 [Começar o teste de 7 dias do CloseBot](https://app.closebot.com/a?fpr=li87)
