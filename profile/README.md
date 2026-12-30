<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-escuro.svg">
  <img src="assets/banner-claro.svg" width="100%" alt="Nomi. Fale o que precisa lembrar. O Nomi organiza. Uma foca lilás ouve &quot;Prova de Cálculo sexta às duas&quot; e transforma a frase em um compromisso para você salvar.">
</picture>

O Nomi é um app para quem estuda. Você conta por voz ou texto que tem prova, trabalho ou algo a lembrar, e ele monta o compromisso com matéria, data e horário. **Nada é salvo antes de você conferir.**

> **Em desenvolvimento.** O Android vem primeiro. Ainda não há versão para baixar.

## O que o app faz

<table>
  <tr>
    <td width="120" align="center"><img src="assets/foca-explaining.svg" width="96" alt=""></td>
    <td><b>Começa pelo seu semestre</b><br>Diga suas matérias e professores: “Tenho Cálculo com a Ana e Engenharia de Software com o Bruno.”</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/foca-listening.svg" width="96" alt=""></td>
    <td><b>Entende o que você fala</b><br>Reconhece a matéria, o professor e a data. Se faltar algo, pergunta em vez de inventar.</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/foca-attentive.svg" width="96" alt=""></td>
    <td><b>Mostra o que vem pela frente</b><br>As telas Hoje e Agenda reúnem o que é para agora, o que está chegando e o que atrasou.</td>
  </tr>
  <tr>
    <td align="center"><img src="assets/foca-greeting.svg" width="96" alt=""></td>
    <td><b>Avisa antes do prazo</b><br>Os lembretes chegam como notificação no celular.</td>
  </tr>
</table>

**Próximos passos:** convites e materiais nos grupos de estudo, aulas recorrentes na agenda e o app para relógio.

## Como funciona por dentro

```mermaid
flowchart LR
  voz([Voz ou texto]) --> app[App]
  app -- frase --> ia[Assistente]
  ia -- proposta --> app
  app -- "compromisso conferido" --> ac[Acadêmico]
  ac --> bd[(PostgreSQL)]
```

A IA só propõe. Quem grava é o serviço acadêmico, depois da sua confirmação, e ele valida os dados de novo.

| Repositório | O que é | Feito com |
| --- | --- | --- |
| [nomi-mobile](https://github.com/nomi-corporate/nomi-mobile) | O aplicativo | React Native, Expo, TypeScript |
| [nomi-academic](https://github.com/nomi-corporate/nomi-academic) | Matérias, professores, compromissos e grupos | C#, .NET, PostgreSQL |
| [nomi-assistant](https://github.com/nomi-corporate/nomi-assistant) | Interpreta a frase e devolve uma proposta | C#, .NET, Claude |
| [nomi-notifications](https://github.com/nomi-corporate/nomi-notifications) | Lembretes pelo servidor, em fase inicial | C#, .NET |
| [nomi-watch](https://github.com/nomi-corporate/nomi-watch) | App para relógio Wear OS, em fase inicial | Kotlin, Jetpack Compose |
