---
description: >-
  Módulo novo de Reservas de mesa com página pública para clientes, sinal por PIX online e bot que responde só com o link.
icon: sparkles
---

# Dezembro de 2026

## Resumo

| Novidade | Onde aparece |
| --- | --- |
| Reservas de mesa: página, sinal por PIX e bot que só manda o link | Painel → Reservas; cd.pedita.vip/<loja>/reservas |

***

## Reservas de mesa: página, sinal por PIX e bot que só manda o link

Agora você pode aceitar reservas de mesa com um módulo novo e completo. Seus clientes acessam uma página pública para escolher dia, horário e informar os dados, com sinal opcional por PIX online. No painel da loja, você gerencia a agenda do dia, aprova reservas grandes, senta clientes, cancela e marca quem não veio. Também pode configurar turnos, lotação, sinal, lembrete e integração com Google Agenda.

| | |
| --- | --- |
| **Para quem** | dono, gerente, caixa, cliente |
| **Onde fica** | **Painel** → **Reservas** (Agenda e Configurações); página pública no navegador em cd.pedita.vip/<loja>/reservas |
| **Precisa ligar?** | Sim: ative o módulo em Configurações da plataforma e configure as variáveis de ambiente para o PIX e Google Agenda |

### Como usar

{% stepper %}
{% step %}
### Abrir a agenda do dia

No painel da loja, vá em **Reservas** → aba **Agenda**.

Você verá a lista de reservas do dia, com horários, nomes, número de pessoas, status e sinal pago.

Use os botões para aprovar reservas que precisam, sentar clientes na mesa, marcar quem não veio, editar ou cancelar reservas.
{% endstep %}

{% step %}
### Configurar as reservas

No painel da loja, vá em **Reservas** → aba **Configurações**.

Ligue ou desligue a página de reservas, configure os turnos e horários disponíveis, escolha como contar a lotação (por lugares ou mesas), e defina regras como aprovação para grupos grandes.

Configure o sinal por PIX online, com valor, cobrança por pessoa, prazo de validade e devolução em caso de cancelamento.

Conecte a Google Agenda da loja para que as reservas confirmadas apareçam automaticamente.

Bloqueie datas específicas para não aceitar reservas.
{% endstep %}

{% step %}
### Página pública para o cliente

Abra no navegador a URL pública da sua loja, por exemplo: cd.pedita.vip/bella-massa/reservas.

O cliente escolhe o número de pessoas, o dia (com os horários disponíveis), o horário, e informa nome, WhatsApp e observação.

Se houver sinal, aparece o valor e o PIX para pagamento, que vence em 15 minutos.

Após reservar, o cliente recebe um link para acompanhar a reserva, adicionar ao Google Agenda e cancelar se desejar.
{% endstep %}

{% step %}
### Bot do WhatsApp

Quando o cliente pedir reserva pelo WhatsApp, o bot responde só com o link da página pública para ele reservar.

Se a loja estiver fechada, o bot inclui o link de reservas na mensagem.

O lembrete de reserva no WhatsApp permite resposta Sim/Não para confirmar presença.
{% endstep %}
{% endstepper %}

### O que mudou

* Criado o módulo Reservas de mesa, ativado por variável e opção na plataforma.
* Página pública para o cliente reservar mesa, com escolha de pessoas, dia, horário e dados.
* Sinal opcional por PIX online, com prazo de 15 minutos para pagamento.
* Página da reserva com status, PIX do sinal, botão para adicionar ao Google Agenda e cancelamento.
* Agenda no painel da loja para aprovar, editar, sentar, marcar não veio e cancelar reservas.
* Configurações para turnos, lotação, aprovação, sinal, lembrete e Google Agenda.
* Bot do WhatsApp responde com o link da página de reservas, sem custo de IA.
* Mensagens fixas no grupo "Reservas de mesa" para avisos da plataforma.

***

{% hint style="info" %}
**Dúvidas?** Fale com o nosso suporte pelo WhatsApp.
{% endhint %}
